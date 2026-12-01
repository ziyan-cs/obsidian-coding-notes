---
study_stage: reference
review_due:
tags:
  - topic/consistency
  - topic/learning
---

> [!abstract] 主题入口：一致性
> 导航页，不解释机制。`consistency` 出现在 4 个模块、16 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 一致性在各模块的位置

## 05 Go 后端

- [03-Messaging and Idempotency (消息与幂等)](<../../05-Go Backend (Go 后端)/04-Data Integration (数据集成)/03-Messaging and Idempotency (消息与幂等).md>) — 能答：消息消费者处理成功后确认前崩溃，重投时怎样避免重复副作用？

## 07 数据系统与分布式

- [05-Transactions and Isolation (事务与隔离级别)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/05-Transactions and Isolation (事务与隔离级别).md>) — 能答：两个事务都先读后写，结果违反业务约束，隔离级别能自动防止吗？
- [06-MVCC and Read Views (MVCC 与 Read View)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/06-MVCC and Read Views (MVCC 与 Read View).md>) — 能答：同一 RR 事务先快照读到旧值，随后 SELECT FOR UPDATE 可能看到什么？为什么？
- [07-Locks and Deadlocks (锁与死锁)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/07-Locks and Deadlocks (锁与死锁).md>) — 能答：行锁等待为何会受索引和查询条件影响？
- [11-Replication (复制)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/11-Replication (复制).md>) — 能答：主库提交成功后从库仍读不到新值，为什么？
- [13-MySQL and Redis Caching (MySQL 与 Redis 缓存)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/13-MySQL and Redis Caching (MySQL 与 Redis 缓存).md>) — 能答：Cache-Aside 更新数据库后删除缓存，为什么仍可能读到旧值？
- [03-Cache Consistency Problems (缓存一致性问题)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/02-Cache and Proxy (缓存与代理)/03-Cache Consistency Problems (缓存一致性问题).md>) — 能答：缓存击穿、穿透和雪崩各是什么，为什么对策不同？
- [02-Kafka Delivery and Idempotency (Kafka 投递与幂等)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/03-Messaging and Streaming (消息与流)/02-Kafka Delivery and Idempotency (Kafka 投递与幂等).md>) — 能答：消费者处理完成后还没提交 offset 就崩溃，会怎样？
- [01-Consistency and CAP (一致性与 CAP)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/04-Distributed Fundamentals (分布式基础)/01-Consistency and CAP (一致性与 CAP).md>) — 能答：出现网络分区时，为什么不能同时承诺所有节点立即可写且读到同一最新值？
- [02-Raft Consensus (Raft 共识)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/04-Distributed Fundamentals (分布式基础)/02-Raft Consensus (Raft 共识).md>) — 能答：Raft 领导者收到写请求后，什么时候可以认为日志已提交？
- [03-Paxos (Paxos)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/04-Distributed Fundamentals (分布式基础)/03-Paxos (Paxos).md>) — 能答：两个提议者竞争时，多数派交集为何有助于安全性，却不能自动保证活性？
- [04-Distributed Transactions (分布式事务)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/04-Distributed Fundamentals (分布式基础)/04-Distributed Transactions (分布式事务).md>) — 能答：两阶段提交协调者在参与者 prepared 后故障，会发生什么？

## 11 项目实践

- [03-Flash Sale Project (秒杀项目)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/03-Flash Sale Project (秒杀项目).md>) — 能答：高并发扣库存时，如何避免超卖并防止重复下单？
- [04-Config Center Project (配置中心项目)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/04-Config Center Project (配置中心项目).md>) — 能答：配置发布后部分客户端更新失败，如何保证可追踪与回滚？

## 12 求职与成长

- [03-Flash Sale System Design (秒杀系统设计)](<../../12-Career (求职与成长)/02-System Design (系统设计)/03-Flash Sale System Design (秒杀系统设计).md>) — 能答：秒杀系统为什么先做限流和库存不变量，再谈消息队列？
- [04-Config Center System Design (配置中心系统设计)](<../../12-Career (求职与成长)/02-System Design (系统设计)/04-Config Center System Design (配置中心系统设计).md>) — 能答：配置中心如何在灰度发布时避免客户端读到不可追踪的混合版本？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：consistency -->
