---
study_stage: backlog
review_due:
tags: [topic/databases, topic/resource-management]
---

> [!abstract] 本篇要点
> 连接池复用昂贵的数据库连接，但必须限制并发、验证失效连接并在故障时及时释放资源。

# MySQL C API 基础

**本节要点：** MySQL C API 连接池实现、连接复用与并发控制、连接池参数调优

```c
#include <mysql/mysql.h>

// 初始化 MySQL 连接
MYSQL *conn = mysql_init(NULL);

// 连接数据库
mysql_real_connect(conn, host, user, pass, db, port, NULL, 0);

// 执行 SQL
mysql_query(conn, "SELECT * FROM user");

// 获取结果
MYSQL_RES *result = mysql_store_result(conn);
MYSQL_ROW row;
while ((row = mysql_fetch_row(result))) {
    // 处理行数据
}
mysql_free_result(result);  // SELECT 成功且 result 非 NULL 时；调用方还须检查各步错误

// 关闭连接
mysql_close(conn);
```

# 连接池核心设计

以下 C 代码是结构示意而非完整可运行池；须检查所有 API 返回值、边界和资源释放，禁止将示意代码直接投入生产。

数据库连接池的核心与通用网络连接池类似，但增加了 MySQL 特有的检查机制：

```c
typedef struct db_connection {
    MYSQL *mysql;           // MySQL 连接句柄
    time_t last_used;       // 最后使用时间
    int is_alive;           // 连接是否有效
    int transaction_open;   // 是否有未提交的事务
    char db[64];            // 当前数据库
} db_connection;

typedef struct db_connection_pool {
    db_connection *connections;
    int max_size;           // 最大连接数
    int min_size;           // 最小空闲连接数
    int current_size;       // 当前连接数
    int idle_count;         // 空闲连接数

    // 连接配置（用于新建连接）
    char host[256];
    int port;
    char user[64];
    char pass[64];
    char db[64];

    pthread_mutex_t mutex;
    pthread_cond_t cond;
} db_connection_pool;
```

# 连接有效性检查

MySQL 连接可能因为网络超时、服务器重启等原因断开。可根据空闲时长或策略在借出前检查；ping 成功也不能保证后续查询成功：

```c
// MySQL 自带的 ping 命令
int db_conn_alive(db_connection *conn) {
    // 不要依赖隐式自动重连：重连可能丢失会话状态、事务和临时对象。
    if (mysql_ping(conn->mysql) != 0) {
        // 连接真的断了
        return 0;
    }
    return 1;
}

// 或者在获取连接时执行一个轻量查询
int db_conn_validate(db_connection *conn) {
    if (mysql_query(conn->mysql, "SELECT 1") != 0) {
        // 查询失败后不能把 ping 成功当成查询成功；丢弃或按错误分类处理。
        return 0;
    }
    MYSQL_RES *result = mysql_store_result(conn->mysql);
    if (result == NULL) return 0;  // SELECT 1 应有结果；失败则丢弃连接
    mysql_free_result(result);     // 消费并释放结果，才能继续使用该连接
    return 1;
}
```

# MySQL 连接池的关键参数

```c
// 连接池初始化
db_connection_pool *pool_create(const char *host, int port,
                                 const char *user, const char *pass,
                                 const char *db, int min, int max) {
    db_connection_pool *pool = calloc(1, sizeof(db_connection_pool));
    strcpy(pool->host, host);
    pool->port = port;
    strcpy(pool->user, user);
    strcpy(pool->pass, pass);
    strcpy(pool->db, db);
    pool->min_size = min;
    pool->max_size = max;
    pool->connections = calloc(max, sizeof(db_connection));

    pthread_mutex_init(&pool->mutex, NULL);
    pthread_cond_init(&pool->cond, NULL);

    // 预先创建 min_size 个连接
    for (int i = 0; i < min; i++) {
        db_connection *conn = &pool->connections[pool->current_size++];
        conn->mysql = create_mysql_connection(pool);
        conn->is_alive = (conn->mysql != NULL);  // 失败时应回滚计数并清理，示意代码未实现
        pool->idle_count++;
    }
    return pool;
}
```

**连接池参数最佳实践：**

```ini
initial_size = 5       # 初始连接数：预热启动
min_idle = 5           # 最小空闲：保证突发流量
max_active = 20-50     # 最大活跃连接数：根据 CPU 和数据库规格调整
max_wait = 30ms        # 获取连接最大等待时间
timeout = 30s          # 连接超时时间（MySQL wait_timeout 默认 8h）
```

# MySQL Server 端配置

```ini
max_connections = 500           # 最大连接数（默认 151）
wait_timeout = 300              # 空闲连接超时（秒，建议 300-600）
interactive_timeout = 300       # 交互式连接超时
thread_cache_size = 64          # 线程缓存

```

## 多线程安全的边界

教学原型至少要把“空闲、借出、损坏、关闭”表示为明确状态，并用条件变量的谓词循环等待。不能在唤醒后递归调用获取函数：虚假唤醒和持续竞争会增长调用栈，也会重置或模糊原本的超时预算。创建连接等慢操作还应避免长期占用全局互斥锁。

连接对象必须包含可验证的所有权信息；若代码使用 `in_use`，结构体中就必须有对应成员，并保证它只在锁保护下改变。更稳妥的 C++ 接口会返回 RAII lease，在析构时归还或销毁连接，防止调用方忘记释放。
> [!tip]- **工程要点**：池大小、等待时间、`wait_timeout` 与服务端 `max_connections` 都必须按数据库容量和应用并发压测决定。归还连接前必须回滚未完成事务、清理会话状态；断线后显式重建连接，不依赖隐式自动重连。优先选维护活跃、与当前客户端库兼容的实现，而不是只因名称推荐某个连接池。

> [!summary] 核心摘要
>
> **连接池为什么不能只调大？** 每个连接都消耗数据库端内存、线程/调度与锁竞争预算；池过大可能让数据库更慢。先设上限和超时，归还时清理事务状态，断线后显式建新，并用指标验证排队与数据库负载。
>
>

**参考资料：** 下一步：[11-Replication (复制)](<./11-Replication (复制).md>)
## 连接池管理的是稀缺状态

数据库连接不是一个普通指针。它包含认证会话、事务状态、隔离级别、临时表、会话变量与服务端资源。连接池的职责是控制这些有状态资源的生命周期，而不仅是避免重复 `connect()`。

```text
creating -> idle -> borrowed -> validating/resetting -> idle
                    |                 |
                    +---- broken -----+-> closing -> closed
```

一次借还协议至少应定义：

- 借用等待的 deadline 与取消信号；
- 池关闭时等待者如何被唤醒；
- 连接断开或协议错误后是否直接销毁；
- 归还前如何回滚未提交事务、恢复 autocommit 与会话变量；
- 最大存活时间、空闲时间和服务端超时如何协调；
- 谁拥有连接句柄，如何防止重复归还和借出后继续使用。

生产代码优先使用经过并发和故障验证的驱动/连接池。手写版本适合学习状态机，但不能只在 happy path 下证明正确。

## 并发设计要点

等待者应通过条件变量或信号量循环检查谓词，并携带绝对 deadline。不要在超时唤醒后递归调用 `get_connection()`：高竞争下会增长调用栈，而且让超时预算难以维持。

```cpp
std::unique_lock lock(mu_);
if (!available_.wait_until(lock, deadline, [&] {
        return closing_ || !idle_.empty();
    })) {
    return timeout_error;
}
if (closing_) return pool_closed_error;
auto conn = take_idle_connection();
```

健康检查也要分层：

- 借出前每次 `ping` 能发现部分断链，但会给每个请求增加往返。
- 空闲连接可由后台任务抽样验证。
- 真正执行 SQL 时仍可能失败，调用者必须处理连接级错误与事务结果不确定性。

因此健康检查不能消除错误处理，只能改变发现故障的时机。

## 容量不是越大越好

连接池上限受数据库可承受并发、应用实例数和请求预算共同约束。若有 `N` 个应用实例，每个实例池上限为 `P`，理论连接需求约为 `N × P`，还要给运维、迁移和故障切换预留余量。过大的池会把应用排队转移为数据库争用，使延迟更差。

从负载测试中观察：

- active、idle、creating 连接数；
- 获取等待时间分位数和超时次数；
- 连接创建、验证与销毁次数；
- 查询延迟与事务时长；
- 数据库 CPU、锁等待、线程/会话上限。

池等待时间显著增长时，要区分连接上限过小、查询变慢、事务泄漏和数据库容量不足，不能直接调大池。

## 故障验证

至少注入以下场景：数据库重启、网络半开、认证轮换、事务中断、池关闭时仍有借出连接、等待超时与连接泄漏。测试不仅断言返回错误，还要验证无死锁、无重复归还、事务不会串到下一个请求，指标能解释故障。

## 参考资料

- [MySQL C API](https://dev.mysql.com/doc/c-api/8.4/en/)
- [MySQL 8.4 Reference Manual: Server System Variables](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html)

# 一次借还如何隔离请求

请求 A 借到连接后开启事务、修改会话变量；即使 A 抛错，归还路径也必须尝试回滚并重置会话。重置失败的连接销毁而非交给 B，避免 B 看见 A 的事务或配置。重置能力依驱动版本而异；临时表、用户变量、预处理语句等也属于会话状态。建连失败不能增加可用连接计数。网络超时后提交是否成功可能未知，不能未经业务幂等设计就重试整个事务。

下面仅模拟池上限、等待超时和异常归还，不连接 MySQL，不验证真实驱动重置或线程安全：

```python
from contextlib import contextmanager
from queue import Queue, Empty
pool = Queue(maxsize=1)
pool.put('connection-1')
@contextmanager
def lease():
    try:
        conn = pool.get(timeout=0.01)
    except Empty:
        raise TimeoutError('pool exhausted')
    try:
        yield conn
    finally:
        pool.put(conn)  # 模拟归还；真实连接须先回滚、重置或销毁
try:
    with lease():
        try:
            with lease():
                pass
        except TimeoutError:
            print('second borrower timed out')
        raise ValueError('request failed')
except ValueError:
    pass
assert pool.qsize() == 1
print('lease returned after error')
```

# 考察题目

## 1. 动手题

设置很小的连接池并并发发请求，观察等待/超时；故意漏 close，再修复。

> [!note]- 验收要点
> 连接能归还池，等待有上限；报告池大小、数据库连接数与错误语义。

## 2. 机制追问

连接池开得越大，吞吐就越高吗？

> [!note]- 参考答案
> 不一定。过多连接会增加数据库并发争用和内存成本；按请求并发、查询时间与数据库容量设上限，并测试等待、超时和连接泄漏。
