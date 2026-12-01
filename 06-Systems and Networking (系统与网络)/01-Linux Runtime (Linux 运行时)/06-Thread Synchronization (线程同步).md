---
study_stage: backlog
review_due:
tags: [topic/concurrency, topic/systems]
---

> [!abstract] 本篇要点
> 用互斥锁、条件变量和信号量建立同步关系，并识别死锁条件。

# Mutex and Condition Variable (互斥锁与条件变量)

**本节要点：** pthread_mutex 互斥锁、pthread_cond 条件变量、生产者-消费者模型

## 互斥锁（Mutex）

保护临界区，防止多线程同时访问共享资源：

```c
pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;

// 或动态初始化
pthread_mutex_t mutex;
pthread_mutex_init(&mutex, NULL);

// 使用
pthread_mutex_lock(&mutex);
// --- 临界区 ---
shared_counter++;
// --- 临界区结束 ---
pthread_mutex_unlock(&mutex);

pthread_mutex_destroy(&mutex);
```

**trylock（非阻塞）：**

```c
if (pthread_mutex_trylock(&mutex) == 0) {
    // 加锁成功
    pthread_mutex_unlock(&mutex);
} else {
    // 检查返回码：EBUSY 表示占用，其他错误不可一概忽略
}
```

**C++11 RAII 方式（推荐）：**

```cpp
#include <mutex>
std::mutex mtx;

void func() {
    std::lock_guard<std::mutex> lock(mtx);  // 构造时加锁，析构时自动解锁
    shared_counter++;
}   // 离开作用域自动解锁，异常安全
```

## 条件变量（Condition Variable）

用于线程间的**等待/通知**机制，解决"等待某个条件成立"的问题：

```c
pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t  cond  = PTHREAD_COND_INITIALIZER;
int ready = 0;

// 消费者线程：等待条件
void *consumer(void *arg) {
    pthread_mutex_lock(&mutex);
    while (!ready) {                          // 必须用 while，防止虚假唤醒
        pthread_cond_wait(&cond, &mutex);    // 原子地：释放锁 + 进入等待
    }                                        // 被唤醒后重新持有锁
    // 处理数据...
    pthread_mutex_unlock(&mutex);
    return NULL;
}

// 生产者线程：发出通知
void *producer(void *arg) {
    pthread_mutex_lock(&mutex);
    ready = 1;
    pthread_cond_signal(&cond);              // 唤醒一个等待者
    // pthread_cond_broadcast(&cond);        // 唤醒所有等待者
    pthread_mutex_unlock(&mutex);
    return NULL;
}
```

### 为什么 while 而不是 if？

**虚假唤醒与竞争唤醒**：线程可能在没有收到 signal 的情况下醒来；即使收到通知，其他线程也可能先拿锁并改变条件。用 `while` 在持锁状态重新检查 predicate，确保条件真的满足。

### pthread_cond_wait 的原子性

`pthread_cond_wait` 涉及以下步骤；相对于其他线程获取同一 mutex 后发通知，只有释放锁与进入等待构成原子交接：

1. 释放 mutex
2. 进入睡眠等待
3. 被唤醒后重新持有 mutex

## 读写锁（rwlock）

允许多个读者并发，写者独占：

```c
pthread_rwlock_t rwlock = PTHREAD_RWLOCK_INITIALIZER;

// 读（可并发）
pthread_rwlock_rdlock(&rwlock);
// 读操作...
pthread_rwlock_unlock(&rwlock);

// 写（独占）
pthread_rwlock_wrlock(&rwlock);
// 写操作...
pthread_rwlock_unlock(&rwlock);
```

适合：**读多写少**的场景（如配置、缓存）。写多时写者频繁等待，反而不如 mutex。

> [!summary] 核心摘要
>
> mutex 保护共享不变量；condition variable 不保存条件本身，只负责等待/通知，所以必须配合受同一 mutex 保护的 predicate，并在 `while` 中等待。通知不是“事件不会丢”的保证，正确性来自“修改 predicate 与检查 predicate 都在锁下”。

# Deadlock Causes and Prevention (死锁原因与预防)

**本节要点：** 死锁四个必要条件（Coffman 条件）、锁顺序约定预防、死锁检测与恢复

## 死锁的四个必要条件（Coffman 条件）

同时满足以下四个条件才会发生死锁：

|条件|含义|
|---|---|
|互斥（Mutual Exclusion）|资源一次只能被一个线程持有|
|占有并等待（Hold and Wait）|线程持有资源的同时等待其他资源|
|不可剥夺（No Preemption）|资源只能由持有者主动释放|
|循环等待（Circular Wait）|线程之间形成资源等待的环|

**破坏任意一个条件即可预防死锁。**

## 经典死锁场景

```c
// 线程 A                    // 线程 B
lock(mutex1);                lock(mutex2);
lock(mutex2);  ←─等待─→     lock(mutex1);
// 循环等待，死锁！
```

## 预防策略

### 策略一：固定加锁顺序（破坏循环等待）

所有线程按相同顺序申请锁：

```c
// 统一规定：先锁 mutex1，再锁 mutex2
// 线程 A 和 B 都遵守这个顺序 → 不会形成环
```

### 策略二：一次性申请所有锁（破坏占有并等待）

```cpp
// C++17 std::scoped_lock（自动避免死锁顺序问题）
std::mutex m1, m2;
std::scoped_lock lock(m1, m2);   // 使用避免死锁的多锁获取算法
```

`std::scoped_lock`（多锁构造）使用避免死锁的获取算法；它不表示“硬件原子地同时拿到所有锁”，而是保证调用按标准语义避免相互等待。

### 策略三：使用 trylock + 退避（主动放弃，破坏占有并等待）

```c
while (true) {
    pthread_mutex_lock(&mutex1);
    if (pthread_mutex_trylock(&mutex2) == 0) {
        break;       // 成功拿到两个锁
    }
    pthread_mutex_unlock(&mutex1);   // 拿不到就放弃，重试
    /* 有界退避后重试；仍可能活锁或饥饿，需设截止时间 */
}
```

### 策略四：锁层次（Lock Hierarchy）

给每个锁分配层级编号，只允许从高层级向低层级申请锁，不允许反向申请。

## 检测死锁

```bash
thread apply all bt

valgrind --tool=helgrind ./myapp
```

# Threads and Processes (线程与进程)

**本节要点：** 线程 vs 进程的创建/切换/通信开销、Linux clone 系统调用、共享资源差异

## 共享与隔离

| 维度 | 进程 | 同一进程内的线程 |
| --- | --- | --- |
| 虚拟地址空间 | 通常各自独立，可借共享映射通信 | 共享地址空间与大部分进程资源 |
| 私有执行状态 | 有自己的线程集合与地址空间 | 各自有栈、寄存器、线程本地存储 |
| 故障隔离 | 一个进程崩溃通常不直接终止另一进程 | 一个线程触发未处理致命信号可能终止整个进程 |
| 协调成本 | 需明确 IPC、序列化或共享内存同步 | 共享数据方便，但数据竞争与锁顺序成为主要风险 |

`fork()` 复制进程描述状态并通常以写时复制处理内存页；`pthread_create()` 创建同进程的新执行流。两者的耗时随页表规模、运行库、内核、CPU、资源限制和负载变化，不能背“100 μs 对 10 μs”或“协程切换 100 ns”的固定表。协程是否切到另一个 OS 线程以及其调度成本，也取决于语言运行时。

## 上下文切换为何有代价

切换需要保存/恢复执行状态并让调度器选择下一任务；跨地址空间时还要改变内存映射上下文。缓存/TLB 扰动可能增加成本，但现代处理器和内核可用 ASID/PCID 等机制保留部分 TLB 条目，**不是每次进程切换都刷空整个 TLB**。文件描述符表也不是在每次切换时复制；它是任务关联的内核状态。

要比较真实开销，在同一机器上控制线程数、进程地址空间规模、亲和性与负载，再用 `perf stat`、调度跟踪或基准实验测量；不要从语言名直接推导吞吐。

# Semaphores (信号量)

**本节要点：** POSIX 与 System V 信号量 API、二值/计数信号量、PV 操作与生产者-消费者同步

## 信号量的本质

信号量是一个非负整数计数器，支持两个原子操作：

- **P 操作（wait/down）**：仅当计数大于 0 时原子地减 1；否则等待
- **V 操作（signal/up/post）**：计数器加 1，唤醒等待者

**二值信号量（0/1）** 可用于互斥，但没有 mutex 的所有者语义与优先级等特性；**计数信号量** 更自然地表达可用资源数量。

# POSIX 信号量（推荐）

```c
#include <semaphore.h>

// 无名信号量（线程间）
sem_t sem;
sem_init(&sem, 0, 1);      // 参数：信号量, pshared(0=线程间), 初始值

sem_wait(&sem);            // P 操作（阻塞直到 > 0，然后减 1）
// --- 临界区 ---
sem_post(&sem);            // V 操作（加 1，唤醒等待者）

sem_destroy(&sem);

// 有名信号量（进程间）
sem_t *sem = sem_open("/mysem", O_CREAT, 0666, 1);
sem_wait(sem);
sem_post(sem);
sem_close(sem);
sem_unlink("/mysem");       // 删除
```

## 用信号量实现生产者-消费者

```c
sem_t empty;   // 空槽数量（初始 = 缓冲区大小）
sem_t full;    // 已填槽数量（初始 = 0）
pthread_mutex_t mutex;

// 生产者
sem_wait(&empty);           // 等待有空槽
pthread_mutex_lock(&mutex);
// 放入数据...
pthread_mutex_unlock(&mutex);
sem_post(&full);            // 通知消费者

// 消费者
sem_wait(&full);            // 等待有数据
pthread_mutex_lock(&mutex);
// 取出数据...
pthread_mutex_unlock(&mutex);
sem_post(&empty);           // 通知生产者
```

## 信号量 vs 互斥锁 vs 条件变量

| |互斥锁|条件变量|信号量|
|---|---|---|---|
|核心用途|互斥访问临界区|等待某个条件|控制资源数量|
|是否有值|无（只有锁定/解锁）|无|有（非负整数）|
|跨进程|需特殊配置|需特殊配置|POSIX 有名信号量支持|
|锁的所有者|只有加锁者能解锁|—|任何线程可 post|

# 考察题目

## 1. 动手题

实现有界队列，运行 2 生产者 3 消费者；在关闭时同时唤醒等待者。

> [!note]- 验收要点
> 每项恰好处理一次，等待循环检查谓词，关闭后所有线程可 join。

## 2. 机制追问

共享队列的消费者在条件变量上醒来却发现队列为空，属于错误吗？

> [!note]- 参考答案
> 可能是虚假唤醒或其他消费者先取走；等待必须循环检查受同一锁保护的谓词，并定义停止条件以避免永久等待。

# 可运行实验：条件变量保护谓词

消费者在同一把锁下检查 `ready`；`pthread_cond_wait` 相对于另一线程获取该锁并通知，原子释放锁并进入等待，返回时重新取得锁。重新加锁不属于“释放并等待”的原子步骤。信号不储存令牌：如果通知早于等待，已设定的谓词使消费者无需等待。

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
static pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t c = PTHREAD_COND_INITIALIZER;
static int ready, value;
static void check(int e) { if (e) { fprintf(stderr, "pthread: %s\n", strerror(e)); exit(1); } }
static void *consumer(void *unused) {
    (void)unused;
    check(pthread_mutex_lock(&m));
    while (!ready) check(pthread_cond_wait(&c, &m));
    printf("value=%d\n", value);
    check(pthread_mutex_unlock(&m));
    return NULL;
}
int main(int argc, char **argv) {
    (void)argv;
    if (argc > 1) { puts("notification alone is not a predicate"); return 2; }
    pthread_t t;
    check(pthread_create(&t, NULL, consumer, NULL));
    check(pthread_mutex_lock(&m));
    value = 42; ready = 1;
    check(pthread_cond_signal(&c));
    check(pthread_mutex_unlock(&m));
    check(pthread_join(t, NULL));
    check(pthread_cond_destroy(&c)); check(pthread_mutex_destroy(&m));
    return 0;
}
```

`cc -std=c11 -Wall -Wextra -pthread demo.c -o demo && ./demo` 输出 `value=42`；`./demo bad` 输出警告并以 2 退出，展示“只通知而无谓词”的设计被拒绝，而非模拟某个确定的线程调度。实际关闭协议应将 `closed` 纳入同锁谓词并 broadcast；唤醒后仍检查队列及关闭状态。

> [!question]- 自测：信号量与条件变量怎么选？
> 信号量保存可累积的许可数；条件变量不保存通知，适合等待锁保护的复杂谓词。`sem_wait` 可被信号打断返回 `EINTR`，调用者按关闭策略决定重试；`sem_post` 也须检查失败（如溢出）。
