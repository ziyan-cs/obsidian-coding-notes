---
study_stage: backlog
review_due:
tags: [topic/concurrency, topic/networking]
---

> [!abstract] 本篇要点
> Reactor 将 I/O 就绪事件分发给对应处理器；扩展到多线程时仍需明确连接状态归属、跨线程回传和队列背压。

# Reactor Pattern (Reactor模式)

**本节要点：** Reactor 单线程模型、事件循环与回调，适用于 IO 密集型场景。代表例子是 Redis 6.0 之前的网络处理部分。

## 模型结构

```text
┌───────────────────────────────────────────────┐
│  Single Thread                                │
├───────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────┐  │
│  │  Reactor (epoll_wait event loop)        │  │
│  └──────────────────┬──────────────────────┘  │
│                     │ event arrives           │
│                     ▼                         │
│  ┌─────────────────────────────────────────┐  │
│  │  Event Dispatcher                       │  │
│  └──────┬─────────────┬──────────────┬─────┘  │
│         │ new conn    │ I/O event    │ I/O ev │
│         ▼             ▼              ▼        │
│  ┌──────────┐  ┌──────────────┐ ┌──────────┐  │
│  │ Acceptor │  │ Handler A    │ │ Handler B│  │
│  │accept()  │  │read→proc→wr  │ │read→proc→│  │
│  └────┬─────┘  └──────────────┘ └──────────┘  │
│       │ register new fd                       │
│       └──────────────→ Reactor                │
└───────────────────────────────────────────────┘
```

## 事件循环骨架

以下是流程伪代码，不是完整的 C++ 类。真实实现要检查 `epoll_wait` / `epoll_ctl` 错误，管理 fd 与连接对象的生命周期，并处理读写不完整、关闭和 fd 复用。

```text
while running:
    events = poller.wait()
    for event in events:
        if event.belongs_to_listener:
            accept_until_EAGAIN()
            register_new_connections()
        else:
            connection = find_live_connection(event.token)
            if connection:
                connection.handle_ready(event.flags)
```

## 工作流程

1. Reactor 调用 `epoll_wait()` 等待事件
2. 新连接事件 → Acceptor 调用 `accept()`，注册新 fd 到 Reactor
3. 读写事件 → Handler 负责 `read()` → 业务处理 → `write()`
4. 回到步骤 1

## 优点

- 连接状态由同一线程管理时，通常不需要为这些状态加跨线程锁
- 适合 I/O 密集、业务逻辑极轻的场景

## 缺点

- **业务处理阻塞 = 所有连接阻塞**：单线程中一旦某个 Handler 业务处理耗时，整个 Reactor 卡住
- 无法利用多核 CPU
- 不适合有计算密集型业务的场景

> 单 Reactor 的优势是连接状态集中、同步简单；但业务处理、慢系统调用或大回复仍可能阻塞事件循环。不能把“内存操作”理解为绝无阻塞；具体产品是否采用多线程 I/O 也随版本与配置变化。

# Reactor Threading Models (Reactor线程模型)

**本节要点：** 单 Reactor 多线程模型分离 IO 线程与工作线程，通过任务队列缓解业务处理阻塞，同时引入线程安全问题。

## IO 线程与工作线程
```text
┌───────────────────────────────────────────┐
│  Main Thread (Reactor)                    │
├───────────────────────────────────────────┤
│  ┌─────────────────────────────────────┐  │
│  │  Reactor (epoll_wait)               │  │
│  └──────────────────┬──────────────────┘  │
│                     │                     │
│                     ▼                     │
│  ┌─────────────────────────────────────┐  │
│  │  Event Dispatcher                   │  │
│  └──────┬──────────────────┬───────────┘  │
│         │ new conn         │ I/O readable │
│         ▼                  ▼              │
│  ┌──────────┐     ┌───────────────────┐   │
│  │ Acceptor │     │  submit to pool   │   │
│  └──────────┘     └───────────────────┘   │
│       │ register fd                       │
│       └──────────→ Reactor                │
└─────────────────────┬─────────────────────┘
                      │
                      │ tasks
                      ▼
┌───────────────────────────────────────────┐
│  Worker Thread Pool                       │
├──────────┬──────────┬─────────────────────┤
│ Worker 1 │ Worker 2 │  Worker 3           │
│ business │ business │  business           │
│ logic    │ logic    │  logic              │
└──────────┴──────────┴─────────────────────┘
```

## 任务交接与连接生命周期

以下是**流程伪代码**，不是可直接编译的 C++ 类。之前常见的 `read()` 后直接用返回值构造 `std::string(buf, n)` 存在缺陷：`n` 可为 `-1`（错误）或 `0`（对端关闭），且一次读取不一定是一条完整消息；异步 lambda 捕获裸 `this` 还可能在连接关闭后悬空。

```text
I/O thread: read until EAGAIN / EOF / error; feed bytes into frame parser
            only dispatch complete request and immutable data to bounded pool
            if queue full: pause read / reject / apply per-connection backpressure
worker:     process request without touching socket or Connection mutable state
            post result plus connection identity/generation to its owner loop
I/O thread: check connection is still live and request ordering policy
            append response to write buffer; enable writable notification
```

连接对象通常由所属 loop 管理；跨线程结果用可验证的连接 token、generation 或受控 `weak_ptr` 关联，不能假定 fd 数值未被复用。停止时先拒绝新任务，再排空或取消队列，最后等待 worker；队列容量与每连接在途数都必须有限。

## 一次请求的执行路径
1. 主线程 Reactor 监听事件，Acceptor 接受新连接
2. 读事件到来，Handler 在所属 I/O 线程增量读取和分帧，只将完整请求投递给有界线程池
3. 工作线程处理业务逻辑
4. 工作线程将结果投递回 Reactor；所属 I/O 线程更新 write buffer 与 `EPOLLOUT`

## 收益
- 业务计算从 I/O loop 移走，减少其阻塞事件分发的时间；仍须限制队列与每连接在途任务
- 能利用多核 CPU

## 边界与代价
- **单 Reactor 仍是瓶颈**：所有 I/O 事件都在一个线程处理
- 工作线程不直接写 fd；结果排回连接所属 loop，由该线程更新写缓冲与发送状态

相比单 Reactor 单线程，此模型把业务计算卸载到 worker，但连接 I/O 与状态仍归 Reactor 线程所有；如果主 loop 饱和，再考虑拆分为多个 I/O loop。

# Multi Reactor Architecture (多Reactor架构)

> 本节以主 Reactor 接收、多个子 Reactor 分管连接的**一种设计**为例；Muduo/Netty 可参考，但 Nginx 的 master/worker 多进程不能画成下面这张线程分发图。

```text
┌────────────────────────────────────────────────┐
│  Main Thread (Main Reactor)                    │
├────────────────────────────────────────────────┤
│  Main Reactor                                  │
│  epoll on listening fd                         │
│  Handles accept() only                         │
└──────────┬────────────┬──────────────┬─────────┘
           │ new conn   │ new conn     │ new conn
           ▼            ▼              ▼
┌─────────────────────────────────────────────────┐
│  Sub Reactors (one event loop per thread)       │
├──────────────┬────────────────┬─────────────────┤
│ Sub Rctr 1   │  Sub Reactor 2 │  Sub Reactor N  │
│ ┌──────────┐ │  ┌──────────┐  │  ┌──────────┐   │
│ │  epoll   │ │  │  epoll   │  │  │  epoll   │   │
│ │  Handler │ │  │  Handler │  │  │  Handler │   │
│ │ rd/pr/wr │ │  │ rd/pr/wr │  │  │ rd/pr/wr │   │
│ │ Thread 1 │ │  │ Thread 2 │  │  │ Thread N │   │
│ └──────────┘ │  └──────────┘  │  └──────────┘   │
└───────┬──────┴────────┬───────┴────────┬────────┘
        │               │                │
        └───────┬───────┴────────┬───────┘
                │   (optional)   │
                ▼                ▼
      ┌─────────────────────────────────────┐
      │     Thread Pool (CPU-intensive)     │
      └─────────────────────────────────────┘
```

## "One Loop Per Thread" 的含义

每个 Sub Reactor 是一个独立的 **event loop**，运行在自己的线程中，负责一批连接的 I/O。若连接状态只由所属线程修改，这部分状态可避免跨线程锁；工作队列、共享缓存、统计与连接迁移仍需同步。

## 连接分配与处理流程
1. Main Reactor 只监听 listening fd，`accept()` 新连接
2. 通过负载均衡策略（轮询、最少连接）将新连接的 fd 分配给某个 Sub Reactor
3. 各 Sub Reactor 在自己的线程中独立运行 event loop，处理分配给它的所有连接的读写
4. 业务逻辑若复杂，可再投递给线程池处理

## 核心优势

|特性|说明|
|---|---|
|accept 可隔离|Main Reactor 专职 accept，但自身仍可能成为瓶颈|
|I/O 充分并行|N 个 Sub Reactor 并行处理，充分利用多核|
|减少连接状态锁|同一连接的可变状态归所属 loop，跨线程共享部分仍需同步|
|扩展取决于测量|线程数与吞吐受负载、共享资源和硬件约束，不保证线性扩展|

## 与前两种模型的对比

|模型|线程数|accept|I/O|业务处理|适用场景|
|---|---|---|---|---|---|
|单 Reactor 单线程|1|主线程|主线程|主线程|轻量服务（Redis）|
|单 Reactor 多线程|1 + N|主线程|主线程|线程池|中等并发|
|主从 Reactor 多线程|1 + M + N|主线程|M 个子线程|线程池（可选）|高并发生产环境|

# Proactor 模式（补充对比）

Reactor 和 Proactor 的根本区别在于 **I/O 操作由谁来执行**：

|        | Reactor（同步 I/O）           | Proactor（异步 I/O）            |
| ------ | ------------------------- | --------------------------- |
| I/O 操作 | 应用程序自己调用 read/write       | 操作系统完成 I/O，再通知应用            |
| 事件通知时机 | "fd 可读/可写了，你来读"           | "数据已经读好了，放在这里"              |
| 代表实现   | Linux epoll（配合非阻塞 socket） | Windows IOCP、Linux io_uring |
| 编程复杂度  | 较低                        | 较高                          |

> epoll 提供就绪通知，常用于 Reactor；io_uring 提供提交与完成队列，可用于完成驱动设计，也支持其他操作。性能取决于负载与实现，必须实测。

## 实际框架对应

| 框架/项目       | 模型                                                              |
| ----------- | --------------------------------------------------------------- |
| Redis（6.0前） | 单 Reactor 单线程                                                   |
| Nginx       | master/worker 多进程，各 worker 独立事件循环                          |
| Netty       | 主从 Reactor 多线程（Boss Group + Worker Group）                       |
| Muduo（陈硕）   | 主从 Reactor，one loop per thread                                  |
| Node.js     | 单 Reactor 单线程（libuv event loop）+ 线程池（libuv threadpool，处理文件 I/O） |
| Tokio（Rust） | 主从 Reactor 多线程（work-stealing 调度）                                |

> **Nginx 说明**：Nginx 采用 master/worker 多进程架构，worker 各自运行事件循环；它**不是**主 Reactor accept 后分发给子 Reactor 的 Muduo/Netty 式主从模型。历史上 worker 通过 accept_mutex（或新版 EPOLLEXCLUSIVE / SO_REUSEPORT）竞争共享监听 socket，具体机制随版本与配置不同，实现时按所用版本核对官方文档。

> [!tip]- **工程要点**
> 主从 Reactor 是一种常见的连接分片方案，不是所有高并发服务的唯一标准架构。它减少连接内部的跨线程共享，但任务队列、全局资源与观测仍可能需要锁；还要验证子 loop 负载、热点连接和关闭时跨线程回调的生命周期。
>

**参考资料：** 下一步：[03-Timers (定时器)](<./03-Timers (定时器).md>)

# 考察题目

## 1. 动手题

把耗时业务放事件循环里压测，再迁到有界工作队列；比较其他连接的 p99 延迟。

> [!note]- 验收要点
> 事件循环保持短回调，队列满时有拒绝或背压策略，任务退出可回收。

## 2. 机制追问

Reactor 为什么通常把 I/O 事件分发与业务计算分开？

> [!note]- 参考答案
> 事件循环应快速处理就绪、注册和连接状态，耗时业务会阻塞其他连接；需明确线程/队列边界、任务所有权和背压。

## 可实测：连接代际与过期回调

以下是完整 Python 3 小实验，保存为 `demo.py` 后运行 `python3 demo.py`。预期：当前结果接受，旧结果丢弃。这是状态机模型，不验证线程同步或实际 fd 分配。

```python
live = {7: 2}  # fd 7 已经被新连接复用
def deliver(fd, generation):
    return live.get(fd) == generation
assert deliver(7, 2) and not deliver(7, 1)
print("当前结果接受，旧结果丢弃")
```
