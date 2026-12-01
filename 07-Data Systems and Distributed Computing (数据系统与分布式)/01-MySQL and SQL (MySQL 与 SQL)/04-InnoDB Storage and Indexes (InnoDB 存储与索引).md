---
study_stage: backlog
review_due:
tags: [topic/data-structures, topic/databases]
---

> [!abstract] 本篇要点
> InnoDB 以页为存储与缓存单位，Buffer Pool 缓存数据页和索引页；聚簇索引决定行记录的组织方式，二级索引通常通过主键回表。B+ 树的扇出、树高与维护成本由页大小、键宽、填充程度和访问模式共同决定。

# InnoDB Pages and Buffer Pool (页结构与缓冲池)

**本节要点：** InnoDB 页结构（数据页/索引页/undo 页）、Buffer Pool 缓存机制与 LRU 管理

## InnoDB 页结构

InnoDB 以**页（Page）** 为数据和索引管理的基本单位；常见页大小为 16KB，但可在创建实例时配置，不能把它当作所有部署的固定值。

```text
InnoDB Data Page (16KB)
├── File Header (38B, page number, prev/next page pointers, LSN)
├── Page Header (56B, record count, offset array)
├── Infimum (boundary min)
├── User Records (row data)
├── Supremum (boundary max)
├── Page Directory (slot array, binary search)
└── File Trailer (8B, checksum)

Leaf Node Doubly Linked List (via File Header pointers):
  Prev Page ◄──────────────────────► Next Page
```

**页类型：**

| 页类型 | 作用 |
|--------|------|
| 数据页（INDEX） | 存储表数据和索引 |
| Undo 页（UNDO_LOG） | 存储 undo log |
| 系统页（SYSTEM） | 系统表空间元数据 |
| 事务系统页（TRX_SYS） | 事务系统信息 |
| 插入缓冲位图页（IBUF_BITMAP） | 插入缓冲管理 |
| 插入缓冲空闲列表页（IBUF_FREE_LIST） | |
| 压缩页（COMPRESSED） | 压缩后的数据页 |

## Buffer Pool 缓存池

Buffer Pool 是 InnoDB 在内存中的页缓存，数据页和索引页通常通过 Buffer Pool 访问，redo 等文件 I/O 另有路径。

```
磁盘 ←→ Buffer Pool ←→ CPU/查询引擎
         (内存缓存)

读：先从 BP 找 → 找不到则从磁盘加载到 BP
写：先写 BP（脏页）→ 后台线程刷到磁盘
```

**核心参数：**
```ini
innodb_buffer_pool_size = 8G

innodb_buffer_pool_instances = 8

```

## LRU 管理

InnoDB 使用改进的 LRU 算法管理 Buffer Pool，将链表分为**年轻代（new）** 和**老年代（old）**：

```
改进的 LRU 链表：

  [Most Recently Used] ←-→ -→ -→ -→ -→ [Least Recently Used]]
   ┌───────────────┬──────────────┐
   │ Young Gen 5/8 │ Old Gen 3/8  │
   └───────────────┴──────────────┘
                   ↑
               midpoint（分界点）

读入新页时：
  1. 先插入到老年代头部（midpoint 位置）
  2. 如果页被再次访问且停留在老年代时间 > innodb_old_blocks_time
      → 晋升到年轻代头部
  3. 否则仍留在老年代，之后可能被淘汰（降低扫描污染）
```

**`innodb_old_blocks_time` 的作用：**
防止全表扫描或大量数据导入时把热点数据挤出 Buffer Pool。

## 脏页刷盘

```sql
-- 查看 Buffer Pool 状态
SHOW ENGINE INNODB STATUS\G

-- 关键指标：
-- Buffer pool hit rate: 998 / 1000    ← 示例，不能据此单独判断正常
-- Young making rate: 5%
-- Modified db pages: 0                ← 脏页数
```

**刷盘策略参数：**
```ini
innodb_max_dirty_pages_pct = 75

innodb_page_cleaners = 8

```

> [!tip]- **工程要点**：命中率必须结合工作负载、磁盘延迟、脏页压力和可用内存看；高命中率不自动代表没有瓶颈，低命中率也不必然只靠扩容解决。调 `innodb_buffer_pool_size`、实例数或 old-block 策略前，先记录基线并在目标版本上验证。

> [!note] Buffer Pool 小结
>
> **Buffer Pool 做什么？** InnoDB 把数据页和索引页缓存到 Buffer Pool；读未命中才加载页，写先修改内存页，再由后台刷脏页。它用中点插入 LRU 减少大扫描污染热点，但具体参数是负载相关调优项。
>
>

# B Plus Tree Index (B Plus 树索引)

**本节要点：** B+ 树索引结构（非叶节点存储键+指针、叶节点存储记录+双向链表）、高度与 IO 次数

> [!warning] 页容量与树高只能按真实表结构估算
> 记录头、页目录、变长列、二级索引主键、填充率与缓存命中都会改变扇出和 I/O。下面的数值只用于理解数量级，不能当作任意表的性能结论；实际用 `EXPLAIN`、表结构和压测验证。

## B+ 树 vs B 树

| 特性 | B 树 | B+ 树 |
|------|------|-------|
| 非叶节点 | 存储键 + 值（数据） | **仅存储键 + 指针** |
| 叶节点 | 存储键 + 值 | 存储键 + 数据（或指向数据的指针） |
| 叶节点连接 | 无 | **双向链表**（范围查询优势） |
| 数据查找 | 可能在非叶节点找到 | 必须走到叶节点 |
| 范围查询 | 中序遍历 | 链表遍历 O(k) |

**B+ 树的核心优势：** 非叶节点不存储数据 → 通常每页能存更多键，有助于降低树高；实际 IO 取决于缓存。

## B+ 树结构详解

```text
   ┌─────────────────────────────────────────┐
   │  Root Node (non-leaf, Buffer Pool)      │
   │  Keys: 50, 120, 200                     │
   └───┬───────────────┬────────────────┬────┘
       │               │                |
       ▼               ▼                ▼
┌────────────┐   ┌────────────┐   ┌────────────┐
│ Internal   │   │ Internal   │   │ Internal   │
│ Node (L2)  │   │ Node (L2)  │   │ Node (L2)  │
│ Keys:      │   │ Keys:      │   │ Keys:      │
│ 1, 20, 40  │   │ 51, 80, 100│   │ 201, 300   │
└──────┬─────┘   └──────┬─────┘   └──────┬─────┘
       │                │                │
       ▼                ▼                ▼
┌────────────┐   ┌────────────┐   ┌────────────┐
│ Leaf Node  │   │ Leaf Node  │   │ Leaf Node  │
│ (data/ptr) │◄─►│ (data/ptr) │◄─►│ (data/ptr) │
│ Keys:      │   │ Keys:      │   │ Keys:      │
│ 1,5,10,    │   │ 51,55,60,  │   │ 201,250,   │
│ 20,40      │   │ 80,100     │   │ 300        │
└────────────┘   └────────────┘   └────────────┘

Range Scan Core: Leaf Node Doubly Linked List (O(k) traversal)
```

## 树的高度与 IO 次数

InnoDB 每页 16KB，假设：
- 主键 BIGINT（8 字节） + 指针（6 字节） = 14 字节/键值
- 每页可存储: 16384 / 14 ≈ 1170 个键值

```
行数估算：
  内部页扇出以 1170 为理想示意；叶页存放完整记录，容量不等于扇出。
  高度 3 的容量约为 内部扇出² × 每叶页行数，不可直接用 1170³。

查找任意记录：
  高度 3 或 4 表示逻辑上访问相应层数的页；磁盘 IO 取决于缓存
```

**仅作数量级示意（MEASURE_LOCALLY）：**
```
仅凭行数不能确定树高；须测量实际索引页与行宽。
```

**B+ 树扇出（fan-out）对性能的影响：**
```
每页键值数（扇出）越大 → 树越矮 → IO 越少

优化列：选择小数据类型做主键（INT 4 字节 < BIGINT 8 字节 < VARCHAR）
  键越短 → 每页存更多键值 → 树更矮
```

## 页分裂与合并

当插入导致页满时发生页分裂：

```
原页 [10, 20, 30, 40, 50] 满
插入 25

分裂后：
  左页 [10, 20]  右页 [25, 30, 40, 50]
  父节点增加键 25 指向右页
```

**页分裂成本高：** 涉及数据移动 + 父节点更新。顺序插入（自增主键）通常集中于最右叶节点，减少重平衡开销。

> [!tip]- **工程要点**
> B+ 树把索引页组织得扁平，并让叶节点支持有序遍历；缓存命中时实际磁盘 I/O 可能更少。主键长度、插入模式和二级索引代价都应结合业务建模，不要仅为树高而机械选择类型或主键方案。

> [!question]- 索引检查
>
> - **常见误区**：以为索引越多越好；忽略主键类型长度对扇出（树高）的影响；用 UUID/随机值做主键导致页分裂频繁。
> - **自测**：1) 为什么 B+ 树的叶节点连接有利于范围查询？ 2) 估算一张表树高时，除了行数还必须看哪些因素？
>
>

# Clustered and Secondary Indexes (聚簇与二级索引)

**本节要点：** 聚簇索引（主键索引即数据）与二级索引的结构差异、回表查询与覆盖索引

## 聚簇索引（Clustered Index）

InnoDB 的聚簇索引将索引与数据存储在一起——叶节点直接包含整行数据。

```text
Clustered Index (Primary Key)        Secondary Index (Non-Primary Key)
┌────────────────────────────┐      ┌─────────────────────────────────┐
│ Root Node (Buffer Pool)    │      │ Root Node                       │
└──────────┬─────────────────┘      └──────────┬──────────────────────┘
           │                                   │
           ▼                                   ▼
┌────────────────────────────┐      ┌─────────────────────────────────┐
│ Leaf Node                  │      │ Leaf Node                       │
│ (full row data)            │      │ (key + primary key value)       │
└──────┬─────────────────────┘      └──────────┬──────────────────────┘
       │                                       │
       │◄───── Table Lookup  ──────────────────┘
       │          (回表)
       ▼
┌────────────────────────────┐
│ Query Result               │
│ (Covering Index:           │
│  skips table lookup)       │
└────────────────────────────┘

Note: Secondary index leaf nodes store index columns + primary key value,
      NOT the full row data!
```

## 二级索引（Secondary Index）

二级索引的叶节点存储**主键值**而非整行数据。

## 回表查询

需要未覆盖列且选用二级索引时，逻辑上还需访问聚簇索引：

```
SELECT * FROM t WHERE name = 'Bob';

Step 1: name 二级索引
  查找 name = 'Bob' → 得到 PK = 32

Step 2: 聚簇索引回表
  查找 PK = 32 → 得到完整行数据

代价：逻辑上需要二级索引与聚簇索引访问；实际磁盘 IO 取决于缓存及访问模式
```

**回表 vs 不回表：**
```sql
-- 需要回表（二级索引不包含所需列）
SELECT * FROM t WHERE name = 'Bob';

-- 不需要回表（索引覆盖）
SELECT name, age FROM t WHERE name = 'Bob' AND age = 25;
-- 如果联合索引 (name, age) 已包含查询所需列，通常无需为取列回表
```

## 覆盖索引

如果二级索引的叶节点包含查询所需的所有列，通常无需为取列回表；MVCC 可见性检查等情况仍可能访问聚簇记录：

```sql
CREATE INDEX idx_name_age ON t(name, age);

-- 查询 name 和 age，idx_name_age 已包含 → 覆盖索引
SELECT name, age FROM t WHERE name = 'Bob';

-- 查询 *，idx_name_age 不包含 address → 需要回表
SELECT * FROM t WHERE name = 'Bob';
```

**覆盖索引的工程意义：**
- 减少 IO（少一次 B+ 树遍历）
- 某些查询可以完全由索引满足（Index-Only Scan）
- EXPLAIN 中 Extra 字段显示 `Using index` 表示使用覆盖索引

## 主键选择对聚簇索引的影响

```
自增 INT 主键：
  插入总是在 B+ 树最右叶节点 → 页分裂少，顺序 IO

随机 UUID 主键：
  插入位置分散，可能增加页分裂和碎片；VARCHAR 与 UUID 不必然随机

写入差异取决于主键分布、二级索引数量、页填充率、并发与存储设备；应通过目标负载基准测试比较，而不是预设固定倍数。
```

> [!tip]- **工程要点**：回表是二级索引查询的主要成本。优化思路：1) 利用覆盖索引避免回表；2) 尽量用自增主键保证聚簇索引紧凑（非随机写入）。EXPLAIN 看到 `Using index` 是好事，看到 `Using index condition` 表示使用索引条件下推；通过筛选的候选行通常仍需回表。

# Index Pushdown and Covering Indexes (索引下推与覆盖索引)

**本节要点：** 索引条件下推 ICP 减少回表、覆盖索引通常避免为取列回表、索引合并优化

## 索引条件下推（ICP）

在需要完整行且选择二级索引的场景中，没有 ICP 时引擎先取完整行，服务层再检查条件；ICP 可先用索引条目检查仅依赖索引列且可下推的条件，只有通过后才取完整行。非索引列不能由 ICP 检查。

例如索引 `(name, age)` 与条件 `name='Zhang' AND age>30`：`age` 也可能参与联合索引的范围定位，不能假定先扫描所有同名记录再用 ICP 检查年龄。ICP 针对的是定位范围之外、仍可由索引列检查的剩余条件；是否采用取决于执行计划。

```text
无 ICP：按选定索引范围扫描候选条目 → 需要完整行时回表 → 检查剩余条件
有 ICP：按选定索引范围扫描候选条目 → 先检查可下推的索引条件 → 通过后才回表 → 检查其余条件
```

**ICP 的条件：**

```sql
-- 可能使用 ICP 的场景（假设 address 等查询列不在索引中）
CREATE INDEX idx_name_age ON user(name, age);

SELECT * FROM user WHERE name LIKE 'Z%' AND age > 30;
-- 若选择该索引，name 前缀可用于范围定位；age 可作为索引条件过滤
-- 若优化器采用 ICP，可在回表前检查 age > 30；以 EXPLAIN 为准

-- address 不能下推到该索引的场景
SELECT * FROM user WHERE name LIKE 'Z%' AND address = 'CN';
-- address 不在索引中，ICP 无法过滤
```

**EXPLAIN 中的表现：**
```
Extra: Using index condition    ← 表示 ICP 生效
```

## 覆盖索引的查询收益与维护成本
当二级索引包含查询所需的所有列时，MySQL 可以直接从索引获取数据，通常避免为获取查询列而回表：

```sql
-- 覆盖索引生效：idx_name_age 包含 name 和 age
SELECT name, age FROM user WHERE name = 'Bob';
-- EXPLAIN Extra: Using index

-- 需要回表：idx_name_age 不包含 address
SELECT name, age, address FROM user WHERE name = 'Bob';
-- EXPLAIN Extra: (无 Using index)
```

**设计覆盖索引的原则：**
- 针对高频查询，将查询涉及的列都包含在索引中
- 不要过度覆盖（索引维护有成本），只覆盖关键查询
- 先考虑查询条件列（WHERE），再考虑 SELECT 列

## 索引合并（Index Merge）

MySQL 可以在一个查询中使用多个索引，将结果合并。

```sql
CREATE INDEX idx_age ON user(age);
CREATE INDEX idx_name ON user(name);

-- 使用两个索引，取交集
SELECT * FROM user WHERE name = 'Bob' AND age = 25;
-- 可能使用 index_merge: idx_name∩idx_age

-- 使用两个索引，取并集
SELECT * FROM user WHERE name = 'Bob' OR name = 'Alice';
```

**索引合并的三种方式：**

| 方式 | EXPLAIN Extra 信息 | 适用条件 |
|------|-------------------|---------|
| 交集（Intersection） | Using intersect(idx1,idx2) | AND 条件，主键交集 |
| 并集（Union） | Using union(idx1,idx2) | OR 条件，主键并集 |
| 排序并集（Sort-Union） | Using sort_union(idx1,idx2) | OR 条件+范围查询 |

**索引合并 vs 联合索引：**
```
索引合并：
  idx_age + idx_name 独立 → 分别查找 → 合并结果
  需要 2 次 B+ 树遍历 + 内存合并

联合索引：
  idx_name_age 一次性查找
  1 次 B+ 树遍历

结论：具体选择依赖选择性、数据分布及写入代价，需比较真实计划
```

## 索引失效场景

```sql
-- 1. 索引列使用函数
WHERE YEAR(create_time) = 2024     → 普通索引通常不能直接用于该表达式的范围定位
WHERE create_time >= '2024-01-01' AND create_time < '2025-01-01'   → 可考虑范围访问，仍需看计划

-- 2. 隐式类型转换
WHERE phone = 13800138000          → phone 是 VARCHAR 时隐式转换可能妨碍索引定位

-- 3. 前导模糊查询
WHERE name LIKE '%zhang'           → 通常不能定位普通 B+ 树前缀
WHERE name LIKE 'zhang%'           → 可考虑范围访问，仍需看计划

-- 4. 联合索引不满足最左前缀
-- 索引 (a, b, c)
WHERE b = 1 AND c = 2              → 不满足普通左前缀定位（仍可能有其他访问方式）
WHERE a = 1 AND c = 2              → 连续定位前缀至 a；c 仍可能用于过滤或覆盖
```

> [!tip]- **工程要点**：ICP 是 MySQL 5.6 的里程碑优化——它将 WHERE 过滤下推到存储引擎层，减少回表次数。但 ICP 并不能完全替代覆盖索引，覆盖须包含查询所需的全部列（包括筛选和排序等），还须权衡写入与存储成本。实践中，先用覆盖索引满足高频查询，再通过 ICP 减少低频查询的回表代价。

**参考资料：** 下一步：[05-Transactions and Isolation (事务与隔离级别)](<./05-Transactions and Isolation (事务与隔离级别).md>)

# 考察题目

## 1. 动手题

对十万行表分别建单列与联合索引，比较 `EXPLAIN ANALYZE`、回表和写入成本（MySQL 8.0.18 起支持 `EXPLAIN ANALYZE`，会实际执行；旧版本使用 `EXPLAIN` 并另行测量）。

> [!note]- 验收要点
> 记录扫描行数与实际耗时；覆盖索引可能减少回表但增加存储和写入维护。

## 2. 机制追问

二级索引命中后为何仍可能需要回表？

> [!note]- 参考答案
> 二级索引叶子通常保存索引列与主键，查询未覆盖的列需按主键访问聚簇索引；索引设计要考虑选择性、覆盖和写入成本。

# 从查询倒推索引：一个完整案例

在独立测试库创建下表，比较计划前先装入代表真实分布的数据；空表的计划不代表生产。

```sql
CREATE TABLE lab_index (
  id BIGINT PRIMARY KEY,
  tenant_id INT NOT NULL,
  created_at DATETIME NOT NULL,
  status VARCHAR(16) NOT NULL,
  payload VARCHAR(100) NOT NULL,
  KEY idx_tenant_created_status (tenant_id, created_at, status)
) ENGINE=InnoDB;
INSERT INTO lab_index VALUES
 (1,7,'2025-01-01 10:00:00','paid','a'),
 (2,7,'2025-01-02 10:00:00','open','b'),
 (3,8,'2025-01-01 10:00:00','paid','c');
SELECT id, created_at, status FROM lab_index
 WHERE tenant_id=7 AND created_at >= '2025-01-01' AND status='paid'
 ORDER BY created_at, id;
```

结果为 id 1。`tenant_id` 等值定位后扫描时间范围，`status` 在范围之后通常不能继续缩小单一连续范围，但仍可能用于索引过滤或覆盖；InnoDB 二级索引还带主键。若 SELECT 加 `payload`，该索引不能覆盖，选用它时可能回表；优化器也可能选择扫描其他路径。用 `EXPLAIN ANALYZE` 和真实负载观察，不把上述路径当保证；它会实际执行语句。

反例：只有 `(tenant_id, created_at, status)` 时，`WHERE status='paid'` 不具备普通左前缀定位；但优化器可能使用 skip scan、完整索引扫描等，不能一律断言“索引失效”。`YEAR(created_at)=2025` 通常不适合普通索引范围访问；半开区间 `created_at >= '2025-01-01' AND created_at < '2026-01-01'` 保留时间边界，更利于范围访问，仍需看计划。

本篇树高估算需将**内部页扇出**与**叶页行数**分开：假设内部页 1000 个子指针、叶页 100 行，三级树上限近似 `1000*1000*100=100000000` 行，且忽略页开销、填充和溢出；不是用内部记录大小估算叶页行数。一次逻辑树遍历不等于固定次数磁盘 I/O，页可已缓存，预读、并发和回表批处理也会改变实际 I/O。主键递增减少随机插入，不保证无页分裂或无热点。覆盖索引是逻辑上可从索引取齐列，不意味着所有 MVCC 场景绝不访问聚簇记录。

自测答案：叶页按键顺序链接，定位起点后可顺序读取范围而非每条重新从根查找；树高受页大小、行和键宽、页填充、插入模式及索引类型影响。索引列函数、隐式转换、通配符和跳列均是风险提示而非一律不使用索引的定理，函数索引、类型和优化器版本会改变结果。索引合并与联合索引应比较真实计划与写入成本，不能仅按遍历次数断言胜负。
