---
study_stage: backlog
review_due:
tags: [language/go, topic/caching, topic/databases]
---

> [!abstract] 本篇要点
> 缓存是可丢弃的派生数据；设计必须先确定真相来源，再说明读写路径、失效窗口和回源保护。

# Cache-Aside 读写路径

```text
read:  service -> Redis hit -> return
                  |
                  miss
                  v
              database -> encode + TTL -> Redis -> return

write: validate -> database commit -> invalidate cache -> response
```

读路径中，cache miss 不等于业务不存在。回源后再判断是否缓存空结果。写路径“先提交数据库再删除缓存”仍存在短暂旧值窗口，但不会让缓存成为提交前的真相；删除失败要通过重试、事件补偿或有限 TTL 收敛。

缓存对象应带 schema/version 语义。发布改变字段含义时，可以变更 key 版本或让解码器兼容旧值，避免新代码读取无法解释的旧缓存。

# 三类集中风险

| 风险 | 形成方式 | 常见保护 |
| --- | --- | --- |
| 穿透 | 大量不存在 key 每次回源 | 参数校验、短 TTL 空值、Bloom filter |
| 击穿 | 单个热点 key 同时过期 | singleflight/互斥回源、逻辑过期 |
| 雪崩 | 大量 key 同时过期或 Redis 故障 | TTL 抖动、限流、降级、容量与故障演练 |

标准 Bloom filter 在**所有当前有效 key 都已插入、没有错误删除且过滤器状态未丢失**的前提下，不产生 false negative，但允许 false positive。若数据库新增 key 没同步写入过滤器，仍可能误判不存在；它只能作回源前的辅助判断，不能成为唯一真相。缓存空值会占空间并改变“未找到”的表示，TTL 应较短且要防止恶意高基数 key。

singleflight 只合并同一进程内同 key 的并发回源；多实例仍可能同时访问数据库。分布式锁也不是免费解法，要设计租约、持有者崩溃与超时后的行为。

# 超时、连接与降级

Redis 调用要设置比请求总预算更短的 timeout，并限制连接池。池等待升高可能意味着 Redis 变慢、并发过高或连接泄漏。Redis 故障时的选择取决于数据语义：

- 非关键展示数据可绕过缓存回源，但必须限制回源并发，防止拖垮数据库。
- 可接受旧值的场景可服务 stale 数据，并明确最长陈旧时间。
- 库存、余额、权限等正确性敏感数据不能把缓存值当最终依据。
- 熔断与降级要有恢复探测，不能永久停留在故障模式。

# 一致性窗口与观测

TTL、容量、timeout 和热点阈值都由新鲜度目标与测量决定，不是固定常数。至少监控 hit ratio、miss 回源量、命令延迟、timeout、池等待、key 数量、内存淘汰和热点 key。

> [!info]- 关联
> - 可靠补偿：[03-Messaging and Idempotency (消息与幂等)](<./03-Messaging and Idempotency (消息与幂等).md>)

# 考察题目

## 1. 动手题

实现 Cache-Aside 读写，注入删除缓存失败和缓存不可用，测数据库回源量。

> [!note]- 验收要点
> 定义旧值可见窗口、TTL 与降级；失败时不能无界回源压垮数据库。

## 2. 机制追问

数据库写入成功但删除缓存失败，会出现什么？

> [!note]- 参考答案
> 旧缓存可能继续被读到；需要说明一致性窗口、TTL、重试或补偿，且回源路径要有容量保护。缓存不能代替数据库的正确性来源。

> 相关：[[13-MySQL and Redis Caching (MySQL 与 Redis 缓存)]] · [[01-Redis Data Structures (Redis 数据结构)]]


# 初学者推演：删除成功也可能重新出现旧值

时间线：读请求 R 缓存 miss，从数据库读到 v1；写请求 W 提交 v2 并删除缓存；R 随后把先前读到的 v1 写入缓存。此时删除明明成功，后续读仍可能看到 v1，直到过期或再次失效。因此「先更新库再删缓存」不是强一致协议，TTL 只能在正常过期、且没有旧值被再次写入等约束下限制单次写入的存活时间；延迟双删也不是普遍严格保证。需要更强语义时，考虑版本号配合原子条件写入、可靠失效事件、读主库或针对具体系统设计一致性协议，并测试所有故障窗口。

下面的可运行模型故意重现该竞态（不连接 Redis/数据库，不涉及真实并发），保存为 `main.go` 运行：

```go
package main

import "fmt"

func main() {
    db, cache := "v1", ""
    snapshot := db // R miss 后读取数据库
    db = "v2"      // W 提交并删除缓存
    cache = ""
    cache = snapshot // R 晚到的旧值回填
    fmt.Println("db:", db, "cache:", cache)
    if cache != db { fmt.Println("stale: true") }
}
```

预期输出 `db: v2 cache: v1` 和 `stale: true`。这是一条可能的交错，不代表所有读写都会陈旧，也不能实测 TTL、锁和回源并发。

缓存命中率需约定分母：例如命中数 /（命中数 + miss 数）；Redis 超时应单独统计，不能统统当作普通 miss，否则会掩盖故障。缓存空结果时区分「未缓存」与「已缓存不存在」，新增记录也必须触发失效，否则短 TTL 内会错误返回不存在。

> [!question]- 自测：本进程的 singleflight 能否保证全服务只有一次回源？
> 不能，它通常只合并本进程同 key 的同时调用；多个实例仍可能各回源一次，且需要限制整体回源容量。

> [!question]- 自测：缓存删除失败后仅凭 TTL 能保证严格实时一致吗？
> 不能；旧值可能在过期前被读到，延迟回填还可能重新写入旧值。需要依据新鲜度要求设计补偿与并发控制。
