---
study_stage: backlog
review_due:
tags: [language/python, topic/concurrency, topic/resource-management]
---

> [!abstract] 本篇要点
> `asyncio` 适合大量可等待的 I/O；CPU 密集计算仍应使用进程、原生扩展或专门服务。

# 事件循环心智模型

协程运行到 `await` 时，如果所等待的操作尚未完成，就把执行权交还事件循环。事件循环选择其他可运行任务；操作完成后，原任务才有机会继续。因此异步提高的是等待期间的利用率，不会自动缩短 CPU 计算。

- coroutine 是可暂停的计算描述；调用 `async def` 函数只得到协程对象。
- task 把协程安排进事件循环，并保存结果或异常。
- `await` 表达依赖关系；它不是新线程，也不保证并行。
- 在协程里直接调用阻塞库或长时间计算，会卡住同一事件循环上的其他任务。

```text
task A: run ---- await network ........ resume
task B:      run ---- await database ........ resume
event loop chooses runnable work; it cannot preempt blocking Python code
```

# 有界并发

无限制创建 task 会同时消耗连接、内存、文件描述符并压垮下游。并发控制必须靠 queue、semaphore 或固定 worker 数表达。

```python
import asyncio

async def fetch_one(client, url, limit):
    async with limit:
        async with asyncio.timeout(3):
            return await client.get(url)

async def run_batch(client, urls: list[str]):
    if len(urls) > 100:
        raise ValueError("one batch may contain at most 100 URLs")
    limit = asyncio.Semaphore(20)
    async with asyncio.TaskGroup() as group:
        tasks = [group.create_task(fetch_one(client, u, limit)) for u in urls]
    return [task.result() for task in tasks]
```

示例只处理大小受限的一批输入，不规定生产参数。Semaphore 限制同时进入网络操作的数量，**不限制已创建 task 的数量**，所以示例先限制批大小。并发数和 timeout 应根据下游容量、连接池、延迟基线与资源限制测量。输入可能无限到来时，应使用有界 queue 和固定 worker 数，让生产速度受消费者容量约束。

# timeout、取消与失败

timeout 触发后要让取消继续传播，并在 `finally` 或异步 context manager 中释放连接、锁和临时资源。不要捕获 `CancelledError` 后悄悄继续，否则服务关闭时任务可能无法收敛。

重试只适合瞬态故障，并且要有：

- 最大次数或总时间预算；
- 指数退避与随机抖动；
- 幂等请求或幂等键；
- 对永久错误、限流和取消的单独处理。

`TaskGroup` 和 `asyncio.timeout` 从 Python 3.11 提供。TaskGroup 将子任务生命周期约束在同一作用域；一个任务以非取消异常失败时，会协调取消其余任务并以异常组报告。消费者应明确选择“整批失败”还是“逐项收集失败”，不要假定 TaskGroup 会自动返回部分成功结果。

# 阻塞与 CPU 工作

| 工作负载 | 优先模型 | 边界 |
| --- | --- | --- |
| 少量顺序 I/O | 同步代码 | 最容易阅读与调试 |
| 支持异步 API 的大量网络 I/O | `asyncio` | 需要有界并发与取消 |
| 暂无异步接口的短阻塞 I/O | `asyncio.to_thread` | 不用于逃避 CPU 瓶颈 |
| 默认 CPython 构建中的纯 Python CPU 密集计算 | 进程池 | 绕开通常启用的 GIL；参数复制、启动与回收有成本 |
| 已有高性能算法 | 原生扩展或独立服务 | 明确内存、ABI 或网络边界 |

CPython 从 3.13 起另有可选的 free-threaded 构建，可让线程并行执行 Python 代码，但它不是默认构建，第三方扩展兼容性和性能仍需验证。即便运行在这种构建上，也要为共享状态显式同步，不能依赖内置容器的当前实现细节。见 [Python free-threading 指南](https://docs.python.org/3/howto/free-threading-python.html) 与 [threading 官方文档](https://docs.python.org/3/library/threading.html)。

# 排查顺序

先记录任务数、队列长度、成功率、timeout、P95/P99 与事件循环延迟。若吞吐下降，检查是否存在阻塞调用、无界任务、连接池排队、下游限流或重试风暴，而不是先增加并发。

**参考资料：** [Coroutines and Tasks](https://docs.python.org/3/library/asyncio-task.html) · [Synchronization Primitives](https://docs.python.org/3/library/asyncio-sync.html) · [concurrent.futures](https://docs.python.org/3/library/concurrent.futures.html)


# 用假客户端观察并发与失败

把下面代码接在 `run_batch` 定义后运行。假客户端用睡眠模拟可取消的 I/O，不访问网络；25 个任务都被创建，但同时进入 `get` 的最多 20 个。第二次故意让一个请求失败，检查其余任务的 `finally` 已执行。

```python
class FakeClient:
    def __init__(self, fail=False):
        self.active = 0
        self.peak = 0
        self.fail = fail

    async def get(self, url):
        self.active += 1
        self.peak = max(self.peak, self.active)
        try:
            if self.fail and url == 'bad':
                await asyncio.sleep(0)
                raise ValueError('bad response')
            await asyncio.sleep(0.01)
            return url
        finally:
            self.active -= 1

async def demo():
    client = FakeClient()
    assert await run_batch(client, [str(i) for i in range(25)]) == [str(i) for i in range(25)]
    assert client.peak <= 20 and client.active == 0
    broken = FakeClient(fail=True)
    try:
        await run_batch(broken, ['bad', 'slow'])
    except ExceptionGroup as group:
        assert any(isinstance(e, ValueError) for e in group.exceptions)
    else:
        raise AssertionError('batch must fail')
    assert broken.active == 0
    print('async contract OK')

asyncio.run(demo())
```

此处 3 秒超时从**取得信号量之后**开始，排队时间不包含在内；若有整体 deadline，应在批次外另设预算。假客户端的清理并不能证明真实 HTTP 客户端的连接已关闭；接入时还要验证客户端自身的异步关闭和取消语义。`to_thread` 的等待者取消不等于底层线程被强制停止。


# 考察题目

## 1. 动手题

写异步批量 GET，限制同时最多 5 个请求；取消主任务后断言所有子任务退出且连接关闭。

> [!note]- 验收要点
> 用有界信号量或队列，设置总超时并在 finally 中回收任务；不能只限制任务创建速度。

## 2. 机制追问

异步请求数量不设上限，为什么单线程事件循环仍可能耗尽资源？

> [!note]- 参考答案
> 每个任务仍占连接、内存和下游容量；用信号量或队列限制并发，传播取消与超时，确保异常和退出时任务可回收。

## 3. 边界自测

100 个任务受 20 个信号量许可约束，是否只创建了 20 个 task？超时是否覆盖排队？

> [!note]- 参考答案
> 不是，100 个都已创建，最多 20 个同时进入受控段；本例超时在取得许可后开始，不覆盖排队。需要整体预算时在外层设置超时。
