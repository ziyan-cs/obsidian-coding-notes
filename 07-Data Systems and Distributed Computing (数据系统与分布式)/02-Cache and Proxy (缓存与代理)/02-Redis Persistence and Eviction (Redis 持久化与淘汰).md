---
study_stage: backlog
review_due:
tags: [topic/caching, topic/reliability]
---

> [!abstract] 本篇要点
> 持久化回答重启后如何恢复数据，过期回答 key 何时失效，淘汰回答内存达到上限时舍弃谁，三者目标不同。RDB/AOF 的恢复点、fork 与 COW 成本以及 `maxmemory` 策略，必须结合写入峰值和可接受的数据损失选择。

# RDB Persistence (RDB 持久化)

**本节要点：** RDB 触发方式、BGSAVE 写时复制（COW）、RDB 文件结构、优缺点

## RDB 快照

RDB 是某一时点的数据集快照。常见单实例文件名是 `dump.rdb`，具体目录、文件名和触发规则以当前配置为准；快照间的写入是否可恢复取决于是否还启用 AOF/复制等机制。

### 触发方式

```ini
save 900 1           # 900 秒内至少 1 个 key 变化 → BGSAVE
save 300 10          # 300 秒内至少 10 个 key 变化 → BGSAVE
save 60  10000       # 60 秒内至少 10000 个 key 变化 → BGSAVE

```

### BGSAVE 写时复制（COW）

```text
Client              Redis Main Process        Forked Child           Disk
  │                        │                      │                  │
  ├── BGSAVE command ─────→│                      │                  │
  │                        ├── fork()             │                  │
  │                        ├─────────────────────→│                  │
  │                        │ Child process created│                  │
  │                        │                      │                  │
  │◄──── Parent continues  │                      │                  │
  │     handling requests  │                      │                  │
  │                        │                      ├── Write in-memory│
  │                        │                      │   data to temp   │
  │                        │                      │   RDB file ─────→│
  │                        │                      │                  │
  │                        │    Uses Copy-on-Write:                  │
  │                        │    fork shares memory pages             │
  │                        │    parent process copies on write       │
  │                        │                      │                  │
  │                        │                      ├── Write complete │
  │                        │                      │   rename to      │
  │                        │                      │   dump.rdb ─────→│
  │                        │◄──── Notify parent ──┤                  │
  │  BGSAVE 已在启动子进程后返回；任务完成需另行查询状态            │
```

**COW 代价：** fork 后，父进程对尚与子进程共享的内存页进行写入时会触发该页复制；页大小依操作系统与内存配置而变，不能假定每个命令只复制一个固定 4KB 页。需观察 fork 耗时、写入负载、内存余量和持久化任务状态；`rdb_changes_since_last_save` 仅表示快照后的写入计数，不是 COW 内存测量值。

### RDB 文件结构

```
┌──────────┬─────────────┬──────────────┬──────────────┬────────────┐
│ "REDIS"  │ RDB Version │ Aux Fields   │ Database Data│ EOF Marker │
│ 0006     │ 5 bytes     │    ...       │  key-value   │ 8 bytes    │
└──────────┴─────────────┴──────────────┴──────────────┴────────────┘
                      ↓
           ┌──────────────────────────────┐
           │ SELECTDB 0                   │
           │  key-value pairs             │
           │  Type Encoding + Key + Value │
           │  EXPIRETIME, etc.            │
           └──────────────────────────────┘
```

## RDB 优缺点

| 优点 | 缺点 |
|------|------|
| 文件紧凑，适合备份和灾难恢复 | 丢数据风险大（两次快照间写入全丢） |
| 可用于备份与迁移；加载时无需逐条重放历史命令 | BGSAVE 的 fork、COW 与磁盘写入仍有成本 |
| 子进程写，主进程性能影响小（除 fork） | 大数据量时 fork 耗时可能达秒级 |
| 单个文件，数据迁移方便 | 频繁执行影响磁盘 I/O |

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | BGSAVE 为什么减少阻塞 | 子进程写文件，但 fork 和 COW 等仍可能造成延迟 |
> | COW 对 Redis 的影响 | 写入量越大，子进程持有更多物理页，内存消耗可能翻倍 |
> | SAVE 和 BGSAVE 的区别 | SAVE 主进程阻塞写；BGSAVE 子进程写 |
> | RDB 适合什么场景 | 定时备份、灾备恢复、数据迁移 |
> | RDB 丢多少数据 | 最多丢最后一次 BGSAVE 到宕机间的所有写操作 |
>

> [!tip]- **工程要点**
> 是否同时启用 RDB 与 AOF 取决于恢复点目标、备份与写入开销。混合持久化是 AOF 重写时以 RDB 格式生成基底，不等于自动提供独立异地备份。用延迟监控和内存指标观察 fork/COW 成本。

>

> [!question]- 持久化检查
>
> - **常见误区**：以为 BGSAVE 完全零开销（fork 大内存实例可达秒级）；只开 RDB 却要求"不丢数据"（应配 AOF/混合持久化）。
> - **自测**：1) COW 机制下，BGSAVE 期间大量写操作会发生什么？ 2) 为什么 fork 会被形容为"可能阻塞主进程"？
>
>

# AOF Persistence (AOF 持久化)

**本节要点：** AOF 写回策略（always/everysec/no）、AOF 重写机制、AOF 文件格式、混合持久化

## AOF 日志

AOF（Append Only File）记录每个写命令，重启时重放恢复数据。

### 写回策略

```ini
appendfsync always     # 每条命令都 fsync 到磁盘（最安全，最慢）
appendfsync everysec   # 周期性 fsync；不是严格每秒一次的丢失上界
appendfsync no         # 交给 OS 决定刷盘（最快，丢最多）
```

| 策略 | 典型刷盘行为 | 故障边界 |
|------|--------------|----------|
| `always` | 每次写入后请求 fsync | 耐久性较强，但仍取决于存储设备及故障模型 |
| `everysec` | 后台大致按秒 fsync | 宕机可能丢最近已确认写入；阻塞/故障时不保证严格 1 秒上界 |
| `no` | 由操作系统决定何时刷盘 | 丢失窗口取决于 OS 与设备，不能写成固定秒数 |

### AOF 文件格式

```
*3\r\n$3\r\nSET\r\n$3\r\nkey\r\n$5\r\nvalue\r\n

解释：
*3          → 3 个参数
$3          → 参数长度 3
SET         → 命令
$3 → key    → 键
$5 → value  → 值
```

# AOF 重写（Rewrite）

AOF 文件随时间增长无限膨胀，需要定期压缩——重写不是读取旧 AOF，而是直接从内存数据生成。

## 触发时机

```ini
auto-aof-rewrite-percentage 100    # 文件比上次重写增大 100%
auto-aof-rewrite-min-size 64mb     # 文件至少 64MB
```

## 重写过程

```text
┌──────────────────────────────────────────────────────────────────────┐
│  Normal Write Path                                                   │
│                                                                      │
│  ┌──────────┐     ┌──────────────────┐     ┌──────────────────────┐  │
│  │SET foo   │────→│ Append to AOF    │────→│ fsync to disk        │  │
│  │bar       │     │ buffer           │     │ (every sec / every   │  │
│  └──────────┘     └──────────────────┘     │  op / OS-dependent)  │  │
│                                            └──────────────────────┘  │
├──────────────────────────────────────────────────────────────────────┤
│  AOF Rewrite Path                                                    │
│                                                                      │
│  ┌────────────────┐     ┌────────────────────────────┐               │
│  │ Current in-    │────→│ Scan memory and generate   │               │
│  │ memory state   │    │ minimal command set         │               │
│  └────────────────┘     └────────────────────────────┘               │
│                                                                      │
│  ┌────────────────────┐     ┌──────────────────────────────┐         │
│  │ Old AOF file may   │────→│ Fork child process to        │         │
│  │ be very large      │     │ perform rewrite              │         │
│  └────────────────────┘     └──────────────┬───────────────┘         │
│                                            │                         │
│                                            ▼                         │
│                          ┌──────────────────────────────┐            │
│                          │ Parent increment buffer →    │            │
│                          │ merge with rewritten content │            │
│                          └──────────────┬───────────────┘            │
│                                         │                            │
│                                         ▼                            │
│                          ┌──────────────────────────────┐            │
│                          │ New AOF file replaces old    │            │
│                          └──────────────────────────────┘            │
│                                                                      │
│  Example: A key incremented 1000 times                               │
│  → rewrite as SET key 1000 (only the final state preserved)          │
└──────────────────────────────────────────────────────────────────────┘
```

**重写优化：** 从当前内存状态生成足以恢复该状态的命令/基底表示，而非机械地读取旧 AOF 并逐行压缩。上面是概念流程；Redis 7+ 的 AOF 可由基底文件、增量文件及 manifest 共同管理，不能按“单个新 AOF 原子替换单个旧文件”解释所有版本。[Redis 持久化文档](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)

## 混合持久化（Redis 4.0+）

```ini
aof-use-rdb-preamble yes
```

AOF 重写时，将当前内存数据以 RDB 格式写在 AOF 文件开头，后接增量 AOF 命令：

```
┌──────────────────┬──────────────────────────┐
│  RDB Snapshot    │  AOF Incremental Cmds    │
│  (Full Data)     │  (Post-rewrite Writes)   │
└──────────────────┴──────────────────────────┘
```

**优势：** RDB 基底加增量日志通常有利于缩短加载时间；实际可恢复写入范围仍取决于 fsync、文件完整性、故障与备份策略。

## RDB vs AOF 对比

| 特性 | RDB | AOF | 混合 |
|------|-----|-----|------|
| 文件大小 | 小 | 大 | 中等 |
| 恢复速度 | 快 | 慢（重放所有命令） | 快 |
| 数据安全性 | 两次快照间的写入有风险 | 受 fsync 策略与设备语义影响 | 同样受增量 AOF 刷盘与文件完整性影响 |
| 对性能影响 | fork 阻塞 + COW | 写回策略影响写延迟 | 折中 |
| 可读性 | 二进制 | 文本协议（可读） | 二进制开头 |

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | AOF everysec 的取舍 | 延迟与耐久性折中；不承诺严格 1 秒丢失上界 |
> | AOF 重写为什么用子进程 | 避免阻塞主进程 + fork 后的 COW 保证数据一致性 |
> | AOF 文件损坏怎么办 | `redis-check-aof --fix` 修复 |
> | 混合持久化加载流程 | 读文件头判断是否为 RDB → 加载 RDB → 重放剩余 AOF |
> | AOF rewrite 中的增量处理 | 旧版有重写缓冲区；Redis 7 多段 AOF 使用增量文件与 manifest |
>

> [!tip]- **工程要点**
> 生产配置应由恢复点目标、恢复时间目标、备份演练和目标 Redis 版本决定。AOF 不替代备份，RDB 也不自动成为异地备份；`INFO persistence` 与延迟指标用于定位问题，但不能单凭一个计数器证明数据安全。

>
>

# Expiration and Eviction (过期与淘汰)

**本节要点：** 过期策略（定期删除 + 惰性删除）、内存淘汰的 8 种策略、LRU 近似实现、LFU

> [!warning] Redis 配置与实现细节随版本变化
> `hz`、采样数、时间预算、可用淘汰策略以及对象内部位布局都应以当前 Redis 官方文档和实际配置为准。这里保留机制心智模型，不把示意常量当作稳定面试答案。

## 过期策略

Redis 中 key 过期后的删除机制，混合使用两种策略：

### 惰性删除（Lazy Deletion）

```
访问 key → 检查是否过期 → 过期则删除并返回 nil
                          未过期则正常返回
```

- **优点**：CPU 友好，只在访问时检查
- **缺点**：过期 key 可能长期占用内存（不被访问就不删除）

### 定期删除（Active Expiration）

```c
// serverCron 定时调用的 activeExpireCycle（简化）
void activeExpireCycle(void) {
    for (int i = 0; i < dbs_per_call; i++) {
        redisDb *db = server.db[current_db];
        // 从过期字典中随机抽 20 个 key
        for (int j = 0; j < 20; j++) {
            sds key = getRandomExpiredKey(db->expires);
            if (key == NULL) break;
            if (isExpired(key)) {
                deleteKey(db, key);  // 删除
                expired++;
            }
        }
        // 如果过期 key 比例 > 25%，继续循环
        if (expired <= 20/4) break;  // 过期比例低则结束本轮示意
    }
    // 最多执行 25ms，防止阻塞
}
```

**定期删除的特点：**
- 周期性抽样并删除过期 key，避免惰性删除造成长期内存占用
- 执行频率、抽样与时间预算由 Redis 版本和 `hz` / active-expire 相关配置共同影响
- 过期比例较高时会继续努力清理，但不能把固定阈值背成跨版本规则

## 内存淘汰（Eviction）

当 `maxmemory` 达到上限时，按策略淘汰 key 释放内存。

```ini
maxmemory 4gb
maxmemory-policy allkeys-lru       # 8 种策略之一
```

### 8 种淘汰策略

| 策略 | 范围 | 淘汰依据 | 说明 |
|------|------|---------|------|
| `noeviction` | — | — | 需要额外内存的写入可能返回 OOM；并非所有写命令均失败 |
| `allkeys-lru` | 所有 key | LRU | 淘汰最近最少使用的 key（最常用） |
| `allkeys-lfu` | 所有 key | LFU | 淘汰访问频率最低的 key |
| `allkeys-random` | 所有 key | 随机 | 随机淘汰 |
| `volatile-lru` | 设置了 TTL 的 key | LRU | 从设置 TTL 的 key 中近似淘汰最近最少使用者 |
| `volatile-lfu` | 设置了 TTL 的 key | LFU | 从设置 TTL 的 key 中近似淘汰低频者 |
| `volatile-random` | 设置了 TTL 的 key | 随机 | 随机淘汰 |
| `volatile-ttl` | 设置了 TTL 的 key | TTL 最短 | 淘汰最快过期的 key |

## LRU 近似实现

Redis 没有用精确 LRU（代价高），而是采样近似 LRU：

```c
// 每次淘汰时随机采样 N 个 key（默认 N=5）
// 从中淘汰空闲时间最长的那个
// maxmemory-samples 5  可调整采样数

// 每个 redisObject 都有一个 lru 字段
typedef struct redisObject {
    unsigned lru:24;      // LRU 时间戳（分钟级精度）
    // ...                // ≈ 24 位可存 194 天
} robj;

// 计算空闲时间
unsigned long long estimateObjectIdleTime(robj *o) {
    return (server.lruclock - o->lru);  // 近似
}
```

**采样数的影响：**
- samples=5：近似 LRU，性能好但淘汰不够精确
- samples=10：更接近精确 LRU，但淘汰时开销略增

## LFU 实现

Redis 4.0+ 支持 LFU 淘汰，用双向计数器：

```c
// lru 字段在 LFU 模式下复用为：
// ┌──────────────┬────────────────┐
// │  16-bit LDT  │  8-bit counter │
// │ 最后递减时间   │ 对数计数器      │
// └──────────────┴────────────────┘

// 对数计数器：访问次数越多，计数器增长越慢
// counter = 1 + (counter * LFU_LOG_FACTOR) / ...
// 最大值 255，所以频繁访问不会溢出

// 衰减：按经过的衰减周期减少计数，具体以版本实现为准
// lfu-decay-time 1   # 每 1 分钟衰减一次
```

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | 惰性删除 + 定期删除的效果 | 在内存及时回收与 CPU 开销间折中，效果受负载和配置影响 |
> | 定期删除每次多久 | 由版本与运行时配置决定，需查当前文档/实测 |
> | LRU 和 LFU 选哪个 | 请求频率均匀用 LRU；有热点用 LFU（某些 key 访问极高） |
> | allkeys-lru 最常用 | 因为它对所有 key 公平，不会因未设 TTL 就留在内存 |
> | 淘汰时是否立即释放内存 | 取决于 lazyfree-lazy-eviction 等配置；可能异步释放 |
>

> [!tip]- **工程要点**
> 生产环境通常 `maxmemory-policy allkeys-lru` + 合理设置 `maxmemory`（按 COW、复制缓冲、客户端缓冲和 OS 等实际峰值留余量）。监控 `evicted_keys` 与命中率、工作集和延迟共同判断；淘汰可能是设计预期。

>

> [!note] 过期与淘汰小结
>
> 过期是 key 的生命周期语义，淘汰是在内存达到 `maxmemory` 后的资源策略；二者不能混为一谈。Redis 通过访问时检查与后台主动清理处理过期 key，再按 `maxmemory-policy` 在候选 key 中淘汰。生产选型要看数据是否允许被驱逐、TTL 覆盖率、写入峰值和持久化/COW 内存余量。

> [!question]- 自测：先回答再展开
> 1. 一个 key 有 TTL 却迟迟未访问，为什么不应假设它会立刻释放内存？
> 2. `volatile-*` 与 `allkeys-*` 的候选集合有何不同？
> 3. `evicted_keys` 持续增长时，为什么不能只盲目调大采样数？
>
>

**参考资料：** 下一步：[03-Cache Consistency Problems (缓存一致性问题)](<./03-Cache Consistency Problems (缓存一致性问题).md>)


# 恢复点推演

假设仅启用 RDB：10:00 快照完成，10:03 更新订单，10:05 进程连同内存丢失；若没有其他恢复来源，恢复后看不到该更新。若同时启用 AOF，结论取决于实际重启加载的 AOF 是否包含该写入及刷盘和存储故障。进程崩溃与断电不是相同故障实验。备份要独立保存并演练恢复，复制也可能复制误删。

`BGSAVE` 返回成功通常只表示后台任务启动；查看 `INFO persistence` 的任务状态和最后结果，不能把返回值当成快照已完成。上文 RDB 字节图、旧 AOF rewrite 缓冲和 LRU/LFU 伪代码仅为历史机制示意，不是当前版本的格式或源码；校验与修复 AOF 前应先备份文件，修复可能截断数据。

# 考察题目

## 1. 动手题

在测试 Redis 分别设置 RDB/AOF 与 maxmemory，写键后模拟重启及内存压力。

> [!note]- 验收要点
> 记录哪些键丢失、被淘汰及配置条件；不把“写入成功”当磁盘持久保证。

## 2. 机制追问

Redis 返回写入成功，断电后数据一定存在吗？

> [!note]- 参考答案
> 取决于 RDB/AOF 策略、刷盘时机和故障模型；过期与内存淘汰还会删除键。需要明确 Redis 在系统中的持久性承诺。

> 相关：[[02-Redis Cache Patterns (Redis 缓存模式)]]
