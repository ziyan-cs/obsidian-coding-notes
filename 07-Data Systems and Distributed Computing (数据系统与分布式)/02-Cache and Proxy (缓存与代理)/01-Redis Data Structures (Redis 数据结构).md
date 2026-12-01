---
study_stage: backlog
review_due:
tags: [topic/caching, topic/data-structures]
---

> [!abstract] 本篇要点
> Redis 的 key 映射到带编码实现的数据结构；选型不只看命令，还要看元素规模、访问模式和内存放大。原子命令只保证单次操作，跨 key 业务不变量仍需事务、Lua 或上层协议。

# SDS Strings (简单动态字符串)

**本节要点：** SDS 设计原理、相比 C 字符串的优势、内存预分配策略、二进制安全

## SDS 结构

Redis 自定义的字符串类型，替代 C 字符串（`char*`）：

```c
// Redis 3.2+ 的 SDS 实现（5 种长度类型）
struct sdshdr8 {
    uint8_t len;      // 已使用字节数
    uint8_t alloc;    // 总分配字节数（不含头和 null 终止符）
    unsigned char flags; // 低 3 位存类型（sdshdr5/8/16/32/64）
    char buf[];       // 数据数组（柔性数组）
};
// sdshdr16/32/64 同理，len/alloc 类型不同
```

**为什么设计 5 种类型：** 根据字符串长度选择最小的 header（sdshdr5/sdshdr8/sdshdr16/sdshdr32/sdshdr64），节省内存。

## SDS 相比 C 字符串的优势

| 问题 | C 字符串 | SDS |
|------|---------|-----|
| **获取长度** | O(n) 遍历 | O(1) 读 len 字段 |
| **缓冲区溢出** | `strcat` 可能覆盖邻接内存 | API 自动检查 alloc 并扩容 |
| **内存重分配** | 每次修改都需要 | 预分配 + 惰性释放 |
| **二进制安全** | 遇 `\0` 截断（空字符结尾） | 用 len 记录长度，`\0` 可存储 |
| **兼容 C 函数** | 天生兼容 | 也兼容（末尾保留 `\0`） |

## 内存预分配策略

```c
// SDS 扩容策略（sds.c 中的 sdsMakeRoomFor）
if (newlen < SDS_MAX_PREALLOC)     // 1MB 以内
    newlen *= 2;                    // 加倍（翻倍增长）
else
    newlen += SDS_MAX_PREALLOC;     // 超过 1MB 后每次加 1MB

// 例：当前 "abc"（len=3）
// append "defghij" → newlen = 10 → 实际分配 20（预分配）
// 下次 append 只需抄一次，避免频繁 realloc
```

**惰性释放：** `sdstrim(s, "X")` 可移动保留的数据并修改长度，不释放内存；`sdsclear(s)` 将 len 置 0 但保留 alloc。真正释放用 `sdsfree()`。

## SDS API 速查

```c
sds s = sdsnew("hello");        // 创建，O(len)
sds s = sdsempty();             // 创建空串
s = sdscat(s, " world");        // 拼接（可能 realloc）
s = sdscpy(s, "new");           // 覆盖
s = sdstrim(s, "abc");          // 去除两端指定字符
sdstoupper(s);                  // 转大写
sdsrange(s, 0, 2);             // 取子串 [0,2]
sdsfree(s);                     // 释放
```

**API 设计特点：** 可能重新分配的 SDS API 返回 `sds`（可能因 realloc 改变地址），调用者必须用返回值。

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | SDS 如何 O(1) 获取长度 | header 中存 len 字段 |
> | 二进制安全含义 | 可存 `\0`、图片等非文本数据 |
> | 预分配阈值 1MB | 小字符串加倍，大字符串线性增长 |
> | SDS 相比 std::string | Redis C 实现，内存紧凑；std::string SSO 且有 RAII |
>

> [!tip]- **工程要点**
> SDS 的预分配策略是"空间换时间"的典型——大多数 append 操作无需重新分配。`SDS_MAX_PREALLOC` 设为 1MB 避免大字符串翻倍浪费。

>
>

# ziplist and listpack (压缩列表)

**本节要点：** ziplist 内存布局、连锁更新问题、listpack 的改进、何时使用

# ziplist（压缩列表）

Redis 为小数据量设计的紧凑型双向链表结构，连续内存存储：

```
ziplist 整体布局：
┌─────────┬────────┬───────┬───────┬───────┬─────┬───────┐
│ zlbytes │ zltail │ zllen │ entry │ entry │ ... │ zlend │
│ 4B      │ 4B     │ 2B    │  ...  │  ...  │     │ 1B    │
└─────────┴────────┴───────┴───────┴───────┴─────┴───────┘
```

## 每个 entry 的结构

```
┌────────────────┬────────────────┬────────────────┐
│ prev_entry_len │ encoding       │ content        │
│ 1/5 B          │ variable len   │ variable len   │
└────────────────┴────────────────┴────────────────┘
```

- **prev_entry_len**：前一个 entry 的长度（1 字节 < 254，否则 5 字节）
- **encoding**：编码类型（整数/字符串长度）
- **content**：实际数据

## 连锁更新

```c
// 问题场景：连续多个 entry 长度都在 250-253 之间
// 每个 entry 的 prev_entry_len 仅用 1 字节存储（够用）
// 突然修改第一个 entry 使其变长为 255+
// → 第二个 entry 的 prev_entry_len 需从 1 字节扩为 5 字节
// → 第二个 entry 变长 → 第三个 entry 也要扩展...
// → 连锁反应！时间复杂度 O(n²)

// 连锁更新在特定边界长度变化时可能发生；频率与数据分布有关，不应说成必然可忽略
```

# listpack（紧凑列表）

Redis 5.0 引入，旨在替代 ziplist，解决连锁更新问题：

```
listpack entry（与 ziplist 关键区别）：

ziplist:  [prev_len] [encoding] [content]
listpack: [encoding] [content]  [backlen]
                                 ↑ 冗余的自身长度（从后向前解析）
```

**listpack 的改进：**
- 去掉 `prev_entry_len`，每个 entry 不依赖前一个节点
- 增加 `backlen`：从尾部向前解析时知道当前 entry 的长度
- **连锁更新完全消除**——一个 entry 修改不影响其他 entry

**适用场景：** 小型聚合对象的紧凑编码；List、Hash、ZSet、Set 的内部编码选择与阈值并不完全相同，并随 Redis 版本变化。

## 使用条件

```text
Redis <= 6.2：小 Hash / ZSet 的 ziplist 配置名以 *-max-ziplist-* 为主
Redis >= 7.0：小 Hash / ZSet 的配置名改为 *-max-listpack-*
例如 hash-max-listpack-entries、hash-max-listpack-value、
     zset-max-listpack-entries、zset-max-listpack-value。
超过容量/元素大小阈值后，Hash 可转为 hashtable，ZSet 可转为 skiplist 编码。
List 通常使用 quicklist 组织节点，不应套用 Hash 的阈值。
```

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | ziplist 连锁更新 | 修改一个 entry 导致后续 entry 的 prev_len 扩张，取决于数据分布 |
> | listpack 解决了什么 | 去掉 prev_len 字段，消除连锁更新 |
> | ziplist 优点 | 内存连续，CPU 缓存友好，小数据时比 hashtable 省内存 |
> | 什么时候升级 | 按当前版本与对象类型的编码阈值决定；不要背统一的 64B 规则 |
>

> [!tip]- **工程要点**
> ziplist/listpack 的关键价值是紧凑存储，但内存节省倍数依数据而变。用 `OBJECT ENCODING key` 观察实例实际编码；参见 [Redis 编码文档](https://redis.io/docs/latest/commands/object-encoding/) 与 [内存优化文档](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/)。

>
>

# skiplist (跳表)

**本节要点：** 跳表数据结构、层高概率分布、与平衡树/B+ 树的对比、ZSet 实现

## 跳表（Skiplist）

Redis Sorted Set 的有序结构核心，基于多级索引的链表：

```text
在跳表中查找数值 31：
从最高层级开始，在每一层向后跳跃遍历。
25 往后到 55（数值过大），下降一层 → 从 25 向后找到 31
期望时间复杂度：O(log n)；最坏可退化为 O(n)

Level 3: HEAD ──────────→ 17 ──────→ 25 ─────────────→ 55 ─────────────→ ∞

Level 2: HEAD ────→ 12 ─→ 17 ──────→ 25 ─────────────→ 55 ─────→ 67 ───→ ∞

Level 1: HEAD ────→ 12 ─→ 17 → 19 ─→ 25 ─→ 31 ───────→ 55 ─────→ 67 ───→ ∞
```

### 节点结构

```c
#define ZSKIPLIST_MAXLEVEL 32  // 最大层数（2^32 个元素足够）
#define ZSKIPLIST_P 0.25       // 层高概率因子

typedef struct zskiplistNode {
    sds ele;                    // 存储的实际数据（SDS）
    double score;               // 分值（排序依据）
    struct zskiplistNode *backward; // 后退指针（仅第一层用）
    struct zskiplistLevel {
        struct zskiplistNode *forward; // 前进指针
        unsigned long span;    // 跨度（到下一节点的距离）
    } level[];                 // 柔性数组，层高随机生成
} zskiplistNode;

typedef struct zskiplist {
    struct zskiplistNode *header, *tail;
    unsigned long length;      // 节点数
    int level;                 // 当前最大层数
} zskiplist;
```

### 层高生成算法

```c
// 每次创建节点时随机生成层高
// P=0.25 意味着 75% 的节点在 level 1，逐层递减
int zslRandomLevel(void) {
    int level = 1;
    while ((random() & 0xFFFF) < (ZSKIPLIST_P * 0xFFFF))
        level += 1;
    return (level < ZSKIPLIST_MAXLEVEL) ? level : ZSKIPLIST_MAXLEVEL;
}
// 概率分布：level 1 = 75%, level 2 ≈ 18.75%, level 3 ≈ 4.69%...
// 期望层高 = 1/(1-P) = 1.33
```

## 操作复杂度

下表为结构层面的典型复杂度：跳表为随机化期望值，最坏可退化；平衡树假设保持平衡，范围查询输出 k 项。B+ 树的实际 I/O 与节点扇出、存储布局有关，不能仅凭渐进复杂度断定最优。

| 操作 | 跳表 | 平衡树 | B+ 树 |
|------|------|--------|-------|
| 查找 | O(log n) | O(log n) | O(log n) |
| 插入 | O(log n) | O(log n) | O(log n) |
| 范围查询 | O(log n + k) | O(log n + k) | O(log n + k) |
| 实现难度 | 简单 | 复杂（AVL 旋转/红黑染色） | 中等 |
| 内存 | 约 1.33× 指针（avg） | 2× 指针 | 更高 |
| 缓存友好 | 差（跳跃式访问） | 差 | 好（页式存储） |

**Redis 为什么选跳表而不是平衡树做 ZSet：**
1. 范围查询简单——`ZRANGE` 只需沿第一层链表遍历
2. 插入/删除不需旋转/重平衡，代码更简洁
3. 层高随机化，平均性能稳定

## ZSet 使用的两种结构

```c
// 大型 ZSet 的结构示意；小型 ZSet 在 Redis >= 7.0 通常使用 listpack
typedef struct zset {
    dict *dict;         // 元素查找通常期望 O(1)，具体值布局依版本
    zskiplist *zsl;    // score→key 排序（范围查询）
} zset;
```

| 条件 | 编码 | 说明 |
|------|------|------|
| 小型对象，满足当前 `zset-max-listpack-*` 阈值 | listpack（Redis >= 7.0） | 紧凑存储；旧版可能是 ziplist |
| 超出紧凑编码阈值 | skiplist 编码（含字典与跳表） | 支持按元素查分值与按分值范围访问 |

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | 跳表查找流程 | 从最高层向右&向下，类似"二分查找的链表版" |
> | 层高概率 P=1/4 | 经验值的分时，指针数约 1.33n，查询性能好 |
> | 跳表 vs B+ 树 | B+ 树磁盘 I/O 少（页式存储），跳表内存友好 |
> | ZRANGE 实现 | 沿第一层 forward 指针遍历（已排序的双向链表） |
> | dict 的作用 | 通过字典期望 O(1) 定位元素；具体编码和布局依版本 |
>

> [!tip]- **工程要点**
> 跳表是典型的"以空间换时间"结构，每层索引是概率性平衡而非确定性平衡。Redis 中跳表主要用于 ZSet，此外还在集群中用做内部数据结构。

>
>

# dict Hash Table (字典与渐进式 rehash)

**本节要点：** dict 结构、rehash 触发条件、渐进式 rehash 如何避免阻塞、与 Java HashMap 区别

## Redis dict 结构

```c
// Redis 6.2 风格的字典结构示意，并非所有版本的实际布局
typedef struct dict {
    dictType *type;          // 类型特定函数（hash/compare/keydup...）
    void *privdata;          // 私有数据
    dictht ht[2];            // 两张哈希表（ht[0] 在用，ht[1] 在 rehash）
    long rehashidx;          // rehash 进度（-1 表示无进行中 rehash）
    unsigned long iterators; // 正在迭代的迭代器数
} dict;

typedef struct dictht {
    dictEntry **table;       // 哈希表数组
    unsigned long size;      // 表大小（2^n）
    unsigned long sizemask;  // 掩码 = size - 1（计算索引用）
    unsigned long used;      // 已用节点数
} dictht;

typedef struct dictEntry {
    void *key;               // 键
    union {
        void *val;
        uint64_t u64;
        int64_t s64;
    } v;                     // 值（节省内存的 union）
    struct dictEntry *next;  // 链地址法解决冲突
} dictEntry;
```

## Rehash 机制

### 触发条件

```c
// 以下为 Redis dict 的实现示意；阈值/策略可能随版本变化，不是 Redis 命令层保证
// load_factor = ht[0].used / ht[0].size
// 传统实现通常在允许扩容时负载因子达到 1 左右触发扩容；
// fork 子进程期间为减少 copy-on-write 可能延后普通扩容，强制扩容阈值亦属实现细节
// 缩容阈值同样属于版本实现细节，具体以目标版本源码/配置验证

// Redis 6.2 常规扩容请求 used * 2，再向上取 2 的幂；其他版本与情形不可一概而论
```

### 渐进式 Rehash

```c
// Redis 6.2 风格的简化伪代码：分批迁移降低单次工作量，不保证零阻塞
void dictRehash(dict *d, int n) {
    int empty_visits = n * 10;  // 最多遍历的空桶数
    while (n-- && d->ht[0].used != 0) {
        // 找到下一个非空桶
        while (d->ht[0].table[d->rehashidx] == NULL) {
            d->rehashidx++;
            if (--empty_visits <= 0) return; // 空桶太多，提前退出
        }
        // 迁移该桶的所有 entry 到 ht[1]
        dictEntry *de = d->ht[0].table[d->rehashidx];
        while (de) {
            dictEntry *next = de->next;
            int idx = hash(de->key) & d->ht[1].sizemask;
            de->next = d->ht[1].table[idx];
            d->ht[1].table[idx] = de;
            de = next;
            d->ht[0].used--;
            d->ht[1].used++;
        }
        d->ht[0].table[d->rehashidx] = NULL;
        d->rehashidx++;
    }
    // 全部迁移完成 → 交换 ht[0] 和 ht[1]，重置
    if (d->ht[0].used == 0) {
        free(d->ht[0].table);
        d->ht[0] = d->ht[1];
        memset(&d->ht[1], 0, sizeof(dictht));
        d->rehashidx = -1;
    }
}
```

**渐进式 rehash 的关键设计：**
1. **分步执行**：有关字典操作可能顺带调用 `_dictRehashStep`；迭代器、暂停 rehash 或版本策略可使其跳过，不能说每次操作必迁移。
2. **后台推进**：Redis 6.2 在配置及条件允许时可经 `serverCron` → `databasesCron` → `incrementallyRehash` 推进，不保证每次 cron 都迁移。
3. **查找已有键**：rehash 期间先查旧表，必要时再查新表；更新或删除作用于找到键的那张表，而非一律操作旧表。
4. **新增只进 ht[1]**：rehash 期间新插入的数据直接放 ht[1]，ht[0] 只减不增

## 对比 Java HashMap

| 特性 | Redis dict | Java HashMap |
|------|-----------|-------------|
| 冲突解决 | 链地址法（头插） | 链地址 + 红黑树（还受表容量等条件约束） |
| rehash 方式 | 渐进式（降低集中停顿，不保证不阻塞） | 一次性 rehash |
| 扩容因子 | 常规约 ≥ 1，延后及强制策略依版本 | 默认 0.75，可配置 |
| 容量 | 2^n（用 & 取模） | 2^n |
| 缩容 | 支持（触发条件依版本而异） | 无自动缩容；可重建 HashMap |

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | 渐进式 rehash 如何减轻停顿 | 分批迁移桶，单桶碰撞链仍可能较长 |
> | rehash 期间查询流程 | 先查 ht[0]，没找到再查 ht[1] |
> | 新数据写入 | rehash 期间新增到 ht[1] |
> | 扩容后容量 | Redis 6.2 常规扩容请求 `used * 2` 后向上取 2 的幂；依版本和路径而异 |
> | 缩容条件 | 依版本实现而定 |
> | 为什么用链地址 | 冲突元素可通过链表组织；需承担节点和指针开销 |
>

> [!tip]- **工程要点**
> dict 是 Redis 全局键空间的基础——`redisDb->dict` 存所有 key-value。渐进式 rehash 的设计思想（分批迁移、读写查两张表、新增只进新表）被许多需要在线扩容的系统借鉴。

>
>

**参考资料：** 下一步：[02-Redis Persistence and Eviction (Redis 持久化与淘汰)](<./02-Redis Persistence and Eviction (Redis 持久化与淘汰).md>)


# 选型练习：操作与数据模型

给每个用户维护去重标签：`SADD user:42:tags cpp redis` 后重复添加 `cpp` 不会增加成员数，`SISMEMBER` 判断成员资格；若要按分数排序则用 ZSet，Hash 则适合字段到值映射。不要用 `SMEMBERS` 一次取无限大集合：用 `SSCAN` 分批消费，但迭代可能重复，且并发修改时并非快照。

同分 ZSet 的成员按字节字典序排序；跳表复杂度是随机层高下的**期望**，不是最坏保证。SDS 能存 NUL 不意味着传给以 NUL 结束的 C API 时仍保留全部内容。上述内部结构为历史版本示意，实际布局与阈值须核对部署版本。参考 Redis 官方源码 [6.2 dict.c](https://github.com/redis/redis/blob/6.2/src/dict.c)、[8.12.0 dict.c](https://github.com/redis/redis/blob/8.12.0/src/dict.c)：实现和强制扩容阈值已变化；命令层复杂度另见 [ZADD](https://redis.io/docs/latest/commands/zadd/)（每个元素 O(log N)），不要把结构期望和命令文档混为最坏延迟保证。

# 考察题目

## 1. 动手题

用 String、Hash、Set 分别实现同一访问需求，测对象数量、内存和请求延迟。

> [!note]- 验收要点
> 选型基于操作模式与数据规模，报告序列化和网络往返成本。

## 2. 机制追问

Redis 结构选型为什么不能只看命令时间复杂度？

> [!note]- 参考答案
> 还要看元素数量、编码、内存开销、访问模式、网络往返和持久化成本；用目标负载验证，而非只背 O(1)。

> 相关：[[02-Redis Cache Patterns (Redis 缓存模式)]]
