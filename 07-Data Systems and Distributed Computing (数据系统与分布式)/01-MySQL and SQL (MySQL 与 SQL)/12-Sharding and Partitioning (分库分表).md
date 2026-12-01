---
study_stage: backlog
review_due:
tags: [topic/databases, topic/distributed-systems]
---

> [!abstract] 本篇要点
> 分片用于跨节点扩展数据与负载，分区表仍属同一数据库管理边界；两者都要处理路由、迁移与跨分片查询。

# 何时需要分库分表

**本节要点：** 分库分表策略（水平/垂直拆分）、Sharding Key 选择、跨节点查询与分布式事务问题

当单库/单表达到性能瓶颈时考虑分片：

```
应根据查询延迟、写入放大、索引/数据大小、CPU/IO、容量增长和运维恢复目标综合判断；不存在统一的“行数 / QPS / 容量阈值”。
```

# 垂直拆分

**垂直分库：** 按业务模块拆分到不同数据库。

```
垂直分库前：
  所有表在同一个库：user, order, product, payment

垂直分库后：
  User 库：user, user_address
  Order 库：order, order_item
  Product 库：product, category
  Payment 库：payment, refund

优点：业务隔离，每个库独立扩展
缺点：跨库 JOIN 复杂，分布式事务
```

**垂直分表：** 将大表按列拆分为宽表和窄表。

```
垂直分表前：
  user(id, name, age, avatar_url, bio, last_login_ip, last_login_time, ...40 列)

垂直分表后：
  user_base(id, name, age)                    ← 频繁访问的列
  user_profile(id, avatar_url, bio)           ← 低频访问的列
  user_login(id, last_login_ip, last_login_time) ← 登录相关列

优点：减少单行宽度，一页存更多行，减少 IO
```

# 水平拆分

**水平分表：** 按某种规则将数据行分散到多个表/库中。

```
拆分前：order 表（1 亿行）

拆分后（按 user_id % 16）：

  order_0   ← user_id % 16 == 0
  order_1   ← user_id % 16 == 1
  ...
  order_15  ← user_id % 16 == 15

或者分到不同库：
  db_order_0.order_0 ~ order_7
  db_order_1.order_0 ~ order_7
```

# 分片策略

| 策略 | 方法 | 优点 | 缺点 | 适用场景 |
|------|------|------|------|---------|
| 哈希取模 | `key % N` | 数据分布均匀 | 扩缩容需要重新分布 | 用户 ID 分片 |
| 范围分片 | 按 ID 范围 | 扩缩容简单 | 数据可能倾斜 | 时间序列数据 |
| 一致性哈希 | Hash 环 | 扩缩容影响小 | 实现复杂 | 缓存分片 |
| 地理分片 | 按地域 | 数据本地化 | 分布不均 | 国际化业务 |

**Sharding Key 选择原则：**
```
好的 Sharding Key：
  - Most Queries 都带该字段 → 避免跨节点查询
  - 数据分布均匀 → 避免数据倾斜
  - 不可变 → Sharding Key 修改成本极高

常见选择：
  用户 ID（user_id） → 查询都带用户上下文
  商家 ID（shop_id）→ 电商场景
  时间（按月/日）   → 日志/流水数据
```

# 跨节点查询问题

**1. 跨节点 JOIN：**
```sql
-- 无法在数据库层面 JOIN
-- 方案：应用层做 multiple queries + merge
List<User> users = orderDb.query("SELECT user_id FROM order_0 WHERE ...");
List<Long> userIds = users.stream().map(u -> u.userId).toList();
Map<Long, User> userMap = userDb.query("SELECT * FROM user_0 WHERE id IN ?", userIds);
```

**2. 全局排序 + 分页：**
```sql
-- 跨 16 个分片取第 5 页
-- 每个分片最多查前 100 条 → 应用层合并排序 → 取第 5 页
-- 弊端：越往后需要取的条数越多（深分页问题放大）

-- 方案：使用"二次查询"或禁止深分页
```

**3. 分布式事务：**
```
跨分片事务的挑战：
  T1: 扣 order_0 的库存
  T2: 在 order_1 创建订单
  如果 T1 成功、T2 失败 → 数据不一致

方案：
  - 两阶段提交（XA）：在参与者及协调器正确实现并恢复的前提下提供原子提交；需处理阻塞和性能成本
  - TCC（Try-Confirm-Cancel）：业务侵入性强
  - 最终一致性 + 补偿机制（实际工程中最常用）
```

**4. 全局主键（ID）：**
```sql
-- 独立自增可能重复；可协调分配不重叠区间或使用全局 ID
-- 方案：
--   Snowflake（雪花算法）：64 位 = 1bit符号 + 41bit时间戳 + 10bit机器ID + 12bit序列号
--   Redis Incr：利用 Redis 自增生成 ID
--   Leaf（美团）：号段模式，预取 ID 段
```

# 分库分表 vs 分区表

```sql
-- MySQL 分区表（与分库分表不同）
CREATE TABLE `order` (
    id BIGINT,
    user_id INT,
    amount DECIMAL(10,2),
    create_time DATETIME NOT NULL
) PARTITION BY RANGE (YEAR(create_time)) (
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025)
);

-- 分区 VS 分片的区别：
--   分区：同一 MySQL 实例管理的逻辑分区；物理布局由引擎和配置决定
--   分片：可由应用或中间件路由，可跨实例，不必然跨机器
```

> [!tip]- **工程要点**：**不要以固定数据量阈值触发分库分表。** 先通过索引、查询模型、归档/分区、读写架构和容量规划解决已测到的瓶颈。真正分片前必须验证分片键覆盖主查询、倾斜处理、扩容迁移、全局 ID、跨分片事务与运维恢复；中间件只是实现选项，不替代这些设计。

> [!summary] 核心摘要
>
> **何时考虑分片？** 当单库在真实 SLO 下已出现可测瓶颈，且索引、查询改造、归档/分区、读写架构等手段不足时，再评估分片。核心不是“多少行”，而是分片键能否覆盖主路径、是否均匀、能否迁移与处理跨分片操作。
>
>

**参考资料：** 下一步：[13-MySQL and Redis Caching (MySQL 与 Redis 缓存)](<./13-MySQL and Redis Caching (MySQL 与 Redis 缓存).md>)

# 全局分页与迁移的具体边界

若每页 20 条，取第 5 页的精确 offset 分页，需要各分片按相同全序最多返回前 100 条，再全局归并取第 81–100 条；每片只取 20 条可能漏掉某片的第 21 至 100 条。使用 `(created_at, id)` 等全局唯一平局打破键的游标可避免深 offset，但跨分片并发变更仍需定义快照与重复/漏读语义。

扩容不能只把 `key % 16` 改成 `key % 32`：先建立版本化路由和迁移清单，快照复制并持续追增量，校验数据和位点，短暂切换路由，并规划失败回滚及旧副本保留期限；双写需要处理部分失败、顺序与幂等。哈希均匀也无法解决单个热租户。全局 ID 可用协调的号段、雪花或配置互不重叠的自增区间；每种都有可用性、时钟或运维条件。

下面是 **Python 模拟**：反例中一个分片包揽前 100 条，逐片只取 20 条得到错误的第五页：

```python
shards = [list(range(1, 101)), list(range(101, 201))]
wrong = sorted(x for shard in shards for x in shard[:20])[80:100]
correct = sorted(x for shard in shards for x in shard[:100])[80:100]
assert wrong == [] and correct == list(range(81, 101))
print('per-shard 20:', wrong, '; correct:', correct)
```

# 考察题目

## 1. 动手题

用订单数据选两个候选分片键，模拟热点、跨分片查询和扩容迁移。

> [!note]- 验收要点
> 比较数据倾斜、路由复杂度与事务代价；先证明单库瓶颈再决定拆分。

## 2. 机制追问

分片键选错后，哪些操作会变贵？

> [!note]- 参考答案
> 跨分片查询、聚合、事务和扩容迁移会变复杂；选键需结合访问模式、热点、数据倾斜与增长，先验证单库瓶颈再拆分。
