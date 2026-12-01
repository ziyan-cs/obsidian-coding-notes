---
study_stage: reference
review_due:
tags:
  - topic/databases
  - topic/learning
---

> [!abstract] 主题入口：数据库
> 导航页，不解释机制。`databases` 出现在 4 个模块、21 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 数据库在各模块的位置

## 05 Go 后端

- [01-SQL Access and Transactions (SQL 访问与事务)](<../../05-Go Backend (Go 后端)/04-Data Integration (数据集成)/01-SQL Access and Transactions (SQL 访问与事务).md>) — 能答：事务函数中途返回错误时，连接与事务如何处理？
- [02-Redis Cache Patterns (Redis 缓存模式)](<../../05-Go Backend (Go 后端)/04-Data Integration (数据集成)/02-Redis Cache Patterns (Redis 缓存模式).md>) — 能答：数据库写入成功但删除缓存失败，会出现什么？

## 07 数据系统与分布式

- [00-Data Systems and Distributed Computing Standard (数据系统与分布式标准与自测)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/00-Data Systems and Distributed Computing Standard (数据系统与分布式标准与自测).md>) — 能答：RR 隔离级别下 Read View 何时创建，当前读与快照读有何不同？
- [01-SQL Definition and Manipulation (SQL 定义与数据操作)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/01-SQL Definition and Manipulation (SQL 定义与数据操作).md>) — 能答：删除表列或更新多行前，怎样避免一次误操作破坏数据？
- [02-SQL Queries Joins and Aggregation (SQL 查询连接与聚合)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/02-SQL Queries Joins and Aggregation (SQL 查询连接与聚合).md>) — 能答：JOIN 后结果行数意外翻倍，最先检查什么？
- [03-MySQL Environment and Metadata (MySQL 环境与元数据)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/03-MySQL Environment and Metadata (MySQL 环境与元数据).md>) — 能答：同一条 SQL 在两个环境表现不同，如何排除“连错实例”？
- [04-InnoDB Storage and Indexes (InnoDB 存储与索引)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/04-InnoDB Storage and Indexes (InnoDB 存储与索引).md>) — 能答：二级索引命中后为何仍可能需要回表？
- [05-Transactions and Isolation (事务与隔离级别)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/05-Transactions and Isolation (事务与隔离级别).md>) — 能答：两个事务都先读后写，结果违反业务约束，隔离级别能自动防止吗？
- [06-MVCC and Read Views (MVCC 与 Read View)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/06-MVCC and Read Views (MVCC 与 Read View).md>) — 能答：同一 RR 事务先快照读到旧值，随后 SELECT FOR UPDATE 可能看到什么？为什么？
- [07-Locks and Deadlocks (锁与死锁)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/07-Locks and Deadlocks (锁与死锁).md>) — 能答：行锁等待为何会受索引和查询条件影响？
- [08-Logging and Recovery (日志与恢复)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/08-Logging and Recovery (日志与恢复).md>) — 能答：redo、undo、binlog 分别支撑什么？只写其中一个能否满足全部需求？
- [09-Query Analysis and Optimization (查询分析与优化)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/09-Query Analysis and Optimization (查询分析与优化).md>) — 能答：EXPLAIN 显示用了索引，查询仍慢，下一步看什么？
- [10-Connection Pool (连接池)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/10-Connection Pool (连接池).md>) — 能答：连接池开得越大，吞吐就越高吗？
- [11-Replication (复制)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/11-Replication (复制).md>) — 能答：主库提交成功后从库仍读不到新值，为什么？
- [12-Sharding and Partitioning (分库分表)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/12-Sharding and Partitioning (分库分表).md>) — 能答：分片键选错后，哪些操作会变贵？
- [13-MySQL and Redis Caching (MySQL 与 Redis 缓存)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/13-MySQL and Redis Caching (MySQL 与 Redis 缓存).md>) — 能答：Cache-Aside 更新数据库后删除缓存，为什么仍可能读到旧值？
- [04-Distributed Transactions (分布式事务)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/04-Distributed Fundamentals (分布式基础)/04-Distributed Transactions (分布式事务).md>) — 能答：两阶段提交协调者在参与者 prepared 后故障，会发生什么？

## 11 项目实践

- [01-URL Shortener (短链接服务)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/01-URL Shortener (短链接服务).md>) — 能答：短码碰撞时，怎样保证不会把两个长 URL 映射到同一个短码？
- [03-Flash Sale Project (秒杀项目)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/03-Flash Sale Project (秒杀项目).md>) — 能答：高并发扣库存时，如何避免超卖并防止重复下单？

## 12 求职与成长

- [01-URL Shortener (短链接系统)](<../../12-Career (求职与成长)/02-System Design (系统设计)/01-URL Shortener (短链接系统).md>) — 能答：短链接系统容量估算应从哪些量开始，而不是直接选数据库？
- [03-Flash Sale System Design (秒杀系统设计)](<../../12-Career (求职与成长)/02-System Design (系统设计)/03-Flash Sale System Design (秒杀系统设计).md>) — 能答：秒杀系统为什么先做限流和库存不变量，再谈消息队列？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：databases -->
