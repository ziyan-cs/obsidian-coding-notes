---
study_stage: backlog
review_due:
tags: [topic/api, topic/system-design]
---

> [!abstract] 本篇要点
> 比较分层、CQRS、事件驱动和微服务拆分的责任边界；模式用于解决约束，不是项目必须收集的名词。

# 分层架构（Layered Architecture）

分层先解决“协议、业务规则、持久化谁负责”的问题。下面的图是职责示意，不意味着 API Gateway 必须与进程内 handler 同层，也不意味着每个服务必须照图拆成三个部署单元：

```text
┌───────────────────────────────────────────┐
│  Layered Architecture                     │
├───────────────────────────────────────────┤
│  ┌─────────────────────────────────────┐  │
│  │  Presentation Layer                 │  │
│  │  (API Gateway / Nginx)              │  │
│  └──────────────────┬──────────────────┘  │
│                     │                     │
│                     ▼                     │
│  ┌─────────────────────────────────────┐  │
│  │  Business Logic Layer               │  │
│  │  (Service)                          │  │
│  └──────────────────┬──────────────────┘  │
│                     │                     │
│                     ▼                     │
│  ┌─────────────────────────────────────┐  │
│  │  Data Layer                         │  │
│  │  (DB / Cache)                       │  │
│  └─────────────────────────────────────┘  │
└───────────────────────────────────────────┘

┌───────────────────────────────────────────┐     ┌───────────────────────────────────────────┐
│  CQRS                                     │     │  Event-Driven Architecture                │
├───────────────────────────────────────────┤     ├───────────────────────────────────────────┤
│  ┌─────────────────┐  ┌───────────────┐   │     │  ┌──────────┐  ┌───────────┐  ┌─────────┐ │
│  │ Command (Write) │  │ Query (Read)  │   │     │  │Producer  │  │Message Q  │  │Consumer │ │
│  │ Insert/Update/  │  │ Select        │   │     │  │publish   │→ │(Kafka/    │→ │async    │ │
│  │ Delete          │  │               │   │     │  │events    │  │RabbitMQ)  │  │process  │ │
│  └─────────────────┘  └───────────────┘   │     │  └──────────┘  └───────────┘  └─────────┘ │
└───────────────────────────────────────────┘     └───────────────────────────────────────────┘
```

## C++ 项目目录结构

```
server/
├── cmake/                    # CMake 模块
├── src/
│   ├── handler/              # 接入层（HTTP/gRPC handler）
│   │   ├── user_handler.cpp
│   │   └── order_handler.cpp
│   ├── service/              # 业务层
│   │   ├── user_service.cpp
│   │   └── order_service.cpp
│   ├── repository/           # 数据层
│   │   ├── user_repo.cpp
│   │   └── cache_repo.cpp
│   ├── common/               # 公共类型、工具函数
│   │   ├── types.h
│   │   └── error.h
│   └── server.cpp            # main: 初始化、启动、关闭
├── proto/                    # Protobuf 定义
├── test/
│   ├── unit/
│   └── integration/
└── CMakeLists.txt
```

**分层原则：**
- **依赖方向**：协议 handler 调用业务 service，数据访问由 repository 隔离；若业务层定义所需接口，基础设施实现反向依赖该接口。
- **数据流**：handler 处理协议校验，service 维护业务不变量，repository 执行持久化。不要让数据库异常原文直接成为 HTTP/gRPC 响应。
- **错误策略**：返回 `Result`、`expected` 或异常都可以，但须统一约定边界转换、回滚与日志；`Result<T, Error>` 是示意类型，不是标准库现成 API。

# CQRS（命令查询职责分离）

CQRS 把修改状态的 command 与读取状态的 query 分成不同模型或接口。**最小形式可以仍使用同一个数据库**；只有当读写扩容、独立查询模型等需求足够强时才拆成不同存储。下面的图代表较复杂的双存储变体，不是 CQRS 的定义：

```
┌─────────────────────────────────────────────────────────┐
│ Client                                                  │
│   │──────> Command (Write) ───────> Write Model         │
│   │                 CreateOrder               (MySQL)   │
│   │                                                     │
│   │                        Async Replication            │
│   │                                 ▲                   │
│   │                                 │                   │
│   │<────── Query (Read) <───── Read Model               │
│   │               GetOrder                     (Redis)  │
└─────────────────────────────────────────────────────────┘
```

## 从单库读写分离开始

先在同一数据库中让 command 负责验证与修改，query 返回面向读取的 DTO；这已经是 CQRS 的一种实现，无需立刻引入消息队列或读库。若把读模型异步投影到另一个存储，就必须定义延迟可见性：写成功后立即查询是否允许读到旧值？订单支付后的确认页面若要求强一致，应读主库、返回版本/状态，或设计明确的等待机制。

```text
command: validate -> transaction(write model + outbox event) -> commit
relay:   publish outbox event -> retry on failure
projector: consume event idempotently -> update read model
query:   read projection; expose version/staleness policy when needed
```

“先提交数据库，再直接 publish”存在提交后进程崩溃导致事件丢失的窗口；“先 publish 再提交”则可能让消费者看到未提交或回滚的状态。Outbox 是一种把业务变更与待发布事件放进**同一数据库事务**的做法，但转发可能重复，消费者仍要幂等。不要把 CQRS 与 Event Sourcing 画等号，前者不要求保存事件作为唯一事实。

适用场景是读写模型确实不同、查询优化压力明显，且团队能承担投影延迟、重放与监控成本。普通 CRUD 先用单模型和索引往往更清楚。

# event-driven架构（Event-Driven）

服务之间通过事件（消息）async通信，不直接调用：

```
服务A ──publish──> Message Queue
                           │
                           ├────consume────> 服务B
                           │
                           └────consume────> 服务C
```

## 进程内回调与持久消息的区别

| 机制 | 能解决什么 | 不能承诺什么 |
| --- | --- | --- |
| 进程内事件总线/回调 | 同一进程内的模块通知 | 进程崩溃后不保证保留；回调异常、线程安全与对象生命周期需自管 |
| 持久消息代理 | 跨进程异步交付、削峰、重试 | 不自动提供数据库写入与发消息的原子性，也不保证消费者只执行一次 |

假设订单写库成功后要发通知：先确定“通知丢失可否接受”。不可丢时，用 outbox 或其他经过验证的协调机制；消费端按业务键幂等，并监控积压、死信与重放。若业务要求请求中立即知道下游结果，同步 RPC 反而更符合契约，不应为了“解耦”强行异步化。

## 微服务划分原则

| 原则 | 说明 | 反面案例 |
|------|------|---------|
| **按业务能力划边界** | 先保证高内聚与稳定契约，必要时再拆进程 | 按数据库表机械拆成大量小服务 |
| **数据所有权** | 一项数据的写入规则由明确的服务负责；物理上可共享集群/实例 | 多服务直接改同一张业务表且无所有者 |
| **接口协商** | 契约与调用方共同演进，提供兼容窗口 | 只由提供方单方面定 proto/API |
| **同步调用有预算** | 需要立即结果时可同步，但限定超时、重试和降级 | A → B → C 无界同步链、失败放大 |
| **独立部署是目标** | 版本兼容、数据迁移和可观测性支持错峰发布 | 每次改动必须同时部署所有服务 |

## 一种可选的多服务部署图

下图只帮助辨认网关、各服务数据所有权和异步消费者；初学项目不必从三个服务、三个数据库和 Kafka 起步。先做模块边界清楚的单体，只有独立扩缩容、团队职责或故障隔离确有收益时再拆。

```
                    ┌───────────────────┐
                    │  Client           │
                    │  (App/Web)        │
                    └────────┬──────────┘
                             │ HTTP/gRPC
                    ┌────────▼──────────┐
                    │  API Gateway      │  ← Nginx/Envoy (rate-limit, auth, route)
                    └────────┬──────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌────────────┐ ┌───────────┐ ┌────────────┐
        │ User Svc   │ │ Order Svc │ │ Payment Svc│  ← gRPC
        │ (C++)      │ │ (C++)     │ │ (C++)      │
        └─────┬──────┘ └────┬──────┘ └─────┬──────┘
              ▼             ▼              ▼
        ┌────────────┐ ┌───────────┐ ┌────────────┐
        │ User DB    │ │ Order DB  │ │ Payment DB │  ← dedicated DB
        │ (MySQL)    │ │ (MySQL)   │ │ (MySQL)    │
        └─────┬──────┘ └─────┬─────┘ └──────┬─────┘
              │              │              │
              └──────────────┼──────────────┘
                             ▼ async
                    ┌───────────────────┐
                    │  Message Queue    │  ← Kafka (event-driven)
                    └────────┬──────────┘
                             ▼
                    ┌───────────────────┐
                    │  Data Analysis    │
                    │  Notification Svc │
                    └───────────────────┘
```

# 如何判断是否需要升级架构

1. 先写出当前失败模式：是查询模型难维护、跨模块变更频繁、发布互相牵制，还是仅仅代码目录多？
2. 用单体分层和明确数据所有权解决局部问题；只有可量化的读写差异或团队边界，才引入 CQRS/服务拆分。
3. 若引入异步消息，补上写库与发布原子性、幂等、积压监控、重放和读模型延迟契约。
4. 若引入跨服务同步调用，画出最长调用链并分配总体 deadline；按故障注入验证下游变慢时是否级联失败。

把“模式名称”转换成这些可测试的不变量，才算真正理解架构。[CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) · [Event-driven architecture](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven)

# 考察题目

## 1. 动手题

给已有小服务画模块和部署图，再提出拆成两个服务的方案，列出新增的超时、数据一致性与运维成本。

> [!note]- 验收要点
> 拆分有明确职责与容量理由；接口、失败传播和回滚边界可测试。

## 2. 机制追问

把所有逻辑拆成微服务是否一定更清晰？

> [!note]- 参考答案
> 不会。拆分引入网络、部署、一致性和观测成本；先按职责和故障边界划分模块，只有独立扩展或交付需求支持时再引入服务边界。

> 相关：[[03-Requirements Architecture and Milestones (需求架构与里程碑)]]

## 可实测：消息重复与幂等

以下是完整 Python 3 小实验，保存为 `demo.py` 后运行 `python3 demo.py`。预期：重复投递后余额 8。这是进程内模型；生产中去重记录和业务修改须在同一持久事务内，且需处理并发。

```python
seen, balance = set(), 0
def apply(event_id, amount):
    global balance
    if event_id in seen: return
    seen.add(event_id); balance += amount
apply("e1", 5); apply("e1", 5); apply("e2", 3)
assert balance == 8
print("重复投递后余额", balance)
```
