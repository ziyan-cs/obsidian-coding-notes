---
study_stage: backlog
review_due:
tags: [language/go, topic/databases, topic/resource-management]
---

> [!abstract] 本篇要点
> `sql.DB` 是并发安全的连接池句柄；service 定义业务事务，repository 负责查询、扫描与数据库错误边界。

# 连接池与调用生命周期

`sql.Open` 通常只建立句柄并初始化池，不保证数据库已可达；启动阶段需要连通性验证时使用 `PingContext`。为池配置最大打开连接、空闲连接、连接寿命与空闲时间时，要结合数据库容量和服务实例数，不能每个实例都占满数据库上限。

一次查询大致经历：等待池中连接、发送 SQL、等待数据库执行、读取结果、归还连接。`QueryContext` 等 API 会传递取消与 deadline，但具体驱动、网络和数据库对正在执行操作的中断能力仍需集成测试；不要仅凭函数名断言每一步都能立即停止。

# 查询与资源释放

```go
rows, err := db.QueryContext(ctx,
    `SELECT id, name FROM user WHERE status = ?`, "active")
if err != nil { return err }
defer rows.Close()

for rows.Next() {
    var id int64
    var name string
    if err := rows.Scan(&id, &name); err != nil { return err }
}
if err := rows.Err(); err != nil { return err }
```

始终参数化查询，参数占位符语法由 driver 决定。多行查询要关闭 rows 并检查迭代后的 `rows.Err()`；单行查询的错误通常在 `Scan` 时出现。数据库的 NULL 与 Go 零值不同，应使用 nullable 类型或在 schema/SQL 中消除歧义。

# 事务围绕业务不变量

```go
func transfer(ctx context.Context, db *sql.DB, from, to int64, amount int64) error {
    tx, err := db.BeginTx(ctx, nil)
    if err != nil { return err }
    defer tx.Rollback()

    // 锁定并校验余额；检查每次写入影响行数。
    // 金额使用最小货币单位或 decimal，不使用 float。
    if err := applyTransfer(ctx, tx, from, to, amount); err != nil {
        return err
    }
    return tx.Commit()
}
```

`defer tx.Rollback()` 用于覆盖提前返回；提交成功后再次回滚不会撤销提交。不能在同一事务中混用 `db` 查询，否则可能拿到另一连接并破坏原子边界。隔离级别、锁和重试策略必须与数据库实际语义配合。

# 错误分类与重试

| 现象 | 先检查 | 处理方向 |
| --- | --- | --- |
| deadline exceeded | 慢 SQL、锁等待、池排队 | 缩小事务、优化查询或容量 |
| deadlock/序列化失败 | 加锁顺序与冲突事务 | 有上限地重试整个事务 |
| 唯一键冲突 | 是否重复业务操作 | 转成业务冲突或返回既有结果 |
| 连接错误 | 数据库与网络状态 | 仅在幂等边界内重试 |

重试单条 SQL 可能破坏业务不变量；若错误使事务失效，应回滚并重跑完整事务。使用业务幂等键和唯一约束处理“提交成功但响应丢失”的不确定结果。

# 测试与观察

repository 单元测试可验证 SQL 参数与错误转换，集成测试应使用与生产一致的数据库类型验证事务、隔离和约束。运行时监控池等待次数、等待时长、使用中/空闲连接、查询延迟与数据库错误分类。

**参考资料：** [Accessing relational databases](https://go.dev/doc/database/) · [Canceling in-progress database operations](https://go.dev/doc/database/cancel-operations)

# 考察题目

## 1. 动手题

写转账事务：扣款与入账任一步失败都回滚；并发重复请求用幂等键测试。

> [!note]- 验收要点
> 余额不变量成立，资源及时关闭；幂等键有唯一约束且结果可查询。

## 2. 机制追问

事务函数中途返回错误时，连接与事务如何处理？

> [!note]- 参考答案
> 确保结果集关闭，事务失败回滚、成功提交，并传播 context；连接池复用连接，不等于事务可跨请求共享。

> 相关：[[01-SQL Definition and Manipulation (SQL 定义与数据操作)]]


# 初学者推演：一次转账到底保护什么

假设 A=100、B=20，转账 30 的不变量是总额仍为 120，且不允许负余额。事务不是自动替你验证这些条件：先校验金额为正、账户不同，再按稳定顺序锁定两行并检查账户存在、余额足够；两次更新和幂等记录一起提交。两笔并发转账若仅先读余额再无条件更新，可能发生丢失更新；应使用适合目标数据库的行锁或带余额条件的原子更新，并检查影响行数。锁顺序能降低死锁风险，不能保证消除死锁。

`Commit` 返回网络错误时不能断言已经回滚：提交结果可能未知。用客户端稳定请求 ID 加唯一约束，在新连接上查询持久化结果；如果必须重试，复用同一 ID，不能生成新 ID。外部支付等副作用不能靠数据库事务自动回滚，需要 outbox 或对方幂等接口。

下面是**内存模型**：演示先验证后一起替换状态，不是数据库事务、并发控制或持久化的实现。保存为 `main.go` 后 `go run main.go`；失败分支的输出也要核对。

```go
package main

import "fmt"

func transfer(a, b *int, amount int) error {
    if a == b || amount <= 0 { return fmt.Errorf("invalid transfer") }
    if *a < amount { return fmt.Errorf("insufficient funds") }
    nextA, nextB := *a-amount, *b+amount
    *a, *b = nextA, nextB
    return nil
}
func main() {
    a, b := 100, 20
    fmt.Println(transfer(&a, &b, 30), a, b)
    fmt.Println(transfer(&a, &b, 100), a, b)
}
```

预期：`<nil> 70 50`，然后 `insufficient funds 70 50`。真实数据库还须测试隔离级别、锁等待、回滚、唯一约束与提交结果未知；本模型不能证明这些行为。

> [!question]- 自测：为什么检查余额后还要加锁或条件更新？
> 两个事务可能同时读到旧余额，各自通过检查；必须通过目标数据库的锁或原子条件更新将竞争纳入约束，并验证受影响行数。

> [!question]- 自测：`sql.Open` 成功是否说明 SQL 可执行？
> 否；它通常不验证可达性，`PingContext` 可检查连接，但也不能证明后续查询权限、表结构和所有业务 SQL 正确。
