---
study_stage: backlog
review_due:
tags: [topic/concurrency, topic/consistency, topic/distributed-systems]
---

> [!abstract] 本篇要点
> Paxos 通过 proposal number 和多数派交集保证不会选择两个不同值；Prepare/Promise 与 Accept/Accepted 分别建立提案优先级和接受规则。工程实现通常使用 Multi-Paxos 降低重复协商成本。

# Paxos Overview (Paxos概览)

**本节要点：** Paxos 核心思想、Basic Paxos、Multi-Paxos、与 Raft 对比

# Paxos 简介

Paxos 是 Leslie Lamport 提出的分布式一致性算法，被认为是"分布式协议的基石"。

## Basic Paxos

Paxos 中三种角色：

```
Proposer（提议者） -> 提出提案
Acceptor（接受者） -> 投票决定是否接受提案
Learner（学习者）  -> 学习最终选定的值

一个节点可以同时充当多个角色
```

## 两阶段提案：Prepare 与 Accept

这里的“两阶段”是单值 Paxos 的协商过程，**不是**事务型 2PC 的 prepare/commit。提案只有在**多数 acceptor 接受同一编号和值**后才被选定；某一个 acceptor 回复 Accepted 并不代表全局已选定。

细节以 Lamport 的 [Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf) 为准。

```
第一阶段（Prepare）：
  Proposer -> 向 Acceptors 发送 Prepare(n)    // n 是提案编号
  Acceptor -> 若 n 高于已承诺的编号，则持久承诺不再接受较小编号的提案
            -> 回报自己已接受过的最高编号及其 value（如果有）

第二阶段（Accept）：
  Proposer -> 收到多数 Acceptors 的 Promise
            -> 如果有返回已接受的值，必须选返回值中编号最高者的 value
            -> 如果没有返回 value，可以自由选择 value
            -> 向 Acceptors 发送 Accept(n, value)
  Acceptor -> 若未承诺更高编号，则接受该提案并返回 Accepted
  多数 Accepted -> 该值被选定；Learner 才能安全学习结果
```

## Paxos 活锁问题

```
Proposer P1 发 Prepare(1) -> 获得多数 Promise
Proposer P2 发 Prepare(2) -> 获得更多 Promise
P1 的 Accept(1) 被拒绝（已有更大编号 Prepare）
P1 重试 Prepare(3) -> P2 的 Accept(2) 被拒绝
P2 重试 Prepare(4) -> ...
无限循环 -> 活锁！

解决方案：选一个 Distinguished Proposer（类似于 Raft 的 Leader）
使用 Leader 选举避免竞争 -> 这就是 Multi-Paxos 的思想
```

# Multi-Paxos（多实例优化）

Basic Paxos 的优化——选出一个稳定的 Leader，简化后续流程：

```
优化前（Basic Paxos）：每个值需要两轮 RTT
  客户端 -> Proposer -> Acceptors -> 两阶段 -> 决定一个值

优化后（Multi-Paxos）：
  1. 先选出一个 Leader（一轮 Prepare，获得 Promise）
  2. 在协议授予的稳定 leader 任期内，后续不同 index 可复用第一阶段；恢复未决值仍受约束
  3. 只需一轮 Accept 即可决定
  4. 类似 Raft 的日志复制
```

| | Basic Paxos | Multi-Paxos | Raft |
|--|------------|-------------|------|
| 选主 | 无 | 需要 | 需要 |
| 提案效率 | 2 轮 RTT | 1 轮 RTT（选主后） | 1 轮 RTT |
| 可理解性 | 极难 | 较难 | 简单 |

# Paxos 与 Raft

| 维度 | Paxos | Raft |
|------|-------|------|
| 设计哲学 | 最简理论模型 | 可理解性优先 |
| Leader 选举 | 未明确指定（Multi-Paxos 需要额外实现） | 心跳 + 随机超时（完整实现） |
| 日志复制 | 通过 Accept 消息 | AppendEntries RPC |
| 成员变更 | 复杂（需额外算法） | 联合共识 / 单节点变更 |
| 工业应用 | Google Chubby, Spanner | etcd, Consul, TiKV |

Raft 与 Multi-Paxos 都利用多数派和稳定 leader 降低正常路径开销，但选举限制、日志匹配、成员变更与可理解性设计不同；不把 Raft 直接等同为某个 Multi-Paxos 实现。

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | Paxos 两阶段 | Prepare（承诺）-> Accept（接受） |
> | Paxos 活锁 | 多个 Proposer 相互覆盖，导致无法达成一致 |
> | Multi-Paxos 优化 | 选主后省略 Prepare 阶段，一轮 Accept 决定 |
> | Raft vs Paxos | 目标相近，但安全规则和协议结构需要分别理解 |
> | Paxos 的应用 | Google Chubby（分布式锁），ZooKeeper 的 ZAB 受 Paxos 启发 |
>

> [!tip]- **工程要点**
> Paxos 理论价值极高但实现困难。实际操作中，新系统应优先选择 Raft（etcd/Consul/TiKV 已验证），而非从头实现 Paxos。了解 Paxos 有助于理解分布式一致性的本质。

>
>

**参考资料：** 下一步：[04-Distributed Transactions (分布式事务)](<./04-Distributed Transactions (分布式事务).md>)

# 考察题目

## 1. 动手题

手推两个提议者交错发送 prepare/accept，标出 promise、accepted 值与最终可选值。

> [!note]- 验收要点
> 多数派交集保证已选值不被新值覆盖；竞争可能延迟完成。

## 2. 机制追问

两个提议者竞争时，多数派交集为何有助于安全性，却不能自动保证活性？

> [!note]- 参考答案
> 任意多数派相交使后续提议能获知已接受值并遵守选择规则；持续竞争仍可能反复抢占，需要领导者或退避等活性机制。

## 两个提议者的逐步追踪

A、B、C 三个 acceptor，单个 slot，初始无承诺且无接受记录。P1 的编号 1 得到 A、B 的 promise，发送 `(1, X)`，A、B 接受，X 已被选定，即使 P1 的回复全部丢失也不改变事实。P2 以编号 2 prepare B、C：B 返回已接受 `(1, X)`，C 无记录；P2 必须选最高已接受编号对应的 X，不能改提 Y。若只查询 C 或忽略 B 返回值，发送 Y 并得到 B、C 接受，就会出现 X、Y 都被选定的反例。

多数派交集提供可见的证据，**选择最高编号已接受值**和持久 promise 才共同维持安全；若之前仅 A 接受而没有多数接受，X 尚未选定，但 P2 收到 A 的记录时仍需遵守选择规则。编号必须全局唯一且可比较（例如递增轮次加节点 ID），崩溃恢复后承诺和已接受记录不可丢失。接受与学习不同：值已由多数接受后 learner 可能因丢消息尚不知道。

Multi-Paxos 不是“多提议者扩展”的精确定义：它是用稳定 leader 在多个独立 slot 上复用经过协议约束的第一阶段；leader 更替后必须恢复未决 slot 的已接受值，不能无条件跳过 prepare。活锁由竞争不断抢占引起；稳定 leader 和最终可通信是常见活性条件，不是网络分区时的必然保证。

## 可运行模型：忽略已接受值会破坏安全

下面仅枚举一次确定的交错，Python 3 直接运行；它不是 Paxos 实现，也不是共识正确性证明，没有网络、持久化、恢复或并发调度。

```python
# 单 slot：P1 已获多数 promise，并让 A、B 接受 X
accepted = {"A": (1, "X"), "B": (1, "X"), "C": None}
chosen_x = sum(v == (1, "X") for v in accepted.values()) >= 2
# P2 prepare B、C：必须采用应答中编号最高的值
promises = [accepted[n] for n in ("B", "C") if accepted[n] is not None]
selected = max(promises, key=lambda item: item[0])[1]
assert chosen_x and selected == "X"
print("safe proposal:", selected)
# 反例：违反规则，P2 让 B、C 接受 Y；X 之前已被选定
bad = dict(accepted)
bad["B"] = bad["C"] = (2, "Y")
chosen_y = sum(v == (2, "Y") for v in bad.values()) >= 2
assert chosen_x and chosen_y
print("unsafe: both X and Y chosen")
```

预期输出：`safe proposal: X`，以及 `unsafe: both X and Y chosen`。反例保留历史中的 X 已选事实，而不是只检查最后快照；它展示规则必要性，不证明该规则单独充分。
