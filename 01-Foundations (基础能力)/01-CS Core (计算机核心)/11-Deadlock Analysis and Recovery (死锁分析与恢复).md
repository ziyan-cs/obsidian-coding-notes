---
study_stage: backlog
review_due:
tags: [topic/concurrency, topic/reliability]
---

# 死锁分析与恢复

死锁是等待关系成了环，不是"锁用错了"。判断代码会不会死锁，先看等待边能否闭合；修复只有两条路：让图无环，或备好检测与回滚。

## 先看它接在哪

- 前置：[同步原语](<./10-Synchronization Primitives (同步原语).md>)：阻塞与唤醒。
- 前置：[进程与线程](<./06-Processes and Threads (进程与线程).md>)：共享状态。
- 前置：[上下文切换与调度](<./07-Context Switching and Scheduling (上下文切换与调度).md>)：阻塞与让出。
- 后续：[性能与系统思维](<./12-Performance and System Thinking (性能与系统思维).md>)：锁竞争。

## 死锁与相邻故障

一组执行实体各自等待组内他人持有的资源，谁也不释放。环至少两个参与者；自旋等自己手里的锁不是死锁，是未定义行为。

| 现象 | 线程在做什么 | 判定线索 |
| --- | --- | --- |
| 死锁 | 全部阻塞，等待成环 | 有环；CPU 空闲；零进展 |
| 活锁 | 反复重试、退让 | 有 CPU 占用，状态往返 |
| 饥饿 | 就绪却总抢不到 | 整体有进展，个别落后 |
| 长等待 | 阻塞，终会结束 | 只是超出预期 |

资源不止 mutex：行锁、连接池、线程池槽位、等待任务的 future 都能成环，却没有 `lock()` 可看。

优先级反转则是另一类：低优先任务持锁、中优先任务抢占 CPU，高优先任务被间接堵住，同样等不到。

## 四条件是下手的位置

四条件同时成立才可能死锁，破坏任一条即排除。每条都指向一个可动手的位置：

| 条件 | 破坏方式 | 代价 |
| --- | --- | --- |
| 互斥 | 不可变共享、消息传递 | 拷贝与结构重构 |
| 持有并等待 | 一次性申请全部所需 | 利用率下降，需预知需求 |
| 不可抢占 | 允许系统强制收回 | 只适用于可回滚资源 |
| 循环等待 | 全局统一的获取顺序 | 所有路径守同一规则 |

前三条代价通常不可接受，落地的是第四条：把顺序写成约定。

## 定位：先画等待边

等待边就是"谁持有、谁在等谁"的有向边。单实例资源里，等待图有环与死锁等价。多实例（信号量、连接池）里，有环只是线索，还要看剩余可用量与剩余需求；银行家算法要预知最大需求，通用服务办不到。

还原边有三条路：线程栈（`gdb -p`、`jstack`，需 attach 权限，容器常被 `ptrace_scope` 拦）；静态检查（`lockdep` 按锁类记录顺序）；应用自记录（请求 ID、已持资源、在等谁），能覆盖行锁与池。

## C++：能拿到的保证

`std::lock` 对多个 mutex 用避免死锁的算法（如逐个 `try_lock`，失败就释放已到手的再重试），异常时释放已获取的锁；`scoped_lock` 再补 RAII。它能保证的只有一件：同一次调用内，这批锁不会因彼此的获取顺序成环。

保证不了：环跨两次调用就失效——两线程各持一把，再在第二次调用里交叉索取，它只看得见后两把；调用前已持其中某把是未定义行为；`recursive_mutex` 的 `try_lock` 会破坏退避前提。

### 环跨调用时，RAII 帮不上忙

```cpp
// 片段：省略 includes 与看门狗
void side_a() {
    std::lock_guard<std::mutex> ga(m1);   // 先单独持有 m1
    std::this_thread::sleep_for(200ms);
    std::scoped_lock lk(m2, m3);          // 调用内无环，却与 m1 成环
}
void side_b() {
    std::lock_guard<std::mutex> gb(m3);
    std::this_thread::sleep_for(200ms);
    std::scoped_lock lk(m2, m1);          // 想要 m1，而它在 a 手上
}
```

两边都"合法"拿了第一把，第二次调用又都要 `m2`：谁拿到，另一位就阻塞，持锁者再要对方的锁，环即闭合。所以要人工约束三件事：给资源显式稳定的 rank，按单调顺序获取并在调试版断言；压短持锁范围；只在能回滚时才用 `try_lock` 回退（代价是活锁与部分完成）。也别用裸指针差值排序：地址顺序随分配器与加载布局变化，共享内存里两侧可能相反。

## 缩小依赖图

- 持锁不调未知回调、不做阻塞 I/O、不等 future。
- 拷贝、落盘移到临界区外，先取快照。
- 明确任务能否等待同池任务，否则 pool starvation deadlock；跨池互调成环，搜 mutex 找不到。
- 条件变量的停止条件写进谓词；超时只是故障边界，重试可能重复写或活锁。

## 四类治理

| 策略 | 做法 | 适用与代价 |
| --- | --- | --- |
| 预防 | 锁顺序、禁持锁等待 | 应用首选；限制设计自由 |
| 避免 | 只进入安全状态 | 需求可预知；利用率下降 |
| 检测与恢复 | 等待图、牺牲者回滚 | 数据库与长周期服务 |
| 忽略 | 靠重启或人工介入 | 短临界区、可快速重启 |

数据库是检测恢复的样板：建事务等待图，发现环后挑 victim 回滚，降级为可重试错误码；业务须当正常分支、重试安全。恢复前提是可回滚：事务、副本或可重放日志。

## 跨进程以后

三个新故障源：网络分区、进程长暂停、租约到期。最危险的是旧持有者从暂停恢复，仍以为自己持锁。对策是租约配 **fencing token**：单调令牌，存储端拒绝更旧的写；重试要幂等键。Redis `SETNX` 覆盖不了。

## 动手验证

看门狗报告超时并打印自记的边；超时不能单独证明死锁，需结合可靠的等待图。

```cpp
// 完整可运行：反向加锁卡死、scoped_lock 修复、看门狗打印等待边
#include <atomic>
#include <chrono>
#include <cstdio>
#include <cstdlib>
#include <mutex>
#include <thread>

struct Account { std::mutex mu; long balance; };
std::atomic<long> g_done{0};
std::atomic<int> g_hold[3], g_want[3];        // 0 表示没有

void bad(int me, Account& a, int ia, Account& b, int ib) {
    std::lock_guard<std::mutex> la(a.mu);
    g_hold[me] = ia;
    std::this_thread::sleep_for(std::chrono::microseconds(200));  // 放大窗口
    g_want[me] = ib;
    std::lock_guard<std::mutex> lb(b.mu);
    g_want[me] = 0;
    a.balance -= 1; b.balance += 1; ++g_done;
}

void good(Account& a, Account& b) {
    std::scoped_lock lk(a.mu, b.mu);          // 一次性获取，顺序由算法决定
    a.balance -= 1; b.balance += 1; ++g_done;
}

int main(int argc, char**) {
    Account x{{}, 1000}, y{{}, 1000};
    auto f = [&](int me, Account& p, int ip, Account& q, int iq) {
        for (int i = 0; i < 2000; ++i) argc > 1 ? bad(me, p, ip, q, iq) : good(p, q);
    };
    std::thread t1(f, 1, std::ref(x), 1, std::ref(y), 2);
    std::thread t2(f, 2, std::ref(y), 2, std::ref(x), 1);
    for (int ms = 0; ms < 1000 && g_done < 4000; ++ms)   // 1 秒看门狗
        std::this_thread::sleep_for(std::chrono::milliseconds(1));
    if (g_done < 4000) {
        std::printf("STALL done=%ld\n", g_done.load());
        for (int t = 1; t <= 2; ++t)
            std::printf("  t%d holds L%d wants L%d\n", t, g_hold[t].load(),
                        g_want[t].load());
        std::fflush(stdout);
        std::_Exit(2);                        // 死锁线程无法 join，直接退出
    }
    t1.join(); t2.join();
    std::printf("ok done=%ld total=%ld\n", g_done.load(), x.balance + y.balance);
}
```

```text
$ g++ -std=c++20 -O2 -Wall -Wextra -pthread dl3.cpp -o dl3
$ ./dl3 bad ; ./dl3
STALL done=0
  t1 holds L1 wants L2
  t2 holds L2 wants L1
exit=2
ok done=4000 total=2000
exit=0
```

两条边互为逆边，环 `t1 -> L2 -> t2 -> L1 -> t1` 闭合；一次观测到 `done=0` 只能说明该时段未推进；须结合稳定的等待边确认死锁。`scoped_lock` 版 4000 次全完成、总额守恒 2000。跨调用片段可能卡死：两线程各持 L1、L3，具体调度不保证必现。

### 等待图适用条件

单实例、不可抢占且阻塞等待的资源模型中，等待图环可判定死锁；多实例资源里环只是一条线索，还需资源数与剩余需求。超时重试本身不证明无死锁或无活锁；数据库事务应在回滚后以幂等方式安全重试。

## 必须记住的结论

1. **死锁是等待图里的环**；先还原边再看环。
2. **四条件是可下手的位置**：前三条代价大，落地的是统一顺序。
3. **单实例有环即死锁**；多实例还需可用量与需求。
4. **`scoped_lock` 只保证同一次调用内不成环，且这批锁此前未被本线程持有**。
5. **缩小依赖图**比事后补救划算；超时不是正确性证明。
6. **恢复要可回滚或幂等**；跨进程要租约配 fencing token。

## 常见误区

> [!warning] 常见误区
> - 以为 `scoped_lock` 保证"整个程序不死锁"。它只管本次调用。
> - 以为压测没卡住就没有死锁。环依赖特定交错，低概率不等于没有。
> - 以为 ThreadSanitizer 能查死锁。它查数据竞争。
> - 以为超时重试能"修好"死锁。它可能变活锁，或写两遍。

## 练习

1. 复现卡死、画等待图，再用显式 rank 改一版，对比两者对跨模块的要求。
2. 为什么"先 `lock_guard` 拿 A、再 `scoped_lock(B, C)`"仍可能死锁？
3. 任务等待同池的另一个任务，为什么也死锁？给出两种改法与代价。

> [!note]- 参考答案（第 1 题）
> 复现要有看门狗或 `timeout` 兜底。rank 版按编号递增获取，环不可能闭合，每个访问点都得遵守；`scoped_lock` 版只约束同时获取。

> [!note]- 参考答案（第 2 题）
> 它只协调本次调用传入的锁，不知道线程手里已握着 A；另一线程反向持有 C 并来要 A，环就跨了两次调用。

> [!note]- 参考答案（第 3 题）
> 工作线程被任务占住并阻塞等待，被等的任务还排在同一个队列里，没有线程去取它。改法：等待改成异步续延；或独立线程池跑被依赖任务，多一份开销。

## 参考资料

- C++ 草案 [thread.lock.algorithm](https://eel.is/c++draft/thread.lock.algorithm)：算法与异常约定。
- [Linux lockdep design](https://docs.kernel.org/locking/lockdep-design.html)：锁类顺序与环检测。
- [PostgreSQL explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html)：等待图与回滚。
- 实测 GCC 15.3.0、Linux 6.18.57，`-std=c++20 -O2 -pthread`。
