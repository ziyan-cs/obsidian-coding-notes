---
study_stage: backlog
review_due:
tags: [topic/concurrency, topic/consistency, topic/distributed-systems]
---

> [!abstract] 本篇要点
> Raft 把共识拆为领导者选举、日志复制和安全约束；只有多数派确认且满足提交规则的日志才能成为已提交状态。它解决复制状态机一致性，不自动解决业务事务。

# Raft Leader Election (Raft领导者选举)

**本节要点：** Raft 角色（Leader/Candidate/Follower）、任期、选举流程、随机超时时间

## Raft 角色与任期

### 三种角色

```
Leader（领导者）     → 处理客户端请求、管理日志复制
Candidate（候选者）  → 参与 Leader 选举
Follower（跟随者）   → 被动接受 Leader 的日志
```

**正常状态流转：**

```
Follower ->（选举超时，发起选举）-> Candidate ->（获得多数票）-> Leader
                                              ->（再次超时）-> 新一轮 Candidate
Leader ->（收到更高任期请求）-> Follower
```

### 任期（Term）

```
Term 1        Term 2        Term 3          Term 4
[Leader A]    [无 Leader]   [Leader B]      [Leader C]
    |            |             |               |
    |----选举----X---选举------|---正常操作------|----
    |            |   (split vote)  |           |
```

- Raft 时间被划分为不同 Term，每个 Term 以选举开始
- 每个 Term 最多有一个 Leader
- 如果选举失败（split vote），该 Term 无 Leader；候选者在下一次选举超时后发起更高任期选举

## 选举流程

```
1. Follower 在 election timeout 内未收到 Leader 心跳
   -> 转为 Candidate
   -> 任期 +1
   -> 给自己投票
   -> 向其他节点发送 RequestVote RPC

2. 收到 RequestVote 的节点：
   - 若 Candidate 任期不旧，当前任期尚未投给其他候选者，且候选者日志至少同样新
   - 则投票给该 Candidate

3. 获得超过半数投票的 Candidate 成为 Leader
   -> 立即发送心跳（AppendEntries RPC）确立权威
   -> 重置其他节点的选举超时
```

```text
选举计时器示意（非可编译实现）：
  在持锁状态下循环等待，使用截止时间和谓词处理虚假唤醒；
  合法心跳或投票等事件按协议重置截止时间。
  超时后持锁检查角色与任期，更新 term、投自己并先持久化；
  释放锁后并行发送带日志末项信息的 RequestVote。
  每份回复重新持锁检查任期、角色与投票去重；更高任期则退为 follower。
  用托管任务和 RPC 超时管理生命周期；不可让后台任务引用已销毁的局部计数器。
```
原示意中的条件变量超时和并发投票逻辑只是框架；超时需可重置、线程要可取消，且多数门槛必须以包含自身的总节点数计算。

### C++ 局部并发示例：单轮回复收集

下面是可编译的局部模型，而不是共识实现。互斥锁保护共享投票状态；带谓词的条件变量等待处理虚假唤醒与超时，RPC 模拟在线程间并发执行，退出前 join 保证引用有效。超时仅停止等待，不能取消正在运行的 RPC；示例线程立即返回，真实系统需要有界 RPC、取消与线程生命周期管理。

```cpp
// C++17: g++ -std=c++17 -pthread -O2 demo.cpp && ./a.out
#include <cassert>
#include <chrono>
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <thread>
#include <vector>
using namespace std::chrono_literals;

// 仅演示一轮本地投票收集；不实现 Raft RPC、任期持久化或选举。
struct Round {
    std::mutex mu;
    std::condition_variable cv;
    const int total;
    int votes = 1; // 自己的一票
    bool cancelled = false;
    std::vector<bool> seen;
    explicit Round(int n) : total(n), seen(n, false) { seen[0] = true; }
    void reply(int peer, bool granted) {
        std::lock_guard<std::mutex> lock(mu);
        if (cancelled || peer <= 0 || peer >= total || seen[peer]) return;
        seen[peer] = true;
        if (granted) ++votes;
        cv.notify_all();
    }
    void cancel() {
        std::lock_guard<std::mutex> lock(mu);
        cancelled = true;
        cv.notify_all();
    }
    bool wait_until(std::chrono::steady_clock::time_point deadline) {
        std::unique_lock<std::mutex> lock(mu);
        cv.wait_until(lock, deadline, [&] { return cancelled || votes > total / 2; });
        return !cancelled && votes > total / 2;
    }
};
int main() {
    {
        Round r(5);
        std::vector<std::thread> workers;
        for (int id = 1; id < 5; ++id)
            workers.emplace_back([&r, id] { r.reply(id, id <= 2); });
        bool won = r.wait_until(std::chrono::steady_clock::now() + 1s);
        for (auto& t : workers) t.join(); // r 存活至所有线程结束
        assert(won && r.votes == 3);
    }
    {
        Round r(5); // 反例：自身 + 同一节点重复回复 != 多数
        std::thread worker([&] { r.reply(1, true); r.reply(1, true); });
        worker.join();
        assert(!r.wait_until(std::chrono::steady_clock::now() + 10ms));
        assert(r.votes == 2);
    }
    {
        Round r(3);
        std::thread worker([&] { r.cancel(); });
        assert(!r.wait_until(std::chrono::steady_clock::now() + 1s));
        worker.join();
    }
    std::cout << "majority=3/5 duplicate=2/5 timeout cancel=ok\n";
}
```

`wait_until` 使用固定截止时间；真实选举计时器遇合法事件应在锁内更新截止时间并通知等待者、重新计算。每次回复需在锁内验证当前任期与候选者角色、去重，更高任期需持久化并退位；这里均未实现，也不模拟网络或日志。`cancel` 只演示本地唤醒，不是完整协议取消。

## 随机超时时间

**为什么要随机？** 避免 split vote（多个节点同时成为 Candidate，各得一半票）：

```
如果没有随机超时：
  所有 Follower 同时超时 -> 同时成为 Candidate
  -> 互相不投票 -> 选举失败 -> 新 Term 再次同时超时
  -> 活锁（选举永不成功）

有随机超时（150-300ms）：
  大概率某个 Follower 先超时 -> 在其他节点超时前
  发送 RequestVote -> 获得多数票 -> 发送心跳
  -> 其他节点收到心跳，重置定时器
```

## 选举限制

**合法当选 Leader 必须包含所有已提交日志；判断投票时检查的是候选者末项与投票者末项：**

```
Candidate 的 RequestVote 中带上自己最后一条日志的 (term, index)
Follower 投票前比较：
  - Candidate 的最后一条日志 term > 自己的 => 投票
  - 同 term 时 Candidate 的日志 index >= 自己的 => 投票
  - 否则不投票

这个限制保证 Leader 一定包含所有已提交的日志
```

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | 选举超时时间 | 随机区间以降低 split vote；具体数值由网络与实现配置决定 |
> | 成为 Leader 条件 | 获得半数以上投票 |
> | 任期作用 | 逻辑时钟，防止过期 Leader 发出指令 |
> | 日志完整性限制 | 候选者日志至少与其投票多数中每个投票者一样新 |
> | 新 Leader 第一件事 | 发送心跳（空 AppendEntries）确立权威 |
>

> [!tip]- **工程要点**
> 选举 timeout 应显著大于稳定网络中的心跳与调度抖动，同时满足故障恢复目标；具体比例和 etcd 默认值都应以当前版本文档/部署测量验证。实现中还要防止过期 RPC、并发状态迁移和没有取消的后台线程。

>
>

# Raft Log Replication (Raft日志复制)

**本节要点：** 日志结构、日志复制流程、日志匹配特性、Leader 崩溃处理

## Raft 日志结构

每条日志条目包含：**状态机命令 + 任期号 + 索引号**

```
Leader 视角的日志：

  Term:  1     1     1     2     2     3     3
  Index: 1     2     3     4     5     6     7
        ┌────┬────┬────┬────┬────┬────┬────┐
        │x=3 │y=1 │y=9 │x=2 │x=5 │z=3 │z=7 │  -> 应用到状态机
        └────┴────┴────┴────┴────┴────┴────┘
         已提交并应用              已提交   未提交（未同步多数）
```

## 日志复制流程

```text
Client               Leader              Follower 1          Follower 2
  │                     │                     │                   │
  ├── Proposal:         │                     │                   │
  │   SET x=3 ─────────→│                     │                   │
  │                     ├── Append log        │                   │
  │                     │   locally           │                   │
  │                     │   (uncommitted)     │                   │
  │                     ├── AppendEntries ────→│                   │
  │                     │   RPC               │                   │
  │                     ├── AppendEntries ──────────────────────→│
  │                     │   RPC               │                   │
  │                     │◄── Success ─────────┤                   │
  │                     │◄── Success ────────────────────────────┤
  │                     │                     │                   │
  │    Majority acknowledged → commit          │                   │
  │                     │                     │                   │
  │                     ├── Mark log as       │                   │
  │                     │   committed         │                   │
  │◄──── Return success ┤                     │                   │
  │                     │                     │                   │
  │                     ├── Next AppendEntries│                   │
  │                     │   (with commitIndex)───────→            │
  │                     ├── Next AppendEntries│                   │
  │                     │   (with commitIndex)───────────────────→│
  │                     │                     │                   │
  │                     │  Follwers see commitIndex                │
  │                     │  → apply to state machine               │
```

**关键点：**
1. Leader 收到客户端请求，先将日志追加到自己的日志
2. 并行向所有 Follower 发送 AppendEntries RPC
3. 当前任期的条目持久化于多数节点且满足提交规则后可直接提交，之前任期条目可随前缀间接提交
4. Leader 应用到状态机后回复客户端
5. 后续的心跳/AppendEntries 会携带最新 commitIndex 通知 Follower 提交

## 日志匹配特性

Raft 的**核心一致性保证**——两条关键性质：

```
1. 如果不同节点上有两条日志条目具有相同的 index 和 term
   则它们存储的命令相同（内容一致）

2. 如果不同节点上有两条日志条目具有相同的 index 和 term
   则它们之前的所有日志也一致

实现方式：
AppendEntries RPC 携带 prevLogIndex 和 prevLogTerm
- Follower 检查自己的日志在 prevLogIndex 位置是否为 prevLogTerm
- 如果不匹配 -> 拒绝该 AppendEntries
- Leader 收到拒绝 -> 回退 prevLogIndex 重试（最终找到一致点）
```

## Leader 崩溃恢复

```
正常：    S1(L) 1 1 1 2 2 3
          S2    1 1 1 2 2 3
          S3    1 1 1 2

Leader S1 崩溃后：
S3 不能获得 S2 的票：S2 的最后日志任期更高；若 S1 故障，S3 无法获得多数票

Raft 规则：Leader 强制覆写 Follower 中与自己不一致的日志条目
在 Raft 的协议与持久化假设成立时，冲突修复只覆盖未提交条目；已提交条目不会被后续合法日志覆盖
```

## 日志压缩与快照

```
日志会无限增长 -> 需要快照压缩

快照包含：
- 当前状态机状态（如 KV 数据库的全部键值）
- 快照状态机实际包含的最后一条已应用日志的 index 和 term（lastIncludedIndex/Term，不能用尚未应用的 commitIndex 替代）
- 截至该位置生效、恢复所需的集群配置；具体存储与恢复依实现而定

     ┌───────────────────────────────┐
     │          Snapshot             │
     │  lastIncludedIndex = 5        │
     │  lastIncludedTerm = 2         │
     │  state machine data: {...}    │
     └───────────────────────────────┘
     ↑ 可以丢弃 index <= 5 的日志
```

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | 日志何时算提交 | 当前任期条目满足多数持久化可直接提交，旧任期条目由之后提交的前缀间接提交 |
> | 日志匹配特性 | 相同 index/term 则内容和之前日志完全一致 |
> | Leader 覆写 | Leader 可以强制覆写 Follower 的不一致日志（未提交的） |
> | 什么是快照 | 状态机状态的"照片"，用于截断日志 |
> | 客户端请求何时返回 | 日志提交+应用到状态机后 |
>

> [!tip]- **工程要点**
> Raft 提交延迟通常受形成多数确认所需的响应及本地持久化制约；不必等待所有副本。生产环境通常 3-5 节点，3 节点允许 1 故障，5 节点允许 2 故障。磁盘 I/O 是 Raft 的主要瓶颈——建议 SSD。批量写入可大幅提升吞吐（如 etcd 的 txn 合并多个操作）。

>
>

# Raft Safety and Membership (Raft安全性与成员变更)

**本节要点：** Raft 安全性保证（Election Safety / Leader Completeness / State Machine Safety）、成员变更、联合共识

## Raft 安全性保证

Raft 保证以下安全性：

### 1. Election Safety（选举安全）

**一个 Term 内最多只有一个 Leader**

```
同一 Term 内，一个节点最多投出一票
获得多数票的 Candidate 成为 Leader
不可能出现两个节点都获得多数票
```

### 2. Leader Completeness（Leader 完整性）

**Leader 一定包含所有已提交的日志**

```
原因：
- 已提交的日志存在于多数节点
- 候选者需要获得多数票才能成为 Leader
- 多数派之间必有交集
- 投票时检查候选者日志是否至少和自己一样新
- 结合日志匹配及当前任期提交规则，通过归纳得到 Leader Completeness
```

### 3. State Machine Safety（状态机安全）

**如果某个节点将某条日志应用到状态机，其他节点不会在该位置应用不同的日志**

```
原因：日志匹配特性保证日志内容一致
只有 Leader 能提交日志，提交的日志一定是多数派一致的
```

### 4. Log Matching（日志匹配）

若两份日志在同一 index 的 term 相同，则该位置及其之前的条目一致；这是日志匹配性质，不意味着不同 term 的同一 index 必然相同。

## 成员变更（集群扩容/缩容）

下述联合共识是 [Raft 论文](https://raft.github.io/raft.pdf)的模型；具体产品的成员变更 API、学习者与单节点变更限制应另查产品文档。

Raft 成员变更的最大挑战——**不能直接从旧配置直接切换到新配置**（可能同时出现两个 Majority）：

```
旧配置：{A, B, C}  -> 新配置：{A, B, C, D, E}
直接切换问题：
  - 旧配置的多数派：A, B（2/3）
  - 新配置的多数派：C, D, E（3/5）
  - 这两个集合可以没有交集！
  - 可能选出两个 Leader，导致脑裂
```

### 联合共识（Joint Consensus）

```
联合共识（Joint Consensus）两阶段变更：

阶段 1：进入 Cold+New
  - 选举需要 Cold 多数 AND Cnew 多数
  - 联合配置条目提交需要 Cold 多数 AND Cnew 多数

阶段 2：完全切换到 Cnew
  - Leader 追加并按相应规则提交 Cnew；各节点何时采用配置取决于协议实现
  - 论文模型在节点将配置条目加入本地日志时即使用最新配置，未提交也可能生效；
    不代表提交时所有节点已收到或同时切换。被覆盖的配置按协议回退。

单节点变更（部分 etcd 版本/接口支持的方案；另有联合共识，须核对版本和 API）：
  一次只增删一个节点 → 新旧多数派必有交集
  3→4 扩容：A,B,C → A,B,C,D
  任一旧多数派与任一新多数派都存在交集；这不是只展示一对多数派的例子就能证明的
  单节点变更仍需协议限制并发变更及配置生效时机，不能仅凭集合交集保证安全
```

## 节点恢复

```
节点恢复流程：
1. Follower/Candidate 超时未收到 Leader 消息 → 发起选举
2. 若落后太多 → Leader 通过 InstallSnapshot RPC 发送快照
3. 重启后从磁盘恢复持久化状态（currentTerm, votedFor, log[]）
4. 从快照恢复状态机
5. 以 Follower 身份启动
```

## 持久化

Raft 节点需要持久化的状态：

| 字段 | 说明 |
|------|------|
| currentTerm | 当前任期（重启后避免重复投票） |
| votedFor | 当前任期投给了谁 |
| log[] | 日志条目（未提交的也要持久化） |
| lastApplied | 最后应用位置；是否持久化取决于状态机和恢复设计 |
| snapshot | 最新的快照 |

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | 脑裂如何防止 | Leader Completeness + 多数派保证 |
> | 成员变更问题 | 新旧配置多数派可能无交集 |
> | 联合共识 | 两个阶段的多数派各需多数 |
> | 单节点变更 | 一次只增减一个，更简单 |
> | InstallSnapshot | 落后节点通过快照追赶 |
>

> [!tip]- **工程要点**
> etcd 的成员变更方式和配置生效点依版本、API 和实现而定；不要混用论文与产品语义。生产环境 Raft 集群通常为 3 或 5 节点。3 节点允许 1 故障，5 节点允许 2 故障。偶数节点（4/6）没有优势（多数派为 3/4 或 4/6，故障容限相同但多了节点）。

>

# 考察题目

## 1. 动手题

手推三节点 Raft：领导者写一条日志，只复制到一个追随者后领导者故障；记录新领导者和提交状态。

> [!note]- 验收要点
> 判断多数派与当前任期提交规则，不能把客户端收到请求当已提交。

## 2. 机制追问

Raft 领导者收到写请求后，什么时候可以认为日志已提交？

> [!note]- 参考答案
> 当前任期日志在多数节点持久化并满足提交规则后可提交；领导者再应用状态机并传播提交索引，单节点写入不等于集群提交。

## 具体推演：多数副本上存在不等于旧任期条目可直接提交

三节点 A、B、C，A 在 term 1 将 index 1 的 x 复制到 B，随后失联；假设此前没有完成提交。B 在 term 2 获 A 或 C 的多数投票成为 leader；它不能仅凭 x 已在 A、B 上就按当前任期规则直接宣称 x 已提交。B 追加 term 2 的空操作或业务条目到多数并提交后，其前缀中的 x 也随之间接提交。若 A 在失联前已经完成提交，即使响应丢失，合法新 leader 也必须包含 x。客户端超时并不能判断提交结果，需要请求 ID 和应用层去重。

**安全依赖：** 投票时先比较最后日志任期再比较索引，且同任期最多投一票；持久化任期、投票和日志后才能回复相关 RPC。选举安全和 leader 完整性还依赖日志匹配与当前任期提交规则，不是“多数交集”一句话即可证明。`lastApplied` 是否持久化取决于状态机恢复方案；持久化状态机通常需要与应用进度一致地恢复，不能机械照搬字段表。安全读需读屏障或满足严格时钟假设的租约等协议；仅认为自己是 leader 不够，隔离的旧 leader 可能仍以为自己在位。

**自测：** 5 节点写入仅 2 份时未达多数；3 份且该条属于 leader 当前任期、已按协议持久化，才可直接推进提交。稳定领导者、多数节点可通信及合理超时是活性的前提，网络永久分区时安全不意味着必定完成。
