---
study_stage: backlog
review_due:
tags: [topic/concurrency, topic/consistency, topic/databases]
---

> [!abstract] 本篇要点
> InnoDB MVCC 通过隐藏事务字段、undo log 版本链和 Read View 判断可见性，使普通快照读通常不必加读锁。RC 通常每次快照读创建新视图，RR 通常在事务首次快照读时复用视图；当前读仍要通过锁读取最新版本。

# 版本链与可见性

**本节要点：** MVCC 通过 undo log 实现一致性读、Read View 可见性判断、快照读与当前读

## MVCC 核心思想

MVCC（Multi-Version Concurrency Control，多版本并发控制）让普通一致性读通常不与行写锁互相阻塞；元数据锁、锁定读及资源竞争仍可能等待。

```
传统锁机制：
  事务 A 写行 1 → 行 1 被锁 → 事务 B 读行 1 → 等待

MVCC 机制：
  事务 A 写行 1 → 创建新版本（undo log 保留旧版本）
  事务 B 读行 1 → 读取快照版本（旧版本）→ 无需等待
```

## 三列隐藏字段

聚簇记录有事务 ID 和回滚指针；没有合适的显式主键或非空唯一键时，InnoDB 还会生成隐藏行 ID：

```
行记录结构（隐藏列）：
  ┌─────────────┬─────────────┬──────────────────┐
  │ DB_TRX_ID   │ DB_ROLL_PTR │ DB_ROW_ID        │
  ├─────────────┼─────────────┼──────────────────┤
  │ Last Modify │ Pointer to  │ Auto-inc Row ID  │
  │ Transaction │ Undo Log    │ (No Primary Key) │
  └─────────────┴─────────────┴──────────────────┘

  ┌──────────────────────────────────────┐
  │  Business Columns (col1, col2, ...)  |
  └──────────────────────────────────────┘

DB_TRX_ID：最近修改此行的事务 ID（递增）
DB_ROLL_PTR：指向回滚段中的 undo log 记录（可找到历史版本）
```

## undo log 版本链

每次 UPDATE 产生一条 undo log，通过 DB_ROLL_PTR 串联成版本链：

```text
┌───────────────────────┐   DB_ROLL_PTR    ┌───────────────────────┐
│  Latest Version       │─────────────────►│  Undo Log             │
│  (current row data)   │                  │  TRX_ID = 80          │
│  DB_TRX_ID = 100      │                  │  balance = 100        |
│  balance = 0          │                  │  (previous version)   │
└───────────────────────┘                  └───────────┬───────────┘
                                                       │ DB_ROLL_PTR
                                                       ▼
                                           ┌───────────────────────────┐
                                           │  Undo Log                 │
                                           │  TRX_ID = 50              │
                                           │  balance = 200            │
                                           │  (older version)          │
                                           └───────────────────────────┘
```

## Read View 可见性判断

Read View 是 MVCC 实现的核心——它定义了"哪些事务的修改对当前事务可见"。

```text
┌─────────────────────────────────────────────────────────────────┐
│  Read View Structure                                            │
├─────────────────────────────────────────────────────────────────┤
│  creator_trx_id: Transaction ID that created this Read View     │
│  m_ids: List of active (uncommitted) transaction IDs            │
│  min_trx_id: Minimum active ID; if none, equals upper boundary  │
│  max_trx_id: Next transaction ID to be assigned                 │
│              (greater than all active transactions)             │
└─────────────────────────────────────────────────────────────────┘
```

**可见性判断规则（判断 DB_TRX_ID）：**

```text
┌─────────────────────────────────────────────────────────────────┐
│  Visibility Rules (evaluated against DB_TRX_ID)                 │
├─────────────────────────────────────────────────────────────────┤
│  Rule 1: DB_TRX_ID == creator_trx_id                            │
│    → Modification by current transaction → VISIBLE              │
│                                                                 │
│  Rule 2: DB_TRX_ID < min_trx_id                                 │
│    → Committed before Read View creation → VISIBLE              │
│                                                                 │
│  Rule 3: DB_TRX_ID IN m_ids                                     │
│    → Modified by another active transaction → INVISIBLE         │
│                                                                 │
│  Rule 4: DB_TRX_ID >= max_trx_id                                │
│    → ID allocated at/after view boundary → INVISIBLE            │
│                                                                 │
│  Rule 5: Otherwise (not in m_ids, < max_trx_id)                 │
│    → Committed before Read View creation → VISIBLE              │
└─────────────────────────────────────────────────────────────────┘
```

**图示（事务时间线与可见性）：**

```text
Transaction Timeline (ordered by DB_TRX_ID)

  Txn 1: committed, < min_trx_id → VISIBLE
    │
    │ min_trx_id boundary
    ▼
  Txn 2: active (IN m_ids) → INVISIBLE
    │
    ▼
  Txn 3: not in m_ids, < max_trx_id → VISIBLE
    │
    ▼
  Txn 4: active (IN m_ids) → INVISIBLE
    │
    │ max_trx_id boundary
    ▼
  Txn 5: current transaction
    │
    ▼
  Txn 6: >= max_trx_id → INVISIBLE
```

# 快照读 vs 当前读

```sql
-- 普通快照读：可能读当前或历史版本，通常不加 InnoDB 行读锁
SELECT * FROM t WHERE id = 1;

-- 当前读（Current Read）：读最新版本，加锁
SELECT * FROM t WHERE id = 1 FOR UPDATE;           -- 排他锁
SELECT * FROM t WHERE id = 1 LOCK IN SHARE MODE;   -- 共享锁
UPDATE t SET val=10 WHERE id=1;                    -- 先当前读，再写
DELETE FROM t WHERE id=1;                          -- 先当前读，再删
INSERT INTO t VALUES(1, 10);                       -- 直接写
```

**Read View 的创建时机：**
```
RC（Read Committed）：
  每次一致性读通常创建新的 Read View
  → 同一事务内两次 SELECT 可能结果不同（不可重复读）

RR（Repeatable Read）：
  事务中首次一致性读通常创建 Read View，复用至事务结束；WITH CONSISTENT SNAPSHOT 可提前建立（适用 RR）
  → 无自身相关写入时，同一事务相同普通一致性读复用快照；自身写入和锁定读是例外
```

# MVCC 实战场景

```
RR 级别下：
  事务 A: BEGIN;                      -- 尚未创建 Read View（RR 在首次快照读时创建）
  事务 A: SELECT balance FROM account WHERE id=1; -- 建立 Read View，读取当时可见的已提交版本
  事务 B: UPDATE account SET balance=20 WHERE id=1; COMMIT; -- 提交新版本，A 的 Read View 不可见
  事务 A: SELECT balance FROM account WHERE id=1; -- 无自身相关写入，仍读到旧版本
  事务 A: COMMIT;                      -- Read View 释放
```

> [!tip]- **工程要点**
> MVCC 的核心优势是"读不阻塞写"——这在 OLTP 系统中极其重要。快照读通常不加 InnoDB 行读锁，但仍有元数据锁等。而当前读（SELECT ... FOR UPDATE）等待冲突事务后读取当前已提交版本及自己的修改，并加锁——这在高并发下容易成为瓶颈。在线业务中，尽量用快照读，需要保护业务不变量时选择合适的条件更新或锁定读，避免不必要的锁。

> [!question]- 可见性检查
>
> - **常见误区**：以为 RR 下 `BEGIN` 时就建 Read View（通常首次一致性读才建；WITH CONSISTENT SNAPSHOT 可提前建立）；把 `LOCK IN SHARE MODE` 当成快照读（它是当前读）。
> - **自测**：1) Read View 里 min_trx_id / max_trx_id / m_ids 分别怎么判断可见性？ 2) 为什么 RR 靠 MVCC 只能防"快照读"的不可重复读，仍需 Next-Key Lock 防当前读的幻读？
>
>
> 关联：[Transactions and Isolation (事务与隔离级别)](<./05-Transactions and Isolation (事务与隔离级别).md>) · [Locks and Deadlocks (锁与死锁)](<./07-Locks and Deadlocks (锁与死锁).md>)

# 可见性手算与生命周期

假设创建视图时活跃写事务 ID 为 20、30，下一个待分配 ID 为 40，创建者 ID 为 30。其他事务 20 的版本不可见；25 不在活跃集合且小于 40，视为已提交可见；40 及以后不可见；自己的 30 可见。不可见时沿 undo 链找更旧版本，找不到则该行对快照不存在。只读事务不一定分配普通写事务 ID，因此 ID 时间线是简化模型。

```python
active, upper, creator = {20, 30}, 40, 30
def visible(trx):
    return trx == creator or (trx < upper and trx not in active)
assert [visible(x) for x in (20, 25, 30, 40)] == [False, True, True, False]
print("visibility: False True True False")
```

这是规则模拟，不是 InnoDB 内部实现测试。长期事务可能保留旧 Read View，延迟 purge 回收历史版本、增大 undo 和历史链；排查长事务而不是仅靠加大 undo 空间。RR 不保证跨行不变量：两个值班医生各从同一快照看到两人在线，分别更新自己的行下线，可造成无人值班；应把不变量落实为共同锁定的资源或其他可验证的串行化方案。

# 考察题目

## 1. 动手题

在 RR 会话先做快照读，再让另一个会话更新并提交；同一事务分别做普通 SELECT 与 FOR UPDATE。

> [!note]- 验收要点
> 记录两种读可能看到的不同版本，说明 Read View 创建时机和当前读加锁。

## 2. 机制追问

同一 RR 事务先快照读到旧值，随后 SELECT FOR UPDATE 可能看到什么？为什么？

> [!note]- 参考答案
> 快照读沿用首次一致性读的 Read View；SELECT FOR UPDATE 是当前读，会读取并锁定最新可见记录，因此两次查询可能得到不同版本。
