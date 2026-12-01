---
study_stage: backlog
review_due:
tags: [language/go, topic/observability, topic/reliability]
---

> [!abstract] 本篇要点
> 可观测性不是“多打日志”，而是让请求、依赖与资源状态能被度量、关联并用于决策。

# 从服务目标选择信号

面向请求的服务先看 RED：Rate、Errors、Duration；面向资源再看 USE：Utilization、Saturation、Errors。指标必须服务于 SLO 或排障问题，而不是因为“能采集”就全部保留。

| 信号 | 擅长回答 | 不适合单独回答 |
| --- | --- | --- |
| Metrics | 是否普遍变慢、错误率是否越界 | 某次请求为什么失败 |
| Logs | 当时发生了什么、错误上下文 | 全局趋势与精确分位数 |
| Traces | 时间花在哪个依赖和 span | 长期容量趋势 |
| Profiles | CPU、内存、锁热点在哪里 | 单次业务请求语义 |

延迟应使用 histogram 等可聚合分布计算分位数；不要对各实例已经算出的 P99 再做平均。标签不能放用户 ID、原始 URL 或随机 request ID 等高基数字段，否则时序数量会失控。

# 一条可关联的请求

```text
trace_id / request_id
   -> access log: method, route, status, duration
   -> metric: request_total, request_duration histogram
   -> trace: HTTP -> service -> SQL / Redis / message span
```

request ID 便于日志检索，trace ID 关联完整调用树；二者可以同时存在。错误日志保留错误链、稳定错误码和关键上下文，但不得记录 token、密码、完整请求体或个人敏感信息。

# Go 中的最小实现

标准库 `log/slog` 可以输出结构化日志。将稳定字段放在 logger 上，将请求字段放在单条事件中；错误使用稳定分类字段，完整错误链作为诊断属性。

```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil)).With(
    "service", "todo-api",
    "version", buildVersion,
)

logger.ErrorContext(ctx, "dependency call failed",
    "operation", "CreateTodo",
    "dependency", "mysql",
    "error_type", "timeout",
    "err", err,
)
```

HTTP middleware 若要记录 status 与响应字节数，需要包装 `ResponseWriter`；包装类型还要谨慎保留 `Flusher`、`Hijacker` 等可选接口，否则 streaming 或 WebSocket 行为会改变。只记录规范化 route pattern，不把包含 ID 的原始 path 当指标标签。

Go runtime 指标至少关注 goroutine、heap、GC、CPU 与文件描述符，再结合应用连接池、队列和依赖延迟。指标注册应发生一次；不要在每个请求里动态创建 collector。

OpenTelemetry 的 span 在入口创建并通过 `context.Context` 传播到 SQL、HTTP 和 RPC。只创建 span 不等于链路完整：出站请求必须注入 trace context，接收方必须提取，异步消息还要定义 producer/consumer 关系。

# 观测系统失效时

日志写入、指标导出和 trace exporter 不能无限阻塞业务请求。采用有界队列、批量、超时和丢弃计数；遥测后端不可用时业务应按设计降级。与此同时监控 exporter 失败、队列占用和丢弃量，否则“没有告警”可能只是观测管线已经断开。

官方参考：[log/slog package](https://pkg.go.dev/log/slog)、[OpenTelemetry Go](https://opentelemetry.io/docs/languages/go/)。

# 健康检查与运行边界

- startup 检查启动前置条件，避免尚未初始化就接流量。
- readiness 表示实例当前能否接收新请求；依赖故障是否导致不就绪要谨慎，避免所有实例同时摘除。
- liveness 只判断进程是否陷入必须重启的状态，不能把短暂下游故障当作重启理由。
- 优雅关闭先停止接收新流量，再等待在途请求与后台任务在期限内收敛。

pprof、调试接口和详细指标可能暴露内部信息，应限制在管理网络、鉴权或本机，不直接公开到互联网。

# 告警与事故处理

告警应指向用户影响或即将耗尽的容量，并附带运行手册。收到告警后按顺序确认影响范围、最近变更、资源饱和与依赖状态；先止损，再定位根因。

```text
symptom -> scope -> recent change -> dependency/resource evidence
        -> mitigate -> verify recovery -> preserve timeline -> root cause
```

上线前至少验证：仪表盘能显示流量、错误、尾延迟和饱和度；一条测试请求可从日志定位到 trace；readiness 与优雅关闭行为符合预期；回滚步骤真实可执行。

**参考资料：** [Go Diagnostics](https://go.dev/doc/diagnostics)

> [!info]- 关联笔记
> 日志、指标、追踪与 SLO 的共同语义见 [Observability Logs Metrics and Tracing (可观测性、日志、指标与追踪)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/05-Observability Logs Metrics and Tracing (可观测性、日志、指标与追踪).md>)；本篇聚焦 Go 服务中的 context、middleware、runtime 指标与关闭流程。

# 从告警到证据：一个超时案例

假设创建 todo 的尾延迟上升：先在同一时间窗口查看请求量、错误率和按路由聚合的延迟分布，确认是单实例还是普遍现象；再用一次失败请求的 request ID 找日志与 trace，比较数据库 span 耗时和连接池等待。若 trace 显示等待长，它是进一步调查的线索，不单独证明数据库是根因；还要核对池上限、活跃连接及数据库自身证据。先按运行手册止损，再验证错误率和延迟恢复。

直方图跨实例聚合要使用兼容的 bucket 边界和相同语义；先汇总 bucket 计数，再从分布估算分位数。平均各实例 P99 会掩盖流量权重和分布差异。日志中客户端传入的 ID 也需过滤长度与控制字符，避免注入；ID 应出现在日志或 trace，而非无界指标标签。

## 自测：readiness 与 liveness 同时依赖数据库会怎样？

> [!note]- 答案
> 短暂数据库故障可能让所有实例被重启，增加恢复压力。readiness 是否依赖数据库应按降级能力与摘流风险设计；liveness 通常只检查重启能修复的进程故障。

# 考察题目

## 1. 动手题

给 Go API 加请求 ID、耗时直方图与错误计数，注入一次依赖超时并追踪到原因。

> [!note]- 验收要点
> 指标区分路由和结果，日志能关联请求，标签不过度高基数且无秘密。

## 2. 机制追问

请求偶发超时，Go 服务最少应记录哪些可关联信号？

> [!note]- 参考答案
> 记录请求 ID、路由、状态、耗时与错误类别，结合延迟分位和依赖指标；避免高基数标签和敏感数据，保留排查路径。

> 相关：[[05-Observability Logs Metrics and Tracing (可观测性、日志、指标与追踪)]] · [[04-Testing and Observability (测试与可观测性)]]
