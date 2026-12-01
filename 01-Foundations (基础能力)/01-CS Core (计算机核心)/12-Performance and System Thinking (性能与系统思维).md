---
study_stage: backlog
review_due:
tags: [topic/performance, topic/systems]
---

# 性能与系统思维

性能问题很少以“慢”出现，而是“p99 超标”“加机器吞吐不涨”“平均正常却偶发卡顿”。把现象变成结论需要三样东西：可验收的指标口径、能拆解时间的模型、可复现的流程。

## 先看它接在哪

- 前置：[存储层级与输入输出](<./04-Memory Hierarchy and IO (存储层级与输入输出).md>)（访问模式为何差两个数量级）、[上下文切换与调度](<./07-Context Switching and Scheduling (上下文切换与调度).md>)（等待从哪来）。
- 并列：[虚拟内存、分页与分配](<./08-Virtual Memory Paging and Allocation (虚拟内存、分页与分配).md>)、[进程与线程](<./06-Processes and Threads (进程与线程).md>)。
- 后续：[同步原语](<./10-Synchronization Primitives (同步原语).md>)（竞争如何变成串行部分）。

## 性能先是需求

“更快”不能验收。开工前写清三件事：

- **工作负载**：请求混合比、数据规模、读写比、并发数、到达模式。
- **指标**：吞吐、平均与 p50/p95/p99 延迟、错误率、单位成本。
- **约束与基线**：机器、内存上限、一致性等级；对照的版本、数据集、允许的回归幅度。

**延迟**是一项工作从开始到完成的时长，**吞吐**是单位时间完成量。吞吐逼近饱和时队列变长，尾延迟先恶化；批处理换吞吐，代价是单项等待变大。

SLO 是带口径的承诺：“在给定负载与数据集下，99% 的请求在 X 毫秒内完成”。X 由本站基线测得，故这里不写“多少毫秒算快”。

## 三个基本模型

### CPU 时间：拆开才可归因

$$
T_{\text{cpu}} = \frac{IC \times CPI}{f}
$$

$IC$ 为指令数，$CPI$ 为平均每指令周期数，$f$ 为有效频率（Hz）。条件：同一程序与输入、窗口内频率稳定。它只用于拆解：$CPI$ 随缓存未命中、分支失败、降频而变，不是常数。

墙上时间含等待：

$$
T_{\text{wall}} \approx T_{\text{user}} + T_{\text{sys}} + T_{\text{wait}}
$$

$T_{\text{user}}$ 用户态，$T_{\text{sys}}$ 内核代劳（系统调用、缺页、调度），$T_{\text{wait}}$ 阻塞等待（锁、磁盘、网络）。条件：按线程统计再按并发结构聚合，不能当墙钟相加。

### Amdahl 定律：串行部分的硬上限

可优化部分占原耗时 $p$、该部分加速 $s$ 倍时，整体加速比为

$$
S(p,s) = \frac{1}{(1-p) + p/s}
$$

$p \in [0,1]$ 以**原耗时**为分母，$s \ge 1$ 为该部分前后耗时之比。条件：总工作量固定、其余部分不受影响、同口径测量。$s \to \infty$ 时上限 $S_{\max}=1/(1-p)$。

| $p$ | $S_{\max}$ | $S(p,4)$ |
| --- | --- | --- |
| 0.50 | 2.00 | 1.60 |
| 0.90 | 10.00 | 3.08 |
| 0.99 | 100.00 | 3.88 |

$p=0.9$、$s=100$ 时 $S\approx9.17$，不是 100。“消除热点”常只换来有限收益：剩下的 10% 立刻成为新瓶颈，须重测。

### Little 定律与排队

稳定系统中，口径一致时：

$$
L = \lambda W
$$

$L$ 为系统内平均任务数，$\lambda$ 为平均到达率（任务/秒），$W$ 为平均停留时间（秒）。条件：稳定态（长期到达率等于完成率）、窗口足够长、三者边界一致。例：200 req/s、停留 50 ms 时约 10 个请求在途。

它不预测 p99，但能查自洽：观测在途数远大于 $\lambda W$，通常是口径漏算（排队、重试、后台任务）。排队只需定性结论：单队列下 $\rho=\lambda/\mu$ 逼近 1 时，平均等待按 $1/(1-\rho)$ 量级上升（条件：泊松到达、指数服务），故生产系统要留余量。关键看哪个资源：CPU 50% 而连接池已满时，瓶颈是连接池。

## 一套可复现的流程

1. **定义问题**：症状、SLO、负载形态、近期变更。
2. **建立基线**：固定版本、机器、配置、数据集与命令，多轮记录。
3. **分层观测**：应用 → 运行库 → 系统调用 → 内核 → 硬件/下游。
4. **提出单个假设**：如“连接池排队贡献了 p99”，而非“代码可能慢”。
5. **设计实验**：只改一个变量，含预热，交替 A/B 抵消漂移。
6. **比较分布**：样本数、分位数、错误率、资源利用率。
7. **验证副作用**：正确性、内存、成本、尾延迟；脚本进仓库。

微基准有三个坑：编译器把无用结果删掉（需输出结果或加屏障）、缺预热把首次缺页算进去、**coordinated omission**（停顿时少发请求，低估尾延迟）。

## 从症状选择证据

| 现象 | 首批证据 | 需排除的解释 |
| --- | --- | --- |
| CPU 高、吞吐不升 | 热点采样、$CPI$、缓存计数 | 自旋空转、降频 |
| CPU 低、延迟高 | 阻塞点栈、下游延迟 | 等锁、等盘、等网络、被限流 |
| 切换高 | `vmstat` 的 `cs`、运行队列 | 线程过多、锁竞争、正常 I/O |
| p99 抖动 | 阶段耗时、队列深度、回收暂停 | 哪层在排队，GC 还是下游 |

本机有 `vmstat`、`strace`、`/proc/pressure/*`；`perf`、`pidstat`、`iostat` 未安装，`perf_event_paranoid=2` 说明装上也要权限。读 `/proc/pressure/cpu` 的 `some avg10` 判断排队，用 `/proc/<pid>/status` 的切换计数区分“在跑/在等”。

## 扩展性与系统边界

- **并发**是任务在时间上重叠，**并行**是同一时刻占用多个执行资源；并发度上去，并行度仍受核数与共享资源限制。
- 加线程只在“有可并行工作且未撞共享瓶颈”时提吞吐；锁、共享缓存行、带宽、单主库、下游配额都是潜在串行部分。
- 水平扩展增加网络、协调、重试成本；垂直扩展受单机上限与故障域限制。

优化顺序：删不必要工作 → 改算法与结构 → 改善局部性与批量 → 减竞争与 I/O → 最后加资源；每步以端到端指标验收。

## 动手验证

下面是完整的单线程对照：顺序累加数组，与沿随机单环追逐索引并累加。两者工作量与依赖链不完全相同，不能将差值全部归因于 DRAM；随机链被构造成单环，保证遍历全部节点。结果依硬件、工作集与调度变化。

```cpp
#include <algorithm>
#include <chrono>
#include <cstdint>
#include <cstdio>
#include <numeric>
#include <random>
#include <vector>
int main() {
    const std::size_t n = 1u << 20;
    std::vector<double> a(n, 1.0);
    std::vector<std::uint32_t> order(n), next(n);
    std::iota(order.begin(), order.end(), 0u);
    std::shuffle(order.begin(), order.end(), std::mt19937(42));
    for (std::size_t i = 0; i < n; ++i) next[order[i]] = order[(i+1)%n];
    auto start = std::chrono::steady_clock::now();
    double s1 = 0;
    for (std::size_t i = 0; i < n; ++i) s1 += a[i];
    auto middle = std::chrono::steady_clock::now();
    double s2 = 0; auto idx = order[0];
    for (std::size_t i = 0; i < n; ++i) { idx = next[idx]; s2 += a[idx]; }
    auto end = std::chrono::steady_clock::now();
    auto ms = [](auto x, auto y) { return std::chrono::duration<double, std::milli>(y-x).count(); };
    std::printf("sequential %.3f ms, dependent %.3f ms, sums %.0f %.0f\n",
                ms(start, middle), ms(middle, end), s1, s2);
}
```

保存为 `bench.cpp`，执行 `g++ -std=c++20 -O2 bench.cpp -o bench && ./bench`；多轮、控制环境并记录分布，不应只报告最快值。

旧版实验曾记录顺序 0.65 ns/elem、随机 102.19 ns/elem，因其完整代码及环境未保存，不能当作本例的可复现结果或证明每次随机访问均到 DRAM。

旧版第二个实验（代码与完整环境未保存，仅作历史记录，不可据此验证）：同数组求和，每线程切**连续区间**，5 轮取最快。

| 线程 | 耗时 (ms) | 加速比 |
| --- | --- | --- |
| 1 | 12.36 | 1.00 |
| 2 | 6.39 | 1.94 |
| 4 | 3.50 | 3.53 |
| 8 | 2.69 | 4.59 |
| 16 | 2.84 | 4.36 |

8 线程后不再上升：2.69 ms 搬完 128 MiB 约合 46 GiB/s，可能受到共享内存子系统限制，但仅凭这些计时不能证明带宽已饱和。改为**交错取元素**（`i += threads`）时 4 线程 2.7x、16 线程 1.0x：访问模式一变，扩展性就变，同机重跑有 ±10% 波动。

### 基准与尾延迟

微基准要防止优化器删除工作，记录输入规模、编译选项、CPU 亲和性、频率策略与噪声。闭环负载发生器等待上一个请求完成才发下一个时，停顿期间未发出的请求会造成 coordinated omission，低估尾延迟；应说明发压模式并以符合需求的到达模型复测。火焰图只显示采样聚集位置，CPU profile 看不到大量 off-CPU 等待。

## 必须记住的结论

1. **性能先是需求**：无口径、约束与基线的优化无法验收；SLO 数值必须来自本站测量。
2. **$T_{\text{cpu}}=IC\cdot CPI/f$ 只用于拆解**，$CPI$ 随缓存、分支、频率变化，不能外推；**$T_{\text{wall}}$ 还含等待**，CPU 空闲不等于系统空闲。
3. **Amdahl 的 $p$ 以原耗时为分母**，上限 $1/(1-p)$ 与 $s$ 无关；每轮优化后重测，瓶颈会迁移。
4. **Little 定律只做自洽检查**，条件是稳定态与口径一致，不预测尾延迟。

## 常见误区

> [!warning] 常见误区
> - 把“平均延迟下降”当整体变快，忽略 p99 与错误率。
> - 认为 CPU 不到 100% 就没到瓶颈；瓶颈可能是连接池、锁或带宽。
> - 用拍脑袋的 $p$ 套 Amdahl，断言“优化无效”或“必然翻倍”。
> - 用 Little 定律反推 p99；$L=\lambda W$ 里只有均值。
> - 用单次 benchmark 决策，不固定版本或数据集。

## 练习

1. 接口 200 req/s、平均停留 50 ms，监控显示在途 35 个请求。用 Little 定律判断口径是否有问题，给出两种原因。
2. 路径中 70% 时间花在可并行计算上。该部分加速 4 倍时整体加速比是多少？要整体达到 2.5 倍，这部分至少需多少倍？
3. 把求和实验的数组换成 1 MiB（小于 L3），预测曲线变化，说明为何不能据此论证服务可扩展。

> [!note]- 参考答案（第 1 题）
> $L=\lambda W=10$，与观测 35 差 3.5 倍。可能是窗口不同（在途含排队与重试，$W$ 只算成功请求），或边界不同（漏算网关、连接池）。

> [!note]- 参考答案（第 2 题）
> $S=1/(0.3+0.7/4)\approx2.11$。要 $S=2.5$，解 $0.7/s=0.1$ 得 $s=7$；上限仍只有 $1/0.3\approx3.33$。

> [!note]- 参考答案（第 3 题）
> 数据常驻缓存，曲线更接近线性，直到核间缓存带宽饱和；但它绕开真实负载的内存与 I/O 路径，不能外推。

## 参考资料

- Amdahl 1967（AFIPS）、Little 1961（Operations Research）：加速比上限与 $L=\lambda W$ 的证明。
- [Linux perf security documentation](https://docs.kernel.org/admin-guide/perf-security.html)
- [Linux Pressure Stall Information](https://docs.kernel.org/accounting/psi.html)
- [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- `man 1 vmstat`、`man 5 proc`（`/proc/pressure`、`/proc/<pid>/status`）
- 实测：Linux 6.18.57，16 vCPU，g++ 15.3.0；数值为一次运行的最快值。

### 原文依据与学习路径

回到：[00-Foundations Standard (基础能力标准与自测)](<../00-Foundations Standard (基础能力标准与自测).md>)
