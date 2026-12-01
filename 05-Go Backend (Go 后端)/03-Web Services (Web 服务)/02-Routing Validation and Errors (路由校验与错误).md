---
study_stage: backlog
review_due:
tags: [language/go, topic/api, topic/error-handling, topic/security]
---

> [!abstract] 本篇要点
> HTTP handler 的职责是把协议输入转换为明确的应用命令，并把可预期失败稳定地映射为响应；业务规则不要散落在 handler 内。

# 输入限制与解码

所有 HTTP 输入都不可信。先限制 body 大小，再解码；JSON decoder 可拒绝未知字段，并确认文档结束后没有第二个 JSON 值。路径 ID、查询参数、header 与 body 分别解析成明确类型，再进入 service。

```go
r.Body = http.MaxBytesReader(w, r.Body, 1<<20)
dec := json.NewDecoder(r.Body)
dec.DisallowUnknownFields()
if err := dec.Decode(&input); err != nil {
    writeError(w, requestID, ErrInvalidJSON)
    return
}
if err := dec.Decode(&struct{}{}); err != io.EOF {
    writeError(w, requestID, ErrInvalidJSON)
    return
}
```

最大 body、字符串长度、分页上限和批量数量属于资源保护，不只是产品校验。校验顺序应确定，避免同一输入随机返回不同错误。

# 错误类型与映射

service 返回领域错误，不返回 HTTP status。handler 使用 `errors.Is/As` 将稳定错误分类映射到 400/404/409/429/5xx；未知错误统一记录完整链并向客户端返回不泄漏内部细节的 500。

错误响应先写 header 和 status，再编码 body；一旦 body 已写出就不能可靠改变 status。可使用集中 responder 确保 Content-Type、error code 和 request ID 一致，但不要把所有 handler 业务塞入万能中间件。

# 路由、认证与授权

路由负责 method 与路径匹配。认证确认调用者是谁，授权判断该主体能否操作目标资源；即使 URL 中 user ID 合法，也必须检查对象归属，防止对象级越权。

中间件顺序会改变行为：request ID 和恢复通常靠外，认证在业务 handler 前，日志应记录最终 status 和耗时。限流 key、代理 IP 和可信转发 header 必须基于部署拓扑设计，不能盲信客户端传来的 `X-Forwarded-For`。

# 协议测试

用 `httptest` 覆盖：错误 method、body 超限、未知字段、尾随 JSON、缺失字段、对象越权、领域冲突、依赖 timeout 与未知内部错误。断言 status、Content-Type、稳定 code、request ID 和敏感信息未泄漏。
# 一张可执行的错误映射表

| 来源 | 建议状态 | 客户端可见内容 |
| --- | --- | --- |
| JSON 语法、字段类型、未知字段 | 400 | 稳定 `invalid_argument`，指出可修正字段 |
| 请求体超过上限 | 413 | 不回显原始 body |
| 未认证 / 无权限 | 401 / 403 | 不泄漏对象是否存在等敏感事实 |
| 资源不存在 / 唯一键冲突 | 404 / 409 | 稳定业务 code |
| 内部错误 | 500 | 固定泛化信息，细节只进日志 |
| 依赖超时 | 由服务角色和 API 契约决定 | 作为网关时可用 504；不要机械把所有数据库 timeout 都标 504 |

在 handler 中按 `errors.Is/As` 判断已定义领域错误；对 `*http.MaxBytesError` 单独映射 413。错误 body 至少包含稳定 `code`、可安全展示的 `message` 和 `request_id`，例如 `{"code":"invalid_argument","message":"title is required","request_id":"..."}`。日志保留完整错误链，但过滤凭据和原始敏感输入。

**参考资料：** 下一步：[03-API Lifecycle and Graceful Shutdown (服务生命周期)](<./03-API Lifecycle and Graceful Shutdown (服务生命周期).md>)

# 完整示例：输入边界与失败路径

下面可保存为 `boundary_test.go`，在空目录运行 `GO111MODULE=off go test -v`（仅标准库）。这是一份教学用 handler：业务调用用计数器代替；测试同时断言错误输入不会触发写入。第二次 decode 也要保留 `MaxBytesError`，否则首个 JSON 后面过长的尾随内容会被误判成 400。

```go
package boundary

import (
    "encoding/json"
    "errors"
    "io"
    "net/http"
    "net/http/httptest"
    "strings"
    "testing"
)

type input struct { Title string `json:"title"` }
func decode(w http.ResponseWriter, r *http.Request) (input, error) {
    r.Body = http.MaxBytesReader(w, r.Body, 32)
    d := json.NewDecoder(r.Body)
    d.DisallowUnknownFields()
    var v input
    if err := d.Decode(&v); err != nil { return v, err }
    var extra any
    if err := d.Decode(&extra); err != io.EOF {
        if err == nil { return v, errors.New("multiple JSON values") }
        return v, err
    }
    return v, nil
}
func handler(writes *int) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        v, err := decode(w, r)
        if err != nil {
            var tooLarge *http.MaxBytesError
            if errors.As(err, &tooLarge) { http.Error(w, "too large", 413); return }
            http.Error(w, "invalid JSON", 400); return
        }
        if strings.TrimSpace(v.Title) == "" { http.Error(w, "title required", 400); return }
        *writes++ // 仅测试示例；生产并发共享状态需要同步
        w.WriteHeader(http.StatusCreated)
    }
}
func TestBoundary(t *testing.T) {
    cases := []struct { name, body string; status, writes int }{
        {"ok", `{"title":"go"}`, 201, 1},
        {"unknown", `{"titel":"go"}`, 400, 0},
        {"second value", `{"title":"go"} {}`, 400, 0},
        {"missing", `{}`, 400, 0},
        {"oversized", `{"title":"` + strings.Repeat("x", 40) + `"}`, 413, 0},
        {"oversized trailing", `{"title":"go"}` + strings.Repeat(" ", 40), 413, 0},
    }
    for _, tc := range cases { t.Run(tc.name, func(t *testing.T) {
        writes := 0
        w := httptest.NewRecorder()
        handler(&writes).ServeHTTP(w, httptest.NewRequest("POST", "/todos", strings.NewReader(tc.body)))
        if w.Code != tc.status || writes != tc.writes { t.Fatalf("got status=%d writes=%d", w.Code, writes) }
    }) }
}
```

此例的 `http.Error` 是纯文本，只演示状态与边界；生产 JSON API 应使用统一 JSON responder。`DisallowUnknownFields` 不检查必填字段或授权，也不会阻止重复 JSON 对象键；对重复键有安全要求时须另行明确策略并验证。

## 自测：认证通过即可操作任意 ID 吗？

> [!note]- 答案
> 不可以。认证只确认主体；还要在 service 或受控数据访问边界检查该主体对目标对象的操作权限。是否以 404 隐藏资源存在性由安全策略和契约决定。

# 考察题目

## 1. 动手题

为 `/items/{id}` 写路径解析与错误映射，测试非法 ID、不存在和数据库失败。

> [!note]- 验收要点
> 分别返回稳定的 400/404/5xx 语义，内部错误细节只记录于受控日志。

## 2. 机制追问

资源不存在、输入无效和内部故障为何不能都返回 500？

> [!note]- 参考答案
> 三者的客户端可操作性不同；在边界把错误映射为稳定状态码和响应契约，内部细节只进入受控日志，不泄露秘密或堆栈。
