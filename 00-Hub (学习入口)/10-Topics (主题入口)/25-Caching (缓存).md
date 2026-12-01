---
study_stage: reference
review_due:
tags:
  - topic/caching
  - topic/learning
---

> [!abstract] 主题入口：缓存
> 导航页，不解释机制。`caching` 出现在 3 个模块、7 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 缓存在各模块的位置

## 05 Go 后端

- [02-Redis Cache Patterns (Redis 缓存模式)](<../../05-Go Backend (Go 后端)/04-Data Integration (数据集成)/02-Redis Cache Patterns (Redis 缓存模式).md>) — 能答：数据库写入成功但删除缓存失败，会出现什么？

## 07 数据系统与分布式

- [13-MySQL and Redis Caching (MySQL 与 Redis 缓存)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/13-MySQL and Redis Caching (MySQL 与 Redis 缓存).md>) — 能答：Cache-Aside 更新数据库后删除缓存，为什么仍可能读到旧值？
- [01-Redis Data Structures (Redis 数据结构)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/02-Cache and Proxy (缓存与代理)/01-Redis Data Structures (Redis 数据结构).md>) — 能答：Redis 结构选型为什么不能只看命令时间复杂度？
- [02-Redis Persistence and Eviction (Redis 持久化与淘汰)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/02-Cache and Proxy (缓存与代理)/02-Redis Persistence and Eviction (Redis 持久化与淘汰).md>) — 能答：Redis 返回写入成功，断电后数据一定存在吗？
- [03-Cache Consistency Problems (缓存一致性问题)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/02-Cache and Proxy (缓存与代理)/03-Cache Consistency Problems (缓存一致性问题).md>) — 能答：缓存击穿、穿透和雪崩各是什么，为什么对策不同？
- [04-Redis Runtime and Client (Redis 运行时与客户端)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/02-Cache and Proxy (缓存与代理)/04-Redis Runtime and Client (Redis 运行时与客户端).md>) — 能答：客户端请求 Redis 偶发超时，为什么不能只调大超时？

## 12 求职与成长

- [01-URL Shortener (短链接系统)](<../../12-Career (求职与成长)/02-System Design (系统设计)/01-URL Shortener (短链接系统).md>) — 能答：短链接系统容量估算应从哪些量开始，而不是直接选数据库？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：caching -->
