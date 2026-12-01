---
study_stage: reference
review_due:
tags:
  - topic/concurrency
  - topic/learning
---

> [!abstract] 主题入口：并发
> 导航页，不解释机制。`concurrency` 出现在 8 个模块、26 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 并发在各模块的位置

## 01 基础能力

- [06-Processes and Threads (进程与线程)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/06-Processes and Threads (进程与线程).md>) — 能答：两个任务需要共享内存又要隔离故障，进程和线程如何取舍？
- [07-Context Switching and Scheduling (上下文切换与调度)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/07-Context Switching and Scheduling (上下文切换与调度).md>) — 能答：服务线程频繁切换但 CPU 利用率不高，可能在等什么？怎样验证？
- [10-Synchronization Primitives (同步原语)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/10-Synchronization Primitives (同步原语).md>) — 能答：条件变量通知已经发出，等待线程为何仍可能继续等待？正确写法是什么？
- [11-Deadlock Analysis and Recovery (死锁分析与恢复)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/11-Deadlock Analysis and Recovery (死锁分析与恢复).md>) — 能答：两把锁发生死锁，如何证明等待环并避免再次发生？

## 03 C++ 后端

- [08-Coroutines (协程)](<../../03-C++ Backend (C++ 后端)/03-Modern C++ (现代 C++)/08-Coroutines (协程).md>) — 能答：co_await 是否自动把计算移到另一个线程？协程对象最重要的资源是什么？
- [01-Threads Locks and Coordination (线程锁与协作)](<../../03-C++ Backend (C++ 后端)/05-Concurrency and Performance (并发与性能)/01-Threads Locks and Coordination (线程锁与协作).md>) — 能答：条件变量等待偶发卡死，如何检查共享状态与通知顺序？
- [02-Atomics and Memory Order (原子与内存序)](<../../03-C++ Backend (C++ 后端)/05-Concurrency and Performance (并发与性能)/02-Atomics and Memory Order (原子与内存序).md>) — 能答：线程 B 用 acquire 读取 flag，却仍可能看不到线程 A 的普通写，缺了什么条件？
- [03-Thread Pool (线程池)](<../../03-C++ Backend (C++ 后端)/05-Concurrency and Performance (并发与性能)/03-Thread Pool (线程池).md>) — 能答：线程池关闭时，已提交任务和新提交任务应如何处理？
- [04-Lock Free and Performance (无锁与性能)](<../../03-C++ Backend (C++ 后端)/05-Concurrency and Performance (并发与性能)/04-Lock Free and Performance (无锁与性能).md>) — 能答：CAS 成功是否意味着无锁栈正确且更快？

## 04 Python 工程

- [04-Async IO and Concurrency (异步 I-O 与并发)](<../../04-Python Engineering (Python 工程)/03-Backend Assistance (后端辅助)/04-Async IO and Concurrency (异步 I-O 与并发).md>) — 能答：异步请求数量不设上限，为什么单线程事件循环仍可能耗尽资源？

## 05 Go 后端

- [01-Goroutines Channels and sync (并发原语)](<../../05-Go Backend (Go 后端)/02-Concurrency and Runtime (并发与运行时)/01-Goroutines Channels and sync (并发原语).md>) — 能答：生产者退出后，消费者一直阻塞在 channel 上，谁应该关闭它？
- [02-Context Cancellation and Errors (取消传播与错误)](<../../05-Go Backend (Go 后端)/02-Concurrency and Runtime (并发与运行时)/02-Context Cancellation and Errors (取消传播与错误).md>) — 能答：HTTP 请求取消后，下游查询仍继续运行，最常见的缺口是什么？
- [03-Scheduler GC and Memory (调度 GC 与内存)](<../../05-Go Backend (Go 后端)/02-Concurrency and Runtime (并发与运行时)/03-Scheduler GC and Memory (调度 GC 与内存).md>) — 能答：服务延迟尖峰出现时，看到 GC 就能断定是 GC 导致吗？

## 06 系统与网络

- [04-Processes and IPC (进程与进程间通信)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/04-Processes and IPC (进程与进程间通信).md>) — 能答：父进程 fork 后子进程退出，却留下僵尸进程，为什么？
- [05-POSIX Thread Lifecycle (POSIX 线程生命周期)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/05-POSIX Thread Lifecycle (POSIX 线程生命周期).md>) — 能答：pthread 创建成功后不 join 也不 detach，会留下什么资源问题？
- [06-Thread Synchronization (线程同步)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/06-Thread Synchronization (线程同步).md>) — 能答：共享队列的消费者在条件变量上醒来却发现队列为空，属于错误吗？
- [01-Sockets and Event Loop (Socket 与事件循环)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/01-Sockets and Event Loop (Socket 与事件循环).md>) — 能答：非阻塞 socket 写入只成功一部分时，事件循环应如何处理？
- [02-Reactor Architecture (Reactor 架构)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/02-Reactor Architecture (Reactor 架构).md>) — 能答：Reactor 为什么通常把 I/O 事件分发与业务计算分开？

## 07 数据系统与分布式

- [05-Transactions and Isolation (事务与隔离级别)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/05-Transactions and Isolation (事务与隔离级别).md>) — 能答：两个事务都先读后写，结果违反业务约束，隔离级别能自动防止吗？
- [06-MVCC and Read Views (MVCC 与 Read View)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/06-MVCC and Read Views (MVCC 与 Read View).md>) — 能答：同一 RR 事务先快照读到旧值，随后 SELECT FOR UPDATE 可能看到什么？为什么？
- [07-Locks and Deadlocks (锁与死锁)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/07-Locks and Deadlocks (锁与死锁).md>) — 能答：行锁等待为何会受索引和查询条件影响？
- [02-Raft Consensus (Raft 共识)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/04-Distributed Fundamentals (分布式基础)/02-Raft Consensus (Raft 共识).md>) — 能答：Raft 领导者收到写请求后，什么时候可以认为日志已提交？
- [03-Paxos (Paxos)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/04-Distributed Fundamentals (分布式基础)/03-Paxos (Paxos).md>) — 能答：两个提议者竞争时，多数派交集为何有助于安全性，却不能自动保证活性？

## 11 项目实践

- [03-Flash Sale Project (秒杀项目)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/03-Flash Sale Project (秒杀项目).md>) — 能答：高并发扣库存时，如何避免超卖并防止重复下单？
- [02-Concurrency Models (并发模型)](<../../11-Projects (项目实践)/03-Engineering Decision Records (工程决策记录)/02-Concurrency Models (并发模型).md>) — 能答：把业务计算直接放事件循环，可能出现什么？何时需要工作队列？

## 12 求职与成长

- [03-Flash Sale System Design (秒杀系统设计)](<../../12-Career (求职与成长)/02-System Design (系统设计)/03-Flash Sale System Design (秒杀系统设计).md>) — 能答：秒杀系统为什么先做限流和库存不变量，再谈消息队列？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：concurrency -->
