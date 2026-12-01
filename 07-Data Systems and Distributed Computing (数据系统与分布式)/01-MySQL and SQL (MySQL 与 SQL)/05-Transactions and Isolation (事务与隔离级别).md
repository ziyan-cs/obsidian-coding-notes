---
study_stage: backlog
review_due:
tags: [topic/concurrency, topic/consistency, topic/databases]
---

> [!abstract] 本篇要点
> 事务用原子性、一致性、隔离性和持久性约束一组读写；隔离级别决定并发事务能观察到哪些中间状态。选择级别时要把脏读、不可重复读、幻读与业务不变量对应起来，而不是默认隔离越强越好。

# 隔离级别与并发现象

**本节要点：** 四种隔离级别（RU/RC/RR/Serializable）的并发问题防护能力、MySQL InnoDB 默认 RR 级别

## SQL 标准隔离级别

SQL 标准定义了四种隔离级别，从低到高依次递增防护能力：

```text
SQL isolation, from lower to higher isolation
  - READ UNCOMMITTED: dirty / non-repeatable / phantom reads possible
  - READ COMMITTED: non-repeatable and phantom reads possible
  - REPEATABLE READ: snapshot reads stay consistent in an InnoDB transaction
  - SERIALIZABLE: strongest isolation, generally least concurrent

InnoDB range protection for locking reads and writes involves Next-Key Lock.
Always distinguish snapshot reads from locking reads when discussing phantoms.
```

## RU（Read Uncommitted，读未提交）

```sql
SET SESSION TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
```

**行为：** 事务可以读到其他事务未提交的数据修改。

```
事务 A: BEGIN; UPDATE account SET balance=0 WHERE id=1;
事务 B: SELECT balance FROM account WHERE id=1;  -- 读到 0（未提交！）
事务 A: ROLLBACK;  -- 回滚
事务 B: 之前读到的 0 是脏数据
```

**问题：** 脏读。实际生产中几乎不用。

## RC（Read Committed，读已提交）

```sql
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

**行为：** 事务只能读到其他事务已提交的数据修改。

```
事务 A: BEGIN; UPDATE account SET balance=0 WHERE id=1;
事务 B: BEGIN; SELECT balance FROM account WHERE id=1;  -- RC 一致性读到 100（原始值）
事务 A: COMMIT;
事务 B: SELECT balance FROM account WHERE id=1;  -- 读到 0（两次结果不同）
```

**问题：** 不可重复读——同一事务内两次相同的 SELECT 返回不同结果。

**实现：** InnoDB 的 RC 普通一致性读每次建立新的 Read View；锁定读和写入不是此快照读规则。

## RR（Repeatable Read，可重复读）

```sql
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

**行为：** 同一事务的普通一致性读通常复用快照；自己的写入及当前读是重要例外。

```
事务 A: BEGIN;
事务 A: SELECT * FROM t WHERE id=1;  -- 读到 {id=1, val=10}
事务 B: UPDATE t SET val=20 WHERE id=1; COMMIT;
事务 A: SELECT * FROM t WHERE id=1;  -- 仍读到 {id=1, val=10}（快照读）
```

**InnoDB 默认隔离级别**。RR 下普通一致性读依靠事务级 Read View；`FOR UPDATE` 等锁定读的范围保护由 next-key/gap locking 等机制决定，需结合索引与语句分析。

## Serializable（可串行化）

```sql
SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

**行为：** InnoDB 会让普通读具有锁定读语义，从而显著减少可并发的读写组合；它不是简单地把所有事务排成一个全局队列。

```
事务 A: BEGIN; SELECT * FROM t WHERE id=1;  -- 显式事务、Serializable 下加共享锁
事务 B: UPDATE t SET val=20 WHERE id=1;  -- 等待事务 A 释放锁！
```

**代价：** 锁等待可能增加；是否适用须以冲突和实测为准。autocommit 开启时独立只读 SELECT 可以作为一致性读执行；显式事务中普通 SELECT 通常转换为共享锁读。

## InnoDB 隔离级别对照

| 隔离级别 | MVCC 快照 | 使用的锁 | 常见场景 |
|---------|----------|---------|---------|
| RU | 普通读不使用一致性快照 | 普通读不加行读锁；锁定读和写入仍加锁 | 极少使用 |
| RC | 一致性读通常为每语句 Read View | 锁范围依语句、索引、约束而定 | 需要较弱读隔离时的候选 |
| RR | 一致性读通常复用事务内 Read View | 锁定读可能使用 record/next-key/gap lock | InnoDB 默认，需理解范围锁 |
| Serializable | 读具锁定语义 | 并发能力显著下降 | 极少数需强隔离且可接受代价的操作 |

## 如何选择隔离级别

**RC vs RR 生产选择：**
```
RC（如 PostgreSQL 默认、Oracle、SQL Server）：
  - 普通搜索通常减少 Gap Lock，但外键和重复键检查仍可能使用；死锁概率需实测
  - 但不可重复读在业务层面可以接受（通常以最终结果为准）
  - 场景：高并发 OLTP 系统

RR（InnoDB 默认）：
  - 事务内读一致性好
  - Gap Lock 可能导致更多的锁等待和死锁
  - 场景：需要一致性读的报表生成、备份
```

```sql
-- 修改隔离级别
-- 全局
SET GLOBAL TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- 会话
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- 下一个事务
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

> [!tip]- **工程要点**：选择 RC 还是 RR 应从业务读语义、锁定读、死锁模式、复制配置和压测结果出发，不要把任一隔离级别当成通用最优解。RR 下的范围锁可能增加锁等待；RC 也不是“完全没有 gap lock”，外键/重复键检查等场景仍要以当前版本文档验证。

# Transaction Anomalies (事务并发异常)

**本节要点：** 脏读（未提交数据）、不可重复读（同一行前后不同）、幻读（行数变化）三种并发问题

## 脏读（Dirty Read）

事务读到另一个事务**未提交**的数据。

以下为 MySQL InnoDB 两会话示例：B 在事务开始前设为 `READ UNCOMMITTED`，执行普通非锁定 SELECT；A 的隔离级别不影响此处，假设初始余额已提交为 100。

```
时间线：
  事务 A                   事务 B
  ├── BEGIN                 │
  ├── UPDATE account        │
  │   SET balance=0         │
  │   WHERE id=1            │
  │                         │
  │── (Uncommitted) ───────→│── SELECT balance FROM account WHERE id=1
  │                         │    → Reads 0 (Dirty Read!)
  │                         │
  ├── ROLLBACK              │
  │   balance roll back 100 │
  │                         │
  │                         │── Business logic makes wrong decisions
  |                         |   based on balance=0
```

**发生条件：** 隔离级别为 RU（Read Uncommitted）。

**解决：** 升级到 RC 或更高——只读已提交的数据。

## 不可重复读（Non-repeatable Read）

同一事务内两次读取**同一行**数据，结果不同（因为被其他事务修改并提交了）。

以下为 MySQL InnoDB 两会话示例：A 在 BEGIN 前设为 `READ COMMITTED`，两次均为同一事务内的普通非锁定一致性读；B 在独立事务中更新并提交，初始余额已提交为 100。

```
时间线：
  事务 A                   事务 B
  ├── BEGIN                 │
  ├── SELECT balance        │
  │   WHERE id=1            │
  │   → 100                 │
  │                         │
  │                         ├── UPDATE account SET balance=0 WHERE id=1
  │                         ├── COMMIT
  │                         │
  ├── SELECT balance        │
  │   WHERE id=1            │
  │   → 0                   |  ← (Different from previous read!)
  |                         |
  ├── COMMIT                │
```

**影响：** 如果事务 A 第一次读 balance=100 时判断余额充足，第二次读变成 0，业务逻辑不一致。

**发生条件：** RC 或更低隔离级别。

**解决：** InnoDB RR 对同一事务的普通一致性读复用快照；自己的写入和锁定读是例外。Serializable 还涉及锁定读，不能一概归因于 MVCC。

## 幻读（Phantom Read）

同一事务内两次查询**同一条件**，返回的行数不同（其他事务插入了新行）。

以下为 MySQL InnoDB 两会话示例：A 在 BEGIN 前设为 `READ COMMITTED`，两次均为同一事务内的普通非锁定一致性读；B 在独立事务中插入并提交，初始已有 10 条符合条件的已提交记录。若 A 改用 `REPEATABLE READ`，且未自行写入、两次均为普通一致性读，则复用第一次读建立的快照，第二次仍为 10 条，而非 11 条。

```
时间线：
  事务 A                   事务 B
  ├── BEGIN                 │
  ├── SELECT * FROM user    │
  │   WHERE age > 20        │
  │   → 10 rows             │
  │                         │
  │                         ├── INSERT INTO user(name, age) VALUES('Bob', 25)
  │                         ├── COMMIT
  │                         │
  ├── SELECT * FROM user    │
  │   WHERE age > 20        │
  │   → 11 rows             |  ← One more new row (Phantom Read!)
  |                         |
  ├── COMMIT                │
```

**不可重复读 vs 幻读：**
```
不可重复读：同一行数据内容变化（UPDATE）
幻读：      行数变化（INSERT/DELETE）
```

**发生条件：** 上述 10→11 的普通一致性读时间线适用于 InnoDB RC（RU 也可能出现）；SQL 标准允许 RR 出现幻读，但不能据此断言 InnoDB RR 的重复普通一致性读会看到该新行。

**InnoDB 的边界：** RR 中重复的普通一致性读复用快照；范围锁定读可用 next-key/gap 锁阻止受保护范围内的新插入，但实际范围依索引、语句和执行计划。混用快照读与当前读或自己的写入时不能笼统保证看不到新行。

## 三类并发问题的对比

| 问题 | 本质 | 操作类型 | 避免级别 | InnoDB 解决方式 |
|------|------|---------|---------|----------------|
| 脏读 | 读到未提交数据 | UPDATE 后未 COMMIT | RC 及以上 | MVCC Read View 过滤未提交事务 |
| 不可重复读 | 同行的数据不一致 | UPDATE + COMMIT | RR 及以上 | MVCC 事务级快照 |
| 幻读 | 行数不一致 | INSERT/DELETE + COMMIT | Serializable | Gap Lock + MVCC |

# 实战排查

```sql
-- 检查当前会话的隔离级别
SELECT @@transaction_isolation;

-- 检查全局隔离级别
SELECT @@global.transaction_isolation;

-- 监控当前是否有长时间运行的事务
SELECT trx_id, trx_state, trx_started, trx_mysql_thread_id
FROM information_schema.innodb_trx
WHERE trx_started < NOW() - INTERVAL 5 SECOND;

-- 查看当前锁等待
SELECT * FROM performance_schema.data_lock_waits\G
-- MySQL 8.0；\G 是 mysql 客户端终止符而非标准 SQL。
```

> [!tip]- **工程要点**：脏读在实践中很少遇到（RU 极少使用）。不可重复读在高并发写入场景很常见，RC 级别下如需跨语句一致性，应按业务选择合适隔离级别或经验证的锁定方案。幻读常见于"检查且插入"：RR 的范围锁仅保护实际锁住的范围，不能代替约束；用户名唯一性应优先由数据库唯一约束保证，RC 也可使用经过验证的悲观锁方案。

# 推演：检查余额与原子扣款

两个事务都先读到余额 100，各自在应用层算出 100-80，再各自写 20；最终余额 20，虽不为负却错误接受了两笔。RR 快照并不能替业务维护这个不变量。应在同一条语句中判断并修改，检查受影响行数：

```sql
-- 在一次性测试库中，account(id PRIMARY KEY, balance INT NOT NULL)
UPDATE account SET balance = balance - 80 WHERE id = 1 AND balance >= 80;
-- affected_rows=1 才是扣款成功；0 为不存在或余额不足
```

并发写同一行时后来的更新等待后重新判断条件；若业务还涉及订单、消息和重试，需同事务维护订单和幂等键，外部消息使用可靠投递设计。以下是串行交错的**模型模拟**，不是 MySQL 测试：

```python
balance = 100
def debit(amount):
    global balance
    if balance >= amount:
        balance -= amount
        return True
    return False
assert [debit(80), debit(80)] == [True, False]
assert balance == 20
print("conditional debit: 1 accepted, balance=20")
```

# 考察题目

## 1. 动手题

用两个数据库会话复现不可重复读或丢失更新；加入条件更新或锁后再测。

> [!note]- 验收要点
> 写出事务时间线和最终不变量；明确当前隔离级别及修复所依赖的原子性。

## 2. 机制追问

两个事务都先读后写，结果违反业务约束，隔离级别能自动防止吗？

> [!note]- 参考答案
> 不一定。需明确读写现象与业务不变量，选择条件更新、锁或唯一约束等原子保护，并用两个会话复现。
