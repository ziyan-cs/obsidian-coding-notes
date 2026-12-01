---
study_stage: backlog
review_due:
tags: [topic/caching, topic/performance]
---

> [!abstract] 本篇要点
> Redis 主线程串行执行命令以简化共享状态，但网络、持久化和后台释放并非都在同一线程。客户端必须处理连接池、超时、重试、阻塞命令和大 key，避免把故障放大。

# Redis Event Loop (Redis 事件循环)

**本节要点：** Redis 单线程模型、I/O 多路复用、为何单线程还快、瓶颈在哪里

## Redis 单线程模型

Redis 的多数命令执行路径以单线程事件循环为核心；网络 I/O、持久化和后台任务的线程/进程模型随版本与配置而变：

```text
┌──────────────┐
│  Client      │
│  Connections │
│  (N clients) │
└──────┬───────┘
       │
       ▼
┌──────────────────────┐
│  epoll/kqueue        │
│  Event Notification  │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────────┐
│  Main Thread             │
│  Event Loop (aeMain)     │
└──────┬───────────────────┘
       │
       ▼
┌──────────────────┐
│  Read Event →    │
│  Parse Command   │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  Execute Command │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  Write Result    │
│  Back to Client  │
└──────┬───────────┘
       │
       └──────→ (next round → epoll/kqueue)
```

**注意：** 以下是 Redis 6 的简化模型；后续版本的 I/O 线程职责可能变化，多数常规命令执行仍以主线程串行为核心，须查目标版本。

## 为什么单线程还这么快

| 原因 | 说明 |
|------|------|
| **纯内存操作** | 避免普通磁盘访问，但延迟仍受数据结构、CPU、缓存未命中与网络影响 |
| **I/O 多路复用** | 在 Linux 常用 epoll，其他平台可用不同事件后端 |
| **非阻塞 I/O** | 不等待就绪事件，事件循环高效轮询 |
| **命令执行路径简单** | 串行命令避免这一核心路径的大量共享数据锁竞争，但网络线程、后台任务与系统调度并非“全进程无锁无切换” |
| **数据结构优化** | SDS、listpack、哈希表、跳表等在不同规模与访问模式下权衡内存和 CPU |

### 延迟先分解再归因

一次请求的总延迟包含排队、网络往返、命令执行、响应传输及客户端自身开销。Redis 在内存执行不等于“瓶颈通常只在网络”：大 key、大集合遍历、Lua/Functions、过期清理、持久化、fork、缺页或 CPU 饱和都可能拉高尾延迟。用客户端端到端直方图、`SLOWLOG`、`LATENCY`、CPU/内存指标与网络测量定位，不背固定硬件纳秒或倍数。[Redis 延迟排查](https://redis.io/docs/latest/management/optimization/latency/)

## I/O 多路复用

```c
// 概念伪代码：非 Redis 源码，不可直接编译或据此推断当前版本内部结构

void aeMain(aeEventLoop *eventLoop) {
    while (!eventLoop->stop) {
        // 阻塞等待事件（最多等待设定的时间）
        aeProcessEvents(eventLoop, AE_ALL_EVENTS);
    }
}

int aeProcessEvents(aeEventLoop *el, int flags) {
    // 调用 epoll_wait 获取就绪事件
    int numevents = epoll_wait(el->epfd, events, AE_SETSIZE, tvp);

    for (int j = 0; j < numevents; j++) {
        aeFileEvent *fe = &el->events[events[j].data.fd];

        // 处理读事件（客户端发请求）
        if (events[j].events & EPOLLIN)
            fe->rfileProc(el, fd, fe->clientData, mask);

        // 处理写事件（发结果给客户端）
        if (events[j].events & EPOLLOUT)
            fe->wfileProc(el, fd, fe->clientData, mask);
    }
}
```

**epoll 的优势：** 应用可等待就绪事件而无需用户态线性扫描所有连接；其内部复杂度与实际成本不能只用一个 O(1) 概括。

## 单线程的问题

| 问题 | 影响 | 解决方案 |
|------|------|---------|
| 单个慢命令阻塞所有 | `KEYS *`、`HGETALL` 大 hash | 按类型使用 `SCAN`、`HSCAN`、`SSCAN` 等分批迭代 |
| CPU 密集型操作 | 计算耗时操作的 QPS 下降 | 分布式部署多个实例 |
| 大 key 操作 | 阻塞时间与 key 大小成正比 | `UNLINK`（异步删除）、拆分大 key |
| Lua 脚本超时 | 脚本内循环或死循环 | 限制脚本工作量；超时阈值不等于自动回滚或安全中断 |

### 什么命令慢

```bash
slowlog-log-slower-than 10000  # 单位微秒（默认 10ms）
slowlog-max-len 128
slowlog get 10                 # 获取最近 10 条慢查询

KEYS *         # 遍历所有 key（O(N)），禁止生产使用
SMEMBERS       # 取大集合全部成员，O(N)
HGETALL        # 取大 hash 全部字段
SORT           # 排序 O(N+M*logM)
LTRIM / LREM   # 列表操作可能 O(N)
```

## Redis 6.0 多线程 I/O

```ini
io-threads 4          # 配置示例，不是通用默认值；先确认部署版本和 CPU 预算
io-threads-do-reads yes  # 启用多线程读取
```

**多线程 I/O 模型：**

```text
Main Thread                       I/O Threads
    │                                  │
    ├── epoll_wait to get ready events │
    │  (running)                       │
    │                                  │
    ├── Distribute read tasks ────────→│
    │                                  ├── Parallel read from
    │                                  │   socket connections
    │◄──── Return results ─────────────┤
    │                                  │
    ├── Execute commands sequentially  │
    │  (still single-threaded)         │
    │                                  │
    ├── Distribute write tasks ───────→│
    │                                  ├── Parallel write back
    │                                  │   to socket connections
    │◄──── Completion ─────────────────┤
    │                                  │
    ├── Next round of event loop       │
```

多数常规命令仍由主事件循环串行执行，但这不意味着客户端并发读写天然安全：跨多条命令仍会交错，业务不变量要用原子命令、事务、Lua/Functions 或上层并发控制表达。

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | Redis 为什么快 | 内存访问、多路复用和数据结构等共同作用；仍需实测 |
> | 单线程的瓶颈 | 可能是 CPU、网络、慢命令或客户端排队，应测量 |
> | 什么场景 Redis 不够 | 多核 CPU 无法充分利用 → 开多个实例 |
> | KEYS 代替方案 | `SCAN 0 MATCH * COUNT 1000` 游标迭代 |
> | 多线程 I/O 做了什么 | 读请求/写响应多线程，命令执行仍然是单线程 |
>

> [!tip]- **工程要点**
> 生产环境避免 `KEYS *`，对大 key 使用 `SCAN`、拆分与异步删除等策略。通过 `redis-cli --bigkeys` 与慢日志定位问题；延迟目标必须由部署拓扑、SLO 和本机测量确定，不能背固定 1ms/5ms 阈值。

>
>
关联：[Redis Data Structures (Redis 数据结构)](<./01-Redis Data Structures (Redis 数据结构).md>)

# Redis Client Integration (Redis 客户端集成)

**本节要点：** hiredis 同步/异步 API、连接池设计、Pipeline 批量操作、Redis 项目集成模式

## hiredis 库

Redis 官方 C 客户端库，轻量、同步/异步 API 支持。

### 编译链接

```bash
git clone https://github.com/redis/hiredis.git
cd hiredis && make && make install
```

### 同步 API

> [!warning] 历史示意，非健壮示例：下列命令和 pipeline 未检查空 reply、错误类型和返回值；勿直接运行于生产。

```cpp
#include <hiredis/hiredis.h>
#include <iostream>

int main() {
    // 连接 Redis（默认 127.0.0.1:6379）
    redisContext *c = redisConnect("127.0.0.1", 6379);
    if (c == NULL || c->err) {
        std::cerr << "Connection error: " << (c ? c->errstr : "allocation failed") << std::endl;
        if (c) redisFree(c);
        return 1;
    }

    // 执行命令
    redisReply *reply = (redisReply*)redisCommand(c, "SET key1 value1");
    std::cout << "SET: " << reply->str << std::endl;
    freeReplyObject(reply);

    reply = (redisReply*)redisCommand(c, "GET key1");
    if (reply->type == REDIS_REPLY_STRING) {
        std::cout << "GET: " << reply->str << std::endl;
    }
    freeReplyObject(reply);

    // 批量 Pipeline
    redisAppendCommand(c, "SET k1 v1");
    redisAppendCommand(c, "SET k2 v2");
    redisAppendCommand(c, "GET k1");

    redisReply *r1, *r2, *r3;
    redisGetReply(c, (void**)&r1); freeReplyObject(r1);
    redisGetReply(c, (void**)&r2); freeReplyObject(r2);
    redisGetReply(c, (void**)&r3);
    if (r3->type == REDIS_REPLY_STRING)
        std::cout << "Pipeline GET: " << r3->str << std::endl;
    freeReplyObject(r3);

    redisFree(c);
    return 0;
}
```

### 异步 API（基于 libevent）

> [!warning] 历史结构示意，缺少头文件与错误、生命周期和 reply 类型处理，不是可直接编译运行的完整程序。

```cpp
#include <hiredis/async.h>
#include <hiredis/adapters/libevent.h>
#include <event.h>

void onConnect(const redisAsyncContext *c, int status) {
    if (status != REDIS_OK) {
        std::cerr << "Error: " << c->errstr << std::endl;
        return;
    }
    std::cout << "Connected!" << std::endl;
}

void onCallback(redisAsyncContext *c, void *r, void *privdata) {
    redisReply *reply = (redisReply*)r;
    if (reply == NULL) return;
    std::cout << "Callback: " << reply->str << std::endl;
}

int main() {
    event_base *base = event_base_new();
    redisAsyncContext *ac = redisAsyncConnect("127.0.0.1", 6379);
    redisLibeventAttach(ac, base);

    redisAsyncSetConnectCallback(ac, onConnect);
    redisAsyncCommand(ac, onCallback, NULL, "GET mykey");

    event_base_dispatch(base);
    redisAsyncFree(ac);
    return 0;
}
```

## 连接池设计（C++ 简单实现）

```cpp
class RedisPool {
    struct Connection {
        redisContext *ctx;
        bool in_use;
    };
    std::vector<Connection> pool_;
    std::mutex mtx_;
    std::condition_variable cv_;

public:
    RedisPool(int size) {
        for (int i = 0; i < size; i++) {
            redisContext *c = redisConnect("127.0.0.1", 6379);
            pool_.push_back({c, false});
        }
    }

    redisContext* get() {
        std::unique_lock<std::mutex> lock(mtx_);
        cv_.wait(lock, [this] {
            for (auto& conn : pool_)
                if (!conn.in_use) return true;
            return false;
        });
        for (auto& conn : pool_) {
            if (!conn.in_use) {
                conn.in_use = true;
                return conn.ctx;
            }
        }
        return nullptr; // unreachable
    }

    void put(redisContext *ctx) {
        std::lock_guard<std::mutex> lock(mtx_);
        for (auto& conn : pool_) {
            if (conn.ctx == ctx) {
                conn.in_use = false;
                cv_.notify_one();
                return;
            }
        }
    }
};
```

## 项目集成架构

```
┌──────────────────────────┐
│  Business Code           │
│  get/set/incr            │
└──────┬───────────────────┘
       ↓
┌──────────────────────────┐
│  Cache Abstraction Layer │  ← 统一接口，支持序列化/压缩/降级
│  CacheClient             │
└──────┬───────────────────┘
       ↓
┌──────────────────────────┐
│  Redis Connection Pool   │  ← 连接复用，避免频繁建立 TCP
│  (hiredis)               │
└──────┬───────────────────┘
       ↓
┌──────────────────────────┐
│  Redis Cluster           │
└──────────────────────────┘
```

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | redisCommand 的返回值 | `redisReply*`，用完必须 `freeReplyObject` |
> | Pipeline 为什么快 | 批量减少等待 RTT；不保证只用一次发送或接收系统调用 |
> | 连接池的必要性 | TCP 连接建立开销大（三次握手 + 认证） |
> | 异步 hiredis 依赖 | 需要事件库（libevent/libev） |
> | 序列化方式 | JSON / protobuf / MessagePack |
>

> [!tip]- **工程要点**
> 生产环境推荐使用 Pipeline 批量操作（收益取决于批量大小、RTT 和负载）。注意 Pipeline 无事务性，中间失败不影响后续命令。超时预算由端到端 SLO、网络与服务负载实测决定，避免长时间等待。

>
>

**参考资料：** 下一步：[05-Nginx Proxy and Load Balancing (Nginx 代理与负载均衡)](<./05-Nginx Proxy and Load Balancing (Nginx 代理与负载均衡).md>)


# 客户端故障边界

上面 hiredis 同步/异步和连接池代码仅为历史结构示意，**不可直接投入生产**：应检查每次命令和 `redisGetReply` 的返回值与 reply 类型（包括 NIL/ERROR），空指针不可解引用；断线后的连接不可直接归池。池需要析构关闭、借用超时、RAII 归还和损坏连接重建，且同步 context 不应无保护地并发共享。异步 context 的生命周期和断线回调须遵循所用 hiredis 版本，不能在回调中假设 reply 一定是字符串。

写入超时只表示客户端没有及时收到回复，不表示服务端未执行：重试 `INCR` 可能重复加一。使用业务幂等键与服务端原子去重，或由业务决定是否重试。Pipeline 减少往返但不保证事务，也不保证一次系统调用；失败时部分命令可能已执行。`SCAN` 允许重复、不是快照，调用方应去重并接受并发修改语义。

# 考察题目

## 1. 动手题

并发 100 个请求共用小连接池，记录排队、慢命令和超时；调整池大小与命令策略各一次。

> [!note]- 验收要点
> 定位客户端等待和服务端执行的贡献；重试有上限，不能制造放大风暴。

## 2. 机制追问

客户端请求 Redis 偶发超时，为什么不能只调大超时？

> [!note]- 参考答案
> 可能是网络、连接池、慢命令、服务端阻塞或排队；先量化各段延迟，设置连接和并发上限，再决定降级或重试。

> 相关：[[02-Redis Cache Patterns (Redis 缓存模式)]]
