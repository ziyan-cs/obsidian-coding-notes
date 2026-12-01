---
study_stage: backlog
review_due:
tags: [topic/caching, topic/consistency, topic/databases]
---

> [!abstract] 本篇要点
> MySQL 保存业务真相，Redis 提供派生的快速读取；读写顺序、失效窗口和故障补偿决定缓存是否可靠。

# MySQL vs Redis 定位

**本节要点：** MySQL 与 Redis 缓存策略对比、缓存穿透/击穿/雪崩、读写缓存一致性方案

| 特性 | MySQL | Redis |
|------|-------|-------|
| 数据类型 | 结构化表（行列） | Key-Value + 多种数据结构 |
| 数据存储 | 磁盘（持久化） | 内存（可持久化） |
| 吞吐与延迟 | 取决于索引、事务、硬件与查询模型 | 取决于命令、数据大小、网络与部署；须压测 |
| 查询能力 | 复杂 SQL 查询 | 简单 KV + 特定操作 |
| 数据容量 | TB 级 | 受限于内存大小 |
| 一致性 | 事务/隔离语义依存储引擎与读写路径 | 复制与读写路径依部署/命令而定，不等于固定“最终一致” |

**缓存定位：** Redis 是 MySQL 的前置加速层，不是替代品。

# 缓存架构模式

## Cache-Aside（旁路缓存）

应用程序同时维护缓存和数据库——最常用的模式。

```
读流程：
  请求 → 查缓存 → 命中 → 返回
               ↓ 未命中
           查数据库 → 写入缓存 → 返回

写流程：
  请求 → 写数据库 → 删除缓存（或更新缓存）
```

```cpp
// Cache-Aside 读（C++ + hiredis）
// 接口伪代码，未处理错误、reply 生命周期和事务；不可直接用于生产。
string getUser(int userId) {
    redisReply* reply = (redisReply*)redisCommand(c,
        "GET user:%d", userId);
    if (reply && reply->type == REDIS_REPLY_STRING) {
        string val = reply->str;
        freeReplyObject(reply);
        return val;
    }
    freeReplyObject(reply);

    // 缓存未命中 → 查数据库 → 写缓存
    User user = db.query("SELECT * FROM user WHERE id = ?", userId);
    redisCommand(c, "SETEX user:%d 3600 %s", userId, user.toJson().c_str());
    return user.toJson();
}

// Cache-Aside 写
void updateUser(int userId, const string& data) {
    db.execute("UPDATE user SET ... WHERE id = ?", userId, data);
    redisCommand(c, "DEL user:%d", userId);  // 删除缓存，而非更新
}
```

**为什么写时删除缓存而不是更新缓存？**
```
更新缓存的问题：
  写 1 → 更新缓存为 A
  写 2 → 更新缓存为 B
  (写 2 先完成，写 1 后完成 → 缓存为 A，数据库为 B → 不一致！)

删除缓存：
  读取时如果缓存不存在 → 重建缓存；并发回填或失效失败仍可能留下旧值，必须另设收敛机制
```

## 其他模式

**Read-Through（穿透读）：**
```
缓存层位于数据库前面，应用只与缓存交互。
缓存未命中时，缓存组件自动加载数据库数据。
适合：对应用透明的缓存方案（如 Redis Enterprise 的 Auto Tiering）
```

**Write-Through（穿透写）：**
```
先写缓存，缓存同步写数据库（同步）。
优点：写路径同步传播；不自动保证跨系统强一致，仍需定义失败与并发语义
缺点：写入延迟增加（两次写入）
```

**Write-Behind（异步写）：**
```
先写缓存，异步批量写数据库。
优点：写入性能极高
缺点：可能丢数据（缓存崩溃）
适合：日志/计数场景
```

# 缓存三大问题

## 缓存穿透

```
问题：查询一个**不存在**的数据
  → 缓存未命中 → 查询数据库（也不存在）→ 不写缓存
  → 下次同样的请求再次穿透到数据库
  → 恶意攻击：大量请求不存在的 key → 数据库被打垮

解决方案：

1. 缓存空值（最简单有效）
   user = redis.get(key)
   if not user:
       user = db.query(key)
       if not user:
           redis.setex(key, 60, EMPTY_PLACEHOLDER)  # 短时间缓存空值
       else:
           redis.setex(key, 3600, user)

2. 布隆过滤器（Bloom Filter）
   - 将所有存在的 key 放入布隆过滤器
   - 请求先过布隆过滤器：不存在 → 直接拒绝
   - 优点：节省内存，O(1) 判断
   - 缺点：有误判率（可能认为存在但实际不存在）

3. 参数校验
   - 明显不合法的参数直接拒绝（如 user_id = -1）
```

## 缓存击穿

```
问题：一个**热点 key** 在缓存过期的一瞬间
  → 大量并发请求同时发现缓存过期
  → 全部去查询数据库 → 数据库瞬间高负载

解决方案：

1. 互斥锁（Mutex Key）
   - 缓存过期时，只有一个线程去查数据库
   - 其他线程等待

   // 以下是简化反例：无 owner token、无安全释放、递归无上限；不可使用。
   public String get(key) {
       String value = redis.get(key);
       if (value == null) {
           if (redis.setnx("lock:" + key, 1, 10)) {
               // 只有拿到锁的线程查数据库
               value = db.query(key);
               redis.set(key, value, 3600);
               redis.delete("lock:" + key);
           } else {
               Thread.sleep(50);  // 等待
               return get(key);   // 重试
           }
       }
       return value;
   }

2. 热点数据永不过期
   - 不设置过期时间
   - 后台线程异步更新
   - 适合不要求实时一致性的数据
```

## 缓存雪崩

```
问题：大量缓存同时过期 或 Redis 崩溃
  → 所有请求直达数据库 → 数据库被打垮

解决方案：

1. 过期时间加随机值（避免同时过期）
   redis.setex(key, base_ttl + random(0, 300), value)
   # base_ttl=3600, random=0-300s → 过期时间分布在 3600-3900s

2. 多级缓存
   - L1: 本地缓存（Caffeine/Guava Cache）
   - L2: Redis 集群
   - L3: MySQL
   本地缓存分担大部分请求，减少 Redis 和 MySQL 压力

3. Redis 高可用
   - 主从 + 哨兵
   - Redis Cluster
   - 避免单点故障

4. 限流 + 降级
   - 请求量过大时直接返回"服务繁忙"
   - 保护数据库不被打垮
```

# 读写缓存一致性

常见的最终一致性方案：

```
更新数据库 → 失效缓存 → 后续读取回源并回填（Cache-Aside 常用流程）
若缓存删除失败、读写交错或回填使用落后副本，旧值可能持续存在；必须设计重试、TTL/版本号或对账等收敛机制。

C 端对一致性要求高的场景：
  如果必须"写后立即读"一致：
    → 明确从主库/权威源读取或维护会话粘滞
    → 以版本号、失效通知或业务状态机处理可见性；锁不是默认答案

先定义该字段允许多长时间读到旧值，以及错读的业务损失。
缓存不一致没有通用“几毫秒到几秒”上界；故障、消息丢失或长期 TTL 都可能扩大窗口。
若业务要求写后读一致，优先从权威源读取或使用可验证的版本/会话语义，而非仅凭删除缓存。
```

> [!tip]- **工程要点**：缓存必须有明确生命周期与失效责任，但不一定都用 TTL：部分配置/版本化数据可由显式失效管理。穿透、击穿、雪崩应分别处理。Cache-Aside 的“先写数据库再删缓存”能缩小不一致窗口，却不能保证强一致；要根据写后读语义、失败重试与消息丢失设计补偿。

> [!summary] 核心摘要
>
> 缓存是读路径加速与削峰层，不是数据库一致性的替代物。Cache-Aside 读时缓存未命中回源并回填，写时以权威数据库为准并失效缓存；并发、删除失败和复制延迟仍会产生不一致窗口。先定义哪些读可接受旧值，再选 TTL、显式失效、重试、限流与回退策略。
>

# 两种交错：删除不是原子提交

旧值回填反例：R 缓存未命中，从数据库读到 v1；W 提交 v2，删除缓存；R 此后才把 v1 写入缓存。此时删除成功仍留下旧值。另一个窗口是 W 提交后删除失败；事务提交和 Redis 删除跨系统，不能当作一个原子操作。可靠失效可用数据库事务内 outbox 加异步投递、幂等重试与监控对账；消费者延迟和故障恢复仍影响收敛时间，单有 TTL 不构成无条件的严格上界。回填需要完整的版本比较或协调协议，且版本检查与缓存写必须原子化；仅给值附版本但不校验不能防旧值覆盖。删除缓存会移除其中版本，因而不能只比较缓存当前值：必须维护不会被普通删除抹去的版本水位或 tombstone，并与失效和回填原子协调，或采用其他经过验证的协议。

下面只模拟第一种交错，不运行 MySQL 或 Redis：

```python
db, cache = {'v': 1}, {}
read_value = db['v']        # R: miss, read old value
db['v'] = 2                 # W: commit
cache.pop('k', None)        # W: successful invalidation
cache['k'] = read_value     # R: late refill
assert db['v'] == 2 and cache['k'] == 1
print('database=2, cache=1 after successful invalidation')
```

布隆过滤器只有在构建完整、更新及时、与查询一致时，才能把“不存在”用于拒绝；新建数据尚未进入过滤器会造成业务上的假拒绝。空值缓存也要在创建时失效，否则新记录短期不可见。防击穿的锁要用带过期时间的原子获取、唯一 owner token 和原子比较删除；锁过期后旧持有者不能删除新锁，回填还需另行防止旧 owner 覆盖新值。等待要有 deadline、退避及降级，不能无限递归。

# 考察题目

## 1. 动手题

实现 Cache-Aside，安排读线程在写库与删缓存之间交错；写出可观察旧值的时间线。

> [!note]- 验收要点
> 能指出旧值回填或删除失败窗口，配置 TTL/补偿，并保证数据库仍为权威数据。

## 2. 机制追问

Cache-Aside 更新数据库后删除缓存，为什么仍可能读到旧值？

> [!note]- 参考答案
> 并发读可能在删除后才回填旧值，删除失败也会留下旧项；需定义可接受的一致性窗口、TTL 与补偿策略，不能把缓存当强一致数据源。

> 相关：[[02-Redis Cache Patterns (Redis 缓存模式)]]
