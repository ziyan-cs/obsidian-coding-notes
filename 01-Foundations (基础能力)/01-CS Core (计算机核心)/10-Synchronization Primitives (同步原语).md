---
study_stage: backlog
review_due:
tags: [topic/concurrency, topic/systems]
---

# 同步原语

并发错误往往不是"忘了加锁"，而是没说清要保护什么关系。本篇从共享不变量与 happens-before 出发，说明互斥锁、条件变量、原子操作和信号量的边界，并给出可运行的验证方法。

## 先看它接在哪

- 前置：[存储层级与输入输出](<./04-Memory Hierarchy and IO (存储层级与输入输出).md>)（缓存与重排序是内存序问题的来源）、[进程与线程](<./06-Processes and Threads (进程与线程).md>)（线程共享地址空间，才有数据竞争）。
- 后续：[死锁分析与恢复](<./11-Deadlock Analysis and Recovery (死锁分析与恢复).md>)（多锁顺序与等待图）、[性能与系统思维](<./12-Performance and System Thinking (性能与系统思维).md>)（争用与可扩展性）。

## 不变量先行

同步的目标不是让线程变慢，而是让共享状态在任意可观察时刻满足不变量。有界队列的不变量是 `0 <= size <= capacity`，元素、头尾指针和大小必须一起更新；否则别的线程会看到"计数已加、元素未入队"的半完成状态。

C++ 的定义很硬：两个线程访问同一内存位置，至少一个是写、至少一个不是原子操作，且没有 happens-before 关系，就是 data race；**存在 data race 的程序行为未定义（UB）**。编译器可以假设没有数据竞争，从而优化掉看似合理的循环。

`volatile` 只约束访问不能被省略，不建立线程间顺序，也不提供原子性。用普通 `bool` 实现 Peterson 算法在 C++ 里同样不成立；理论模型必须落到原子对象和明确内存序上。

## happens-before 是正确性的货币

happens-before 是语言级关系：若 A happens-before B，则 A 的写对 B 可见且顺序受约束。建立方式只有几类：

- 同一线程内的语句按 sequenced-before 排列；
- 对同一 mutex，unlock 同步于随后成功的 lock；
- release 写与读到该值的 acquire 读之间建立同步；
- 线程创建先于新线程执行，线程结束先于 `join` 返回。

原子只保证"这一个原子对象"不被撕裂并遵守所选内存序，不会把一组字段变成事务。要让 `balance` 与 `version` 一起变化，仍需锁，或把两者编码进一个原子值并证明协议。

## 互斥锁：把复合状态关进临界区

```cpp
// 片段：Account 的字段定义略
std::mutex mu;
Account account;

void deposit(int amount) {
    std::lock_guard<std::mutex> lock(mu);
    account.balance += amount;
    ++account.version;
}
```

锁粒度必须覆盖完整不变量：只保护 `balance` 不保护 `version`，读方会看到不匹配。mutex 有所有权语义，加锁者负责解锁；异常路径靠 `lock_guard`、`unique_lock`、`scoped_lock` 自动释放，手写 `lock/unlock` 在提前 return 或抛异常时最容易漏。

`std::mutex` 的实现由库决定：Linux 常见实现先用户态抢锁，失败后 futex 睡眠。

## 自旋还是睡眠

自旋等待时持续占用 CPU，适合临界区只有几十条指令、线程不可挂起（如内核路径）且竞争可控的场景。mutex 让等待者阻塞，适合等待可能较长、临界区可能含系统调用的场景。业务代码默认用 mutex；只有 profiling 证明竞争是瓶颈且临界区足够短，才考虑自旋。

```cpp
class SpinLock {
public:
    void lock() {
        while (flag_.test_and_set(std::memory_order_acquire)) {
            // 片段：真实实现会加 pause/yield，避免过度争抢总线
        }
    }
    void unlock() { flag_.clear(std::memory_order_release); }
private:
    std::atomic_flag flag_ = ATOMIC_FLAG_INIT;
};
```

自旋锁不公平，持有者被抢占时其他线程空转，单核上尤其浪费。持锁做阻塞 I/O 会放大争用和尾延迟。

## 条件变量等待的是谓词

条件变量不保存通知计数，通知本身不是状态。正确模型四步：用同一把 mutex 保护共享状态；在锁内检查谓词；`wait` 原子地释放锁并阻塞，醒来重新持锁；用循环或带谓词的 `wait` 重检，处理虚假唤醒与抢先变更。

```cpp
// 片段：BoundedQueue 的成员与 close() 略
bool push(int v) {
    std::unique_lock lock(mu_);
    not_full_.wait(lock, [&] { return closed_ || q_.size() < cap_; });
    if (closed_) return false;
    q_.push(v);
    not_empty_.notify_one();
    return true;
}

bool pop(int& out) {
    std::unique_lock lock(mu_);
    not_empty_.wait(lock, [&] { return closed_ || !q_.empty(); });
    if (q_.empty()) return false;
    out = q_.front();
    q_.pop();
    not_full_.notify_one();
    return true;
}
```

片段之外，`close()` 在锁内置位 `closed_` 后对两个条件变量 `notify_all`。完整程序用 2 个生产者推 1 到 2000、3 个消费者求和，实测 `sum=2001000 expected=2001000`，退出码 0。通知在状态变更之后，锁内锁外都正确；锁内通知多一次"醒来又阻塞"，锁外要保证对象存活。

## 原子操作与内存序的用途边界

默认先用 `seq_cst`：全局单一顺序，易推理。`acquire/release` 用于成对发布-订阅：写方先填数据，再 `store(release)` 发布标志；读方 `load(acquire)` 看到标志后读数据。`relaxed` 只保证该原子对象自身原子，不提供跨对象顺序，适合统计计数、序号分配。

```cpp
// 片段：payload/seen 为普通 int，writer/reader 各在一个线程
std::thread writer([&] {
    payload = 42;                              // 普通写
    ready.store(true, std::memory_order_release);
});
std::thread reader([&] {
    while (!ready.load(std::memory_order_acquire)) {
    }
    seen = payload;                            // 保证读到 42
});
```

实测 100000 轮，`seen` 始终为 42。把两个操作都换成 `relaxed` 后，同一台机器上程序仍打印 42，但 TSan 报 `data race`——"跑出来对"不能证明没有 UB。

四线程各增 10 万次，三种写法实测均为 `400000`。relaxed 正确的前提是只做原子增量、最终读取在 `join` 之后；若读方还要读其他普通字段，relaxed 就不够。

| 内存序 | 保证 | 典型用途 |
| --- | --- | --- |
| `relaxed` | 仅原子性，无跨对象顺序 | 统计计数、序号分配 |
| `acquire/release` | 成对建立同步，锁外数据可见 | 发布对象、无锁队列 |
| `seq_cst` | 全局单一顺序 | 默认、多原子共同顺序 |

## 读写锁、信号量与阶段工具

`std::shared_mutex` 支持多读者单写者，适合读多写少且读临界区足够长的场景；写者可能饿死，标准不保证公平，也没有标准的读锁升级。

`std::counting_semaphore` 保存可消费的许可数：`acquire` 取一个、`release` 归还，适合容量限制和资源池。与 mutex 不同，semaphore 没有所有者，任何线程都能 `release`；与条件变量不同，许可会被记住，先 `release` 后 `acquire` 不会丢失。

`std::latch` 是一次性倒计数关卡，归零后所有等待者通过，不能重置；`std::barrier` 是可复用多阶段会合点，每阶段结束可执行完成函数。参与者提前退出会让 barrier 永久等待，设计时要排除。

| 工具 | 表达的关系 | 常见误用 |
| --- | --- | --- |
| `shared_mutex` | 多读者/单写者 | 读区太短，开销反超 |
| `counting_semaphore` | 可消费许可 | 忘记归还、重复释放 |
| `latch` / `barrier` | 一次性/分阶段会合 | 复用 latch、参与者缺席 |

## 用 TSan 找数据竞争

```cpp
#include <cstdio>
#include <thread>

int counter = 0;

int main() {
    std::thread a([]{ for (int i = 0; i < 100000; ++i) ++counter; });
    std::thread b([]{ for (int i = 0; i < 100000; ++i) ++counter; });
    a.join();
    b.join();
    std::printf("counter=%d\n", counter);
}
```

```bash
g++ -std=c++20 -fsanitize=thread -g -O1 race.cpp -pthread -o race
./race
```

实测 TSan 报 `WARNING: ThreadSanitizer: data race`，指向两个线程对 `counter` 的读写，进程以 66 退出；打印的 `counter=200000` 恰好正确，但仍是 UB。TSan 只证明这次执行观察到竞争，不能证明无死锁，也可能不认识自定义同步；测试还要覆盖高竞争、取消、超时和异常。

### 原始模型与诊断边界

Peterson 算法可用于理论推导，但普通 C++ `bool` 共享读写有数据竞争，不能安全实现该算法；需以原子和经过证明的内存序映射。ThreadSanitizer 只能发现部分运行路径的数据竞争，不证明没有死锁或逻辑错误；还应测试取消、异常、超时和高竞争。

## 必须记住的结论

1. 先写不变量，再选原语；同步保护状态之间的关系，不是单个变量。
2. C++ 中 data race 即 UB；`volatile` 和普通变量不提供线程间同步。
3. happens-before 来自 sequenced-before、unlock→lock、release→acquire 与 join。
4. mutex 用 RAII 管理所有权，锁粒度覆盖完整不变量；多锁用 `scoped_lock`。
5. 自旋适合极短临界区且不可睡眠；可能长时间等待就用阻塞 mutex。
6. 条件变量等待谓词，必须循环重检；通知不是状态，会丢失。
7. 内存序从 `seq_cst` 起步；`relaxed` 只用于不需要跨对象顺序的计数。

## 常见误区

> [!warning] 常见误区
> - 认为加了 `atomic` 就自动保护了整组字段。
> - 认为条件变量一次通知必定对应一次等待。
> - 认为 `volatile` 可以替代原子或锁。
> - 认为自旋锁一定比 mutex 快。

## 练习

1. 有界队列的 `push` 只锁住 `q_.push`，`size_` 用 `relaxed` 原子维护，会破坏什么不变量？
2. 把发布-订阅例子中的 `release/acquire` 改为 `relaxed`，为什么测试可能通过而程序仍是 UB？
3. 用 2 个生产者、3 个消费者和 `close()` 实现队列，关闭时不丢任务、不永久阻塞，并验证。

> [!note]- 参考答案（第 1 题）
> `size_` 与队列内容不再整体更新，读者可能看到大小已变而元素未入队，或反之；不变量 `0 <= size <= capacity` 与"size 等于实际元素数"被拆开。必须用同一把锁，或把两者放进同一原子协议并证明。

> [!note]- 参考答案（第 2 题）
> relaxed 不建立 payload 与 ready 的 happens-before，读线程看到 ready 后读 payload 仍是数据竞争，行为未定义。x86 的强内存模型常让结果看似正确，但编译器重排与其他架构会暴露问题，测试通过不等于正确。

> [!note]- 参考答案（第 3 题）
> 一把 mutex 保护队列、`closed_` 和容量谓词；`push` 等待 `closed_ || size < cap`，`pop` 等待 `closed_ || !empty`；`close()` 锁内置位后 `notify_all` 两类等待者；队列空且关闭时 `pop` 返回 false。验证：TSan 运行、统计校验和、重复运行，确认没有线程在 join 前阻塞。

## 参考资料

- C++ 标准草案 [intro.races]（数据竞争与 happens-before）、[thread]（mutex、条件变量、信号量、latch 与 barrier）
- cppreference：`std::memory_order`、`std::condition_variable`、`std::counting_semaphore`
- `man 7 pthreads`、`man 2 futex`（Linux 实现背景）
- 实测环境：GCC 15.3.0，`-std=c++20 -fsanitize=thread`，Linux 6.18.57

### 原文依据与学习路径

- [C++ draft: data races and happens-before](https://eel.is/c++draft/intro.races)
- [C++ draft: concurrency support](https://eel.is/c++draft/thread)
- [Linux futex(2)](https://man7.org/linux/man-pages/man2/futex.2.html)
