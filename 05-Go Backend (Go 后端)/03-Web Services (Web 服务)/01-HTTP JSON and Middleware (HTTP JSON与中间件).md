---
study_stage: backlog
review_due:
tags: [language/go, topic/api]
---

> [!abstract] 本篇要点
> HTTP handler 负责协议转换，service 负责业务；先用 `net/http` 和 `httptest` 看清请求生命周期，再引入框架。

> [!tip] 先守住边界，再增加框架
> 一个 handler 最有价值的职责是把不可信 HTTP 输入变成可验证的业务参数，并把业务结果稳定地映射为 HTTP 响应。路由框架不能替你完成这层边界设计。

# 最小 handler

```go
package main

import (
    "encoding/json"
    "log"
    "net/http"
    "time"
)

type greeting struct {
    Message string `json:"message"`
}

func hello(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    if err := json.NewEncoder(w).Encode(greeting{Message: "hello"}); err != nil {
        log.Printf("write greeting: %v", err)
    }
}

func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("GET /hello", hello) // Go 1.22+ 方法路由
    srv := &http.Server{
        Addr:              ":8080",
        Handler:           mux,
        ReadHeaderTimeout: 5 * time.Second,
    }
    if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
        log.Fatal(err) // 仅示范 main 入口；生产关闭协议见本模块生命周期篇
    }
}
```

运行前在项目中设置 `go.mod` 的 `go 1.22` 或更高版本，并确认未启用 `GODEBUG=httpmuxgo121=1` 兼容模式；仅安装新版 Go 不保证方法路由启用。模块版本或兼容设置会改变 ServeMux 的行为。

# 分层

```text
HTTP request → middleware → handler → service → repository
HTTP response ← error mapping ← result  ← data access
```

- **handler**：解析、校验、HTTP status/JSON 转换；不写复杂业务。
- **service**：业务规则、事务边界、协调依赖。
- **repository**：数据库/缓存/外部服务访问。
- **middleware**：日志、request ID、认证、恢复、超时等横切逻辑。

> [!warning]- 易错点
> - 先写响应头再写 body；写 body 后 status 通常已默认成 200。
> - JSON decode 后检查多余字段、大小限制和必填项；不要把用户输入直接信任为结构正确。
> - `http.Error` 是纯文本；JSON API 应统一自己的错误响应格式。
> - `log.Fatal` 会调用 `os.Exit`，不应出现在可测试的 handler/service 中。

# 统一错误响应

```go
type apiError struct {
    Code    string `json:"code"`
    Message string `json:"message"`
}

func writeJSONError(w http.ResponseWriter, status int, code, message string) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    _ = json.NewEncoder(w).Encode(apiError{Code: code, Message: message})
}
```

> [!note] 先写 `WriteHeader`
> HTTP 状态码必须在写入响应 body 前确定；`Encode` 可能立刻写入 body，晚设置状态会得到默认的 `200 OK`。

# 把输入边界写完整

JSON API 需要限制 body、拒绝未知字段，并确认输入只有一个 JSON 值。否则超大请求可能消耗内存，拼写错误字段会被静默忽略，尾随垃圾数据也可能漏过。

```go
func decodeJSON(w http.ResponseWriter, r *http.Request, dst any) error {
    r.Body = http.MaxBytesReader(w, r.Body, 1<<20) // 示例值按接口决定
    dec := json.NewDecoder(r.Body)
    dec.DisallowUnknownFields()
    if err := dec.Decode(dst); err != nil {
        return fmt.Errorf("decode request: %w", err)
    }
    if err := dec.Decode(&struct{}{}); err != io.EOF {
        if err == nil { return errors.New("request body must contain one JSON value") }
        return fmt.Errorf("decode trailing data: %w", err)
    }
    return nil
}
```

语法校验后仍需业务校验，例如名称长度、枚举取值和跨字段约束。唯一键冲突通常映射为 `409 Conflict`；作为网关时上游依赖超时可映射为 `504 Gateway Timeout`；其他依赖超时按服务角色和契约选择状态；未知内部错误返回稳定错误码，不把 SQL 或堆栈暴露给客户端。

# Middleware 的控制流

标准 middleware 是 `func(http.Handler) http.Handler`。越靠外层越早收到请求、越晚看到响应结束，因此 panic recovery、request ID、访问日志、认证、超时的顺序会影响可见上下文。

```go
func requestID(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        id := r.Header.Get("X-Request-ID")
        if id == "" { id = newRequestID() }
        ctx := context.WithValue(r.Context(), requestIDKey{}, id)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

只把跨层真正需要且属于请求范围的元数据放入 context；业务参数仍用显式参数。认证确认主体是谁，授权判断该主体能否操作当前资源，两者不能混为一谈。

# Server 与 Client 都要有超时

不要直接使用没有边界配置的 `http.ListenAndServe` 作为生产入口：

```go
srv := &http.Server{
    Addr:              ":8080",
    Handler:           mux,
    ReadHeaderTimeout: 5 * time.Second,
    IdleTimeout:       60 * time.Second,
    MaxHeaderBytes:    1 << 20,
}
```

具体值必须根据负载和代理链测量。写超时对 streaming/长轮询有额外约束，需要按接口设计。出站请求使用复用的 `http.Client` 和配置合理的 `Transport`；不要每次创建新 client，也不要只依赖默认的无总超时行为。

官方参考：[net/http package](https://pkg.go.dev/net/http)、[encoding/json package](https://pkg.go.dev/encoding/json)。

# 动手验证

给 `GET /hello` 和 `POST /todos` 写 `httptest`：分别检查成功 JSON、错误方法、未知字段、第二个 JSON 值、body 超限和服务层错误。方法路由的 405 与 `Allow` 响应由当前 `ServeMux` 负责；请求体超限应识别 `*http.MaxBytesError` 并映射为 413，而不是一律返回 400。

**参考资料：** 下一步：[02-Routing Validation and Errors (路由校验与错误)](<./02-Routing Validation and Errors (路由校验与错误).md>)

# 从请求到响应：一次 POST 的判断顺序

先用 method/path 找到 handler，再限制输入大小、解码、校验和授权，最后调用 service 并映射结果。以创建 todo 为例：`{"title":"learn"}` 可以进入 service；`{"titel":"learn"}` 应在解码阶段拒绝，不能先写库再发现错误。未知字段策略属于 API 契约：严格拒绝有利于发现拼写错误，但增加字段时要考虑旧服务如何处理新客户端。

响应一旦开始写出，状态码不能再改；因此先完成可能失败的校验与业务操作，再写 status/body。编码或网络写失败可能发生在头部发出后，此时只能记录或中断响应，不能保证再返回 JSON 错误。服务角色是网关时下游超时可映射 504；本服务自己的数据库超时则按契约选择 5xx，不必一律 504。

中间件 `A(B(handler))` 的顺序是 A 入、B 入、handler、B 出、A 出；如果 B 拒绝请求而不调用 next，handler 不会执行。客户端提供的 request ID 是不可信数据，应限制长度和字符，或由服务生成；它不是身份凭证。

## 自测：状态为何仍是 200？

先 `w.Write([]byte("x"))`，再 `w.WriteHeader(400)`，客户端通常看到什么？

> [!note]- 答案
> 首次写 body 隐式提交 200；后续设置 400 太晚。应先判定并写入状态，再写 body。

# 考察题目

## 1. 动手题

写 POST JSON handler，限制请求体、拒绝未知字段和多余 JSON 值；测试非法输入和中间件调用顺序。

> [!note]- 验收要点
> 错误响应稳定，非法请求不进入业务写入；中间件不替代资源级授权。

## 2. 机制追问

一个 Go handler 解码 JSON 后直接写数据库，最少还缺哪些边界？

> [!note]- 参考答案
> 需限制请求体、拒绝非法或多余字段、校验业务约束，统一错误映射与超时；中间件处理身份、日志等横切逻辑但不代替业务授权。

> 相关：[[06-HTTP Protocol (HTTP 协议)]] · [[04-HTTP Service Design (HTTP 服务设计)]]
