---
study_stage: backlog
review_due:
tags: [language/go, topic/consistency, topic/distributed-systems, topic/messaging]
---

> [!abstract] 本篇要点
> 至少一次投递下，重复、延迟和局部乱序都是正常输入；正确性来自业务幂等、事务边界与可恢复处理。

# 从故障窗口理解投递

producer 可能“数据库提交成功、消息发送失败”，consumer 可能“业务提交成功、ack 前崩溃”。网络只能让调用方不知道结果，无法保证远端一定没执行。因此常见 broker 的可靠模式是至少一次，而不是端到端恰好一次。

```text
producer transaction
  business row + outbox event
              |
              v
publisher retries -> broker -> consumer
                                |
                       idempotency + business update
                       in one local transaction
                                |
                               ack
```

Outbox 将业务状态与待发送事件写入同一数据库事务，再由发布器反复投递未发送事件。它缩小双写漏洞，但仍要处理重复发布、表增长、轮询延迟和发布状态竞争。

# 消费者幂等

稳定的 message ID 适合去重，业务唯一键适合约束“同一业务只能发生一次”。幂等记录与业务变更必须在同一本地事务中提交：

```text
BEGIN transaction
  INSERT message_id into a table with UNIQUE(message_id)
  if duplicate-key: skip business mutation, then acknowledge according to contract
  else: apply business mutation in this same transaction
COMMIT transaction
```

这是事务步骤，不是可直接执行的 SQL。MySQL、PostgreSQL 与 SQLite 的冲突语法和返回语义不同；实现时用当前数据库的唯一约束与驱动错误分类验证“只让首次消息改变业务状态”，不要直接照搬另一种方言的 `ON CONFLICT`。

仅在内存 set 中去重，进程重启后会失效；先写幂等表、再单独改业务，仍存在中间崩溃窗口。对于支付、库存等状态机，还要验证当前状态是否允许转换，不能只依靠 message ID。

# 重试、死信与毒消息

错误应分为：

- 瞬态：网络失败、短暂限流，可退避重试。
- 永久：schema 不兼容、业务校验失败，不应无限重试。
- 未知：先保留上下文与原始消息引用，人工或隔离流程判断。

重试必须有次数或时间预算、指数退避与随机抖动。超过预算后进入死信或隔离队列；死信不是终点，必须有查看、修复、重放和审计流程。重放仍要经过同一幂等边界。

# 顺序与并发

全局有序代价很高，通常只要求同一业务键有序。选择订单 ID、用户 ID 等 partition key 可让相关事件落入同一分区，但热点键会造成倾斜。即使 broker 保序，重试与多个消费者仍可能让业务观察到旧事件，因此事件中可携带版本号，并由状态机拒绝倒退。

ack 时机决定语义：处理前 ack 可能丢失；提交后 ack 可能重复。通常选择后者，再用幂等抵抗重复。

# 运行与验证

至少监控生产失败、发布延迟、consumer lag、处理延迟、重试、死信、重复命中与每个分区的积压。部署前主动验证：

1. producer 在写库后、发消息前崩溃，事件能否恢复发布。
2. consumer 提交后、ack 前崩溃，重复消息是否安全。
3. 下游持续失败时，重试是否形成风暴。
4. 旧版本事件晚到时，状态是否会倒退。
5. 死信修复后能否受控重放。

# 考察题目

## 1. 动手题

写消费者模拟“写库成功、确认前崩溃”，重投相同消息两次；检查最终业务记录数。

> [!note]- 验收要点
> 按消息或业务键去重，副作用与处理记录原子协调，最终只产生一次业务效果。

## 2. 机制追问

消息消费者处理成功后确认前崩溃，重投时怎样避免重复副作用？

> [!note]- 参考答案
> 投递通常可能重复；用业务幂等键或数据库唯一约束把副作用与处理记录原子化，确认发生在成功持久化之后，并处理结果未知。

> 相关：[[02-Kafka Delivery and Idempotency (Kafka 投递与幂等)]]


# 初学者推演：为什么提交后才确认

订单事件 `evt-42` 首次到达时，本地事务插入去重记录并更新订单，然后提交；若提交后、ack 前进程崩溃，broker 可以重投。重投时先在事务里检查唯一键，识别已处理后不再改变订单，结束事务后再确认。若在提交前崩溃，事务回滚，重投才应重新执行。若数据库方言在唯一冲突后使事务进入失败状态（如 PostgreSQL），不能直接在失败事务中继续提交；应采用该数据库支持的冲突处理语法或回滚后另行处理。

下面的模型模拟确认前崩溃与重投，另模拟处理失败后重试。它仅演示顺序，不是持久化、真实事务、broker 或并发安全实现；保存为 `main.go` 运行：

```go
package main

import (
    "errors"
    "fmt"
)

type store struct { seen map[string]bool; effects int }
func (s *store) handle(id string, fail bool) error {
    if s.seen[id] { return nil }
    if fail { return errors.New("temporary failure") } // 提交前失败，无变更
    s.seen[id] = true // 此两步在真实系统必须同事务
    s.effects++
    return nil
}
func main() {
    s := store{seen: map[string]bool{}}
    fmt.Println("first:", s.handle("evt-42", false), s.effects)
    // 假设此处崩溃，确认未到达；重投同一 ID。
    fmt.Println("redelivery:", s.handle("evt-42", false), s.effects)
    fmt.Println("failure:", s.handle("evt-43", true), s.effects)
    fmt.Println("retry:", s.handle("evt-43", false), s.effects)
}
```

预期依次为 `first: <nil> 1`、`redelivery: <nil> 1`、`failure: temporary failure 1`、`retry: <nil> 2`。真实服务须验证事务、并发竞争、进程重启和确认机制；内存 map 无法做到持久去重。

去重记录应至少覆盖可能的重投与人工重放期限；过早清理后老消息再次到达可能重复执行。不同消息 ID 也可能表示同一业务操作，所以关键业务还须有业务唯一键。发送邮件或调用支付网关不在本地数据库事务内，要让对方支持稳定幂等键或设计可恢复的状态机，不能仅靠本地去重记录宣称外部副作用恰好一次。

> [!question]- 自测：outbox 发布成功后、标记已发送前崩溃，会怎样？
> 发布器恢复后可能再次发布；消费者仍需幂等，不能将 outbox 理解为消除重复。

> [!question]- 自测：收到乱序事件时只靠消息 ID 去重够吗？
> 不够，不同 ID 都可能有效但版本顺序错误；需要业务状态机、版本检查或其他明确的顺序策略。
