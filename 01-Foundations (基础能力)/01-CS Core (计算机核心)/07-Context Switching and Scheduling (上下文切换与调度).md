---
study_stage: backlog
review_due:
tags: [topic/concurrency, topic/systems]
---

# 上下文切换与调度

一次 `read()` 返回、一次时钟中断、一次阻塞，都可能让 CPU 换一个执行对象，换掉的东西却不同。这篇把切换拆成模式转换、线程切换、地址空间切换三层，再解释调度器为何必须在吞吐、延迟、公平与实时之间取舍。

## 先看它接在哪

先补三块背景：特权级与中断在 [01-Computer System Overview (计算机系统总览)](<./01-Computer System Overview (计算机系统总览).md>) 与 [05-Operating System Overview and Boot (操作系统总览与启动)](<./05-Operating System Overview and Boot (操作系统总览与启动).md>)；线程与进程的区别在 [06-Processes and Threads (进程与线程)](<./06-Processes and Threads (进程与线程).md>)；地址空间与 TLB 在 [08-Virtual Memory Paging and Allocation (虚拟内存、分页与分配)](<./08-Virtual Memory Paging and Allocation (虚拟内存、分页与分配).md>)。整体性能视角见 [12-Performance and System Thinking (性能与系统思维)](<./12-Performance and System Thinking (性能与系统思维).md>)。

## 一次切换究竟换了什么

**上下文**是继续执行所需的全部状态：程序计数器、栈指针、通用寄存器、标志位、浮点/SIMD 状态、TLS 基址（x86-64 上是 FS/GS base）、内核栈指针与调度信息。要分清三件事：

| 场景 | 换了什么 | 没换什么 |
|---|---|---|
| 系统调用返回（如 `getpid`） | 特权级、内核栈帧 | 线程、地址空间 |
| 同进程线程 A 切到 B | 寄存器组、栈指针、TLS 基址 | 页表根（CR3） |
| 进程 A 切到 B | 上述全部加页表根与 mm 结构 | 无 |

```mermaid
flowchart LR
  A[用户态运行] -->|系统调用或中断| B[内核，同一任务]
  B -->|阻塞或被抢占| C[调度器]
  C -->|同地址空间| D[换寄存器与栈]
  C -->|跨进程| E[换页表根与 TLB]
```

所以"进内核 = 上下文切换 = 刷新整个 TLB"是错误链条。换地址空间要换页表根，但现代处理器用 PCID/ASID 给 TLB 项打标签，避免全量失效；只换线程时页表根不动。连续 30 万次 `getpid()` 的自愿切换为 0。

## 成本不只是保存寄存器

直接成本是进出内核、保存恢复寄存器、选任务，量级在微秒上下。更大的部分是间接成本：工作集不在缓存、分支预测与预取状态失配、跨核迁移的一致性流量、跨 NUMA 节点的远端内存，以及任务过多时的队列与锁竞争。因此不存在通用的"切换固定耗时"，数字必须附 CPU、内核版本、负载与分位数。

## 调度目标彼此冲突

吞吐量偏好长时间片与少切换，响应时间偏好短时间片与抢占，公平性要求长期份额与权重成比例，截止期要求可预测的预算。调大时间片提升吞吐、伤害交互延迟；追求严格公平会频繁抢占；给实时任务绝对优先，普通任务就可能长期得不到 CPU。FCFS 有护航效应，SJF 需预知运行时间，轮转以时间片换响应性，优先级调度需老化防饥饿。

## Linux 的调度类与优先级

Linux 按类分层，高类严格压过低类：

| 调度类与策略 | 优先级 | 行为与代价 |
|---|---|---|
| `SCHED_DEADLINE` | 无优先级，按截止期 | runtime/deadline/period 模型，需准入控制 |
| `SCHED_FIFO` / `SCHED_RR` | 1–99 | 固定优先级；FIFO 不轮转，RR 默认 100 ms |
| `SCHED_OTHER` / `SCHED_BATCH` | nice −20–19 | 按权重分 CPU，由公平类选任务 |
| `SCHED_IDLE` | 最低 | 只在没有其他可运行任务时运行 |

`SCHED_DEADLINE` 自 3.14 引入；实时类受 `sched_rt_runtime_us` 限制，本机为 950000/1000000，即默认最多占 95% CPU，防止实时任务锁死系统。`nice` 不是毫秒而是权重（nice 0 对应 1024）：调到 19 仍在 `SCHED_OTHER` 类内，只是份额变小。非特权用户可设 `SCHED_BATCH`（`ps` 显示 `B`），设 `SCHED_FIFO` 会报"不允许的操作"，实时优先级需要 `CAP_SYS_NICE`。

## 从 CFS 到 EEVDF

2.6.23 起的 CFS 用 `vruntime` 与红黑树最左节点选任务，这仍是按权重公平的入口，但已不是当前规则。自 Linux 6.6 起公平类改用 **EEVDF**（Peter Zijlstra 2023 年提案）：**lag** 是应得与已得服务之差，按权重折算成虚拟时间，为正表示还欠它 CPU；**eligible** 指 lag 非负，避免占便宜的任务继续抢；**virtual deadline** 在 eligible 任务中按请求的切片算出，选最早者，切片短的任务因此更早被选中。

睡眠任务也在演进：入睡后留在队列中延迟出队，lag 随虚拟时间衰减，防止短睡重置负 lag；6.6 起还可经 `sched_setattr()` 请求切片。本机 6.18 上 `chrt -p` 报出的 sched_runtime 为 2.8 ms，应按切片请求理解。

6.6 是过渡起点，接口名与 nice 语义大体未变；结论先看 `uname -r`。

## 多核：亲和性、负载均衡与 NUMA

亲和性限制任务可用的 CPU 集合，绑核提高缓存命中、减少迁移（`taskset -c 0` 后 `Cpus_allowed_list` 为 `0`），代价是挤在同一核排队。负载均衡由调度域分层完成：先在 SMT 兄弟间搬，再跨核、跨节点。本机 `lscpu` 显示 8 核 16 线程，`cpu0/topology/thread_siblings_list` 为 `0-1`，即 0 与 1 共享执行单元。NUMA 决定内存距离，本机 2 个节点但 node1 为空，是虚拟化视图。cgroup 的 `cpu.max` 再加一层配额，throttling 表现为"跑一会儿停一会儿"。

## 实测：把切换数出来

本机实测，`/proc/self/status` 的两个计数器分别记录主动让出与被抢占：

| 场景 | voluntary | nonvoluntary |
|---|---|---|
| 30 万次 `getpid()` | +0 | +3 |
| 300 次 `sleep(1 ms)` | +300 | +1 |
| 忙等 2 s，独占 CPU0 | 0 | 7 |
| 同上，另有 3 个忙任务 | 0 | 168 |

末两行是同一程序：竞争下被抢占涨了二十多倍，自愿切换仍为 0；每次 `sleep` 则对应一次自愿切换。

```console
$ taskset -c 0 ./pp 50000 0 0
cpu 0<->0  round-trips=50000  total=356.9 ms  per-switch=3569 ns
$ taskset -c 0-8 ./pp 50000 0 8
cpu 0<->8  round-trips=50000  total=776.8 ms  per-switch=7768 ns
```

同核再测为 2137 ns，单次测量不足以定论；跨核更慢是因为唤醒要走 IPI。`ctxt` 只是累计值，能看趋势不能归因，`procs_running` 才是在排队的信号。`perf sched latency` 本机未安装，未实测。

### 调度算法作为模型

FCFS 简单但可能发生护航效应；理想 SJF/SRTF 可降低平均等待但依赖运行时间预测；Round Robin 用时间片改善响应；优先级调度可能饥饿，可用老化缓解；MLFQ 根据历史行为近似分类。它们是比较目标的模型，不是对所有 Linux 调度类实现的描述。

## 必须记住的结论

- 进内核、换线程、换地址空间是三件事，只有最后一件动页表根与 TLB。
- 切换的主要成本是工作集与预测状态失效，不是保存寄存器。
- 时间片变大利于吞吐、伤害响应，公平与低延迟需要额外机制折中。
- Linux 按类分层：Deadline 高于实时，实时高于公平，公平高于 idle；nice 是权重。
- 自 Linux 6.6 起公平类采用 EEVDF 的 lag 与虚拟截止期规则。
- 多核上亲和性与负载均衡互相拉扯，跨核迁移与 NUMA 远端访问是独立成本。
- 切换次数只说明发生了多少次，不说明在等什么。

> [!warning] 常见误区
> - "系统调用必然引起上下文切换"。30 万次 `getpid()` 的自愿切换为 0。
> - "切换耗时是固定值"。同机两次同核测量就有 2.1 与 3.6 微秒之差，跨核 7.8 微秒。
> - "nice 值就是时间片毫秒数"。nice 改变权重，任务仍在同一调度类内。
> - "EEVDF 已完全取代 CFS"。6.6 起才过渡，接口大体未变，细节按版本核对。

## 练习

**第 1 题（机制）** 说明以下情形各换掉了哪些状态，哪个会改动页表根：A. `read()` 命中页缓存后返回；B. 同进程线程 A 让出 CPU 给线程 B；C. 进程 A 被进程 B 抢占。

**第 2 题（实测）** 只用 `/proc/self/status`、`taskset` 和一个忙等循环，设计实验区分自愿与非自愿切换，写出命令、预期结果与判读标准。

**第 3 题（分析）** 某服务每秒 8 万次切换，CPU 利用率 30%，运行队列 0.5，p99 延迟升高。列出三条排查路径，并说明什么证据会推翻"切换是根因"。

> [!note]- 参考答案（第 1 题）
> A 只换特权级与内核栈帧，页表根不动。B 换寄存器、栈指针、TLS 基址与内核栈，地址空间不变，TLB 项仍有效。C 还要换页表根（CR3），TLB 按 PCID/ASID 区分或失效。判据是有没有换 mm 结构。

> [!note]- 参考答案（第 2 题）
> 忙等程序定期读两个计数器。空载核上跑 `taskset -c 0 ./spin 2`，预期 voluntary=0、nonvoluntary 很小（本机 7）；再起三个同样进程绑同核，预期 nonvoluntary 明显上升（本机 168）。换成 300 次 1 ms `sleep`，voluntary 约等于睡眠次数（本机 300）。判读：自愿计数跟随阻塞，非自愿跟随"可运行任务数超过 CPU 数"。

> [!note]- 参考答案（第 3 题）
> 一看线程状态与阻塞栈：大量线程处于 `S` 且在等锁或网络，切换只是症状。二看运行队列与配额：`procs_running` 长期大于 CPU 数说明在排队，`cpu.max` 限流也会造成切换多而利用率低。三看切换类型：非自愿占比高指向 CPU 争抢，自愿占比高指向 I/O 或锁。若切换率升高而 p99 不变，"切换是根因"不成立。

## 参考资料

- [EEVDF Scheduler](https://docs.kernel.org/scheduler/sched-eevdf.html)，内核文档，6.6 起的过渡与 lag 机制。
- [CFS Scheduler](https://docs.kernel.org/scheduler/sched-design-CFS.html)，历史实现，对照 vruntime。
- [sched(7)](https://man7.org/linux/man-pages/man7/sched.7.html)，调度策略与优先级语义。
- [sched_setattr(2)](https://man7.org/linux/man-pages/man2/sched_setattr.2.html)，6.6 起可请求切片。
- 实测环境：Linux 6.18.57，AMD Ryzen 7 8745HS（8 核 16 线程），util-linux 2.42.3，非特权用户。

### 原文依据与学习路径

- [Linux Scheduler documentation](https://docs.kernel.org/scheduler/index.html)
