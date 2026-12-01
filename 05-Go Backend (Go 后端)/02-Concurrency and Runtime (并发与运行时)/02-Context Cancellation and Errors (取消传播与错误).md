---
study_stage: backlog
review_due:
tags: [language/go, topic/concurrency, topic/error-handling, topic/resource-management]
---

> [!abstract] 本篇要点
> `context.Context` 用来沿调用链传递取消、截止时间与请求范围元数据；它不是任意参数包，也不是可选的全局变量。

# 取消传播检查表

1. handler 是否将 request context 传给 service？
2. service 是否将它传给数据库、HTTP client、消息操作？
3. worker 的 `select` 是否监听 `ctx.Done()`？
4. 超时后是否停止重试和后台写入，而不是仅向客户端返回错误？

# 最小取消示例

```go
package lesson

import (
    "context"
    "time"
)

func work(ctx context.Context) error {
    timer := time.NewTimer(time.Second)
    defer timer.Stop()
    select {
    case <-timer.C:
        return nil
    case <-ctx.Done():
        return ctx.Err()
    }
}

func runExample() error {
    ctx, cancel := context.WithTimeout(context.Background(), 50*time.Millisecond)
    defer cancel()
    return work(ctx) // 通常返回 context.DeadlineExceeded
}
```

`cancel` 必须被调用，即使 timeout 最终会触发；这样可尽早释放派生 context 关联的资源。真实 I/O 应优先使用 `http.NewRequestWithContext`、`QueryContext` 等支持 context 的 API，而不是只在入口处检查一次。

# 谁创建，谁负责取消

context 形成一棵派生树：父节点取消会递归通知所有子节点，子节点取消不会影响父节点或兄弟节点。创建 `WithCancel`、`WithTimeout`、`WithDeadline` 的一方拥有对应的 `CancelFunc`，应在工作完成后调用它。

```text
request context
├── database timeout (80 ms)
├── inventory RPC timeout (120 ms)
└── audit task
```

请求范围 goroutine 通常继承 request context；真正需要脱离请求继续执行的工作不能简单换成 `context.Background()` 后放任不管，而应交给拥有独立生命周期、队列、重试和关闭协议的后台组件。

Go 1.20+ 的 `context.WithCancelCause` 可以保留取消原因。调用方仍用 `errors.Is(err, context.Canceled)` 判断取消类别，用 `context.Cause(ctx)` 获取更具体的诊断原因；不要让内部原因直接泄漏为 HTTP 响应。

# 并发子任务与错误收敛

多个子任务属于同一个请求时，需要“一个失败就取消其余任务，并等待全部退出”。可以使用 `errgroup.WithContext`，也可以显式组合 `WaitGroup`、错误通道与 cancel；关键不是库名，而是不能提前返回后留下 goroutine。

```go
g, ctx := errgroup.WithContext(ctx)
g.Go(func() error { return loadUser(ctx) })
g.Go(func() error { return loadOrders(ctx) })
if err := g.Wait(); err != nil {
    return fmt.Errorf("load dashboard: %w", err)
}
```

通道发送也可能永久阻塞。生产者应同时监听取消：

```go
select {
case out <- value:
    return nil
case <-ctx.Done():
    return ctx.Err()
}
```

# 错误语义与测试

`context.Canceled` 表示主动取消，`context.DeadlineExceeded` 表示截止时间已过；底层库可能包装它们，因此用 `errors.Is`，不要比较错误字符串。服务端还要区分客户端取消、自己设置的依赖超时和内部故障，它们对应不同日志级别、指标与 HTTP/RPC 映射。

测试不要依赖长时间 `Sleep`。使用短但有余量的 timeout，或通过通道确认 worker 已启动，再执行 cancel 并等待退出：

```go
ctx, cancel := context.WithCancel(context.Background())
done := make(chan struct{})
go func() { defer close(done); _ = work(ctx) }()
cancel()
select {
case <-done:
case <-time.After(time.Second):
    t.Fatal("worker did not stop after cancellation")
}
```

官方参考：[Go blog: Context](https://go.dev/blog/context)、[context package](https://pkg.go.dev/context)、[errgroup package](https://pkg.go.dev/golang.org/x/sync/errgroup)。

# 动手验证

把 `work` 改成调用支持 context 的 HTTP 请求或数据库 `QueryContext`，分别验证主动取消、自己设的超时、下游报错和正常返回。每条路径都等待子 goroutine 退出；若使用 `errgroup`，先把 `golang.org/x/sync/errgroup` 明确加入 module 依赖。错误分类使用 `errors.Is`，不要比较字符串。

**参考资料：** 下一步：[03-Scheduler GC and Memory (调度 GC 与内存)](<./03-Scheduler GC and Memory (调度 GC 与内存).md>)

# 考察题目

## 1. 动手题

HTTP handler 调用下游模拟慢查询；客户端取消后测试下游在限定时间内退出。

> [!note]- 验收要点
> 同一 context 沿调用链传递，创建子 context 者调用 cancel；不泄漏 goroutine 或连接。

## 2. 机制追问

HTTP 请求取消后，下游查询仍继续运行，最常见的缺口是什么？

> [!note]- 参考答案
> 调用链没有传递同一个 context，或阻塞操作不支持取消；每层传递 deadline/cancel，创建者负责调用 cancel，并验证任务和连接最终退出。


# 从请求到下游：边界与反例

context 的取消是通知，不会强行终止 goroutine、撤销已提交事务或保证远端没有收到请求。超时后重试写操作可能重复执行，应先设计幂等键或查询最终状态。传给库的 context 要贯穿整个阻塞调用；仅在调用前检查一次 `ctx.Err()` 不能中断后续不支持取消的调用。父 deadline 比子 timeout 更早时，子任务受更早的截止时间约束。

上面的 `work` 的 select 在定时器和取消同时就绪时可选任一分支；示例里的“通常”不是严格时序保证。`errgroup` 片段是调用示意而非完整程序；其派生 context 在首个任务失败或 `Wait` 返回时取消，不能在 `Wait` 后继续用于后续工作。

## 可执行取消测试

将本篇最小取消示例保存为 `work.go`，以下保存为 `work_test.go`，执行 `go mod init example.com/lesson`（已有模块则跳过）及 `go test -race -v`。该测试使用已取消的 context，验证取消错误；并发取消与真实网络/数据库驱动仍需单独集成测试。

```go
package lesson

import (
    "context"
    "errors"
    "testing"
)

func TestWorkCanceled(t *testing.T) {
    ctx, cancel := context.WithCancel(context.Background())
    cancel()
    if err := work(ctx); !errors.Is(err, context.Canceled) {
        t.Fatalf("expected canceled, got %v", err)
    }
}
```

## 自测与答案

1. 子 context 取消会取消父 context 吗？> 答：不会；父取消才向子孙传播。
2. `WithTimeout` 返回的 cancel 为何即使成功也要调用？> 答：及时释放计时器及父子关联资源，不必等到 deadline。
3. 下游写入超时是否一定没有成功？> 答：不一定；结果可能未知，重试前要保证幂等或核实状态。
