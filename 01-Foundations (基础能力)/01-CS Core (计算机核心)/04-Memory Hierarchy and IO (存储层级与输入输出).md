---
study_stage: backlog
review_due:
tags: [topic/performance, topic/systems]
---

# 存储层级与输入输出

没有一种器件能同时给出寄存器级延迟、DRAM 容量、持久存储的成本与断电保持能力，于是系统分层，让常用数据靠近执行单元；I/O 设备差异更大，靠互连、中断与 DMA 搬运。全文沿"局部性 → 缓存 → 写策略 → 一致性 → 设备路径"展开。

## 先看它接在哪

- 前置：[计算机系统总览](<./01-Computer System Overview (计算机系统总览).md>)、[程序构建与执行](<./03-Program Build and Execution (程序构建与执行).md>)、[操作系统总览与启动](<./05-Operating System Overview and Boot (操作系统总览与启动).md>)
- 向下延续：[虚拟内存、分页与分配](<./08-Virtual Memory Paging and Allocation (虚拟内存、分页与分配).md>)、[同步原语](<./10-Synchronization Primitives (同步原语).md>)、[性能与系统思维](<./12-Performance and System Thinking (性能与系统思维).md>)

## 为什么必须分层

层次为寄存器 → L1 → 中级 cache → LLC → DRAM → 持久存储 → 远程归档，越近 CPU 容量越小、延迟越低、成本越高。层数、容量、line 大小与延迟取决于 CPU、NUMA、频率与负载；"L1 1 ns、内存 100 ns"只是过时印象。

## 局部性为何有效

- **时间局部性**：刚访问的数据近期可能再被访问（循环变量、热点函数）。
- **空间局部性**：访问某地址后，邻近地址可能随后被访问（顺序扫描）。
- **指令局部性**：顺序代码与循环体让 instruction cache 有效。

这不是"90% 时间执行 10% 代码"的定律：步长不规则、哈希打散、图遍历、工作集切换都会破坏它，须靠 profile 判断。

## 延迟、带宽与并行度

| 指标 | 回答的问题 | 典型受限场景 |
| --- | --- | --- |
| Latency | 单次请求多久返回 | 指针追逐，依赖上次结果 |
| Bandwidth | 单位时间搬多少字节 | 顺序扫描大数组 |
| Memory-level parallelism | 能保留多少未完成请求 | 多个不相关数组访问 |

顺序扫描单次延迟不低，却靠预取与并发逼近带宽上限；链表追逐数据量不大，反被依赖链钉死在延迟上。看到"慢"先问哪个指标受限。

## Cache 的组织：line、set 与 way

缓存以 **cache line** 为传输与一致性单位。64 B 在当前多数桌面/服务器 CPU 上常见，但不是 ISA 保证，不能当所有平台的常量。

容量 `cache_size = sets × ways × line_size`。地址切成 `tag | set index | block offset`：offset 选行内字节，index 选 set，再并行比较该 set 内各 way 的 tag，判断目标块是否驻留。

| 组织 | 含义 | 主要取舍 |
| --- | --- | --- |
| Direct-mapped | 每块只有一个候选位置 | 判断最简单，冲突缺失多 |
| Set-associative | set 内可放多个 way | 通用缓存的常见折中 |
| Fully associative | 可放任意位置 | 比较与替换贵，只用于小结构 |

## 四类缺失、AMAT 与预取

- **Compulsory**：首次访问该块，只能靠预取缓解。
- **Capacity**：活跃工作集超过容量。
- **Conflict**：热点块映射到同一 set 互相驱逐。
- **Coherence**：其他核心写入使本地副本失效。

`AMAT = hit_time + miss_rate × miss_penalty`。多级缓存、乱序执行与请求重叠会让实测偏离此式，但它提醒：只压 miss rate 或只比命中延迟，都不足以判断快慢。

替换多用 LRU 的近似实现或随机策略，并非所有层都严格 LRU；预取器擅长顺序流与规则步长，对指针追逐、不规则图访问无效，错误预取会白占带宽、污染缓存。

## 写回、写直达与 store buffer

- **Write-through**：写命中时同时写下层，状态简单但流量大。
- **Write-back**：只更新本行并标 dirty，淘汰或协议要求时再写回。
- **Write-allocate**：写缺失时是否先把目标行取入缓存。
- **Store buffer**：让核心不必等写入对整个层级可见；它与"脏行以后写回"是两个结构。

组合由微架构与内存类型决定：DRAM、持久内存与 MMIO 区域的缓存和排序属性可以完全不同。

## Cache coherence 不等于并发正确

协议只保证多核对**同一地址**副本的收敛规则；数据竞争是否合法、原子如何排序、happens-before 如何建立，由语言内存模型规定。有 coherence 不等于能免同步共享普通变量。

## 伪共享：症状与正确修法

两个线程写不同变量，但两者落在同一一致性单元内，缓存行便在核心间来回转移，即 false sharing。

错误修法——只给结构体加对齐，两个成员仍可能同行：

```cpp
struct alignas(64) BadFix {        // 对齐了整个结构体，
    std::atomic<std::uint64_t> a;  // 但 a 与 b 依然相邻
    std::atomic<std::uint64_t> b;
};
```

可靠做法是让每个热点独占一条 line（下例假设 line=64 字节，换平台要按实测值调整）：

```cpp
struct alignas(64) Counter {
    std::atomic<std::uint64_t> value{0};
};
Counter counters[2];   // sizeof=64：在 64 字节 line 的目标上不会同行
```

C++17 的 `std::hardware_destructive_interference_size` 只是实现给的参考值，可能不可用或低估复杂拓扑，需备回退并实测。

## 设备如何进入系统

现代机器不一定有共享的物理"总线"：CPU、内存控制器、PCIe root complex 与设备经分层、点对点或交换式互连通信；地址/数据/控制只是逻辑分类。

吞吐上限 = 有效位数 × 传输率 × lane 数 × 编码效率。引用须说明代际、lane 数、方向与是否 aggregate：Gbit/s 与 GB/s、单向与双向混写会错一个数量级。

## 轮询与中断是调度选择

**轮询**持续检查状态：延迟可控、实现简单，空闲时白烧 CPU。**中断**由设备通知：低负载高效，但每次都有上下文、缓存与调度开销。

高速网卡与 NVMe 常混合两者：中断只通知"有一批工作"，驱动在预算内轮询队列、批量处理并做 coalescing。不存在"键盘用中断、磁盘用 DMA"的互斥表。

## DMA 搬数据，CPU 仍负责控制

```text
驱动映射 buffer → 构造 descriptor、写入设备队列
  → 设备执行 DMA 读写 → 完成项 / 中断
  → 驱动校验、同步所有权、解除映射或复用 buffer
```

- 设备看到 DMA 地址，不保证等于 CPU 虚拟或物理地址；IOMMU 提供转换、隔离与 scatter/gather。
- 非 coherent 平台需显式 cache maintenance；coherent 平台也要遵守所有权与顺序。
- DMA 不是零成本：队列管理、中断/轮询、映射与错误处理仍归软件。

## MMIO 与访问顺序

MMIO 把设备寄存器映射到地址空间的特殊窗口，CPU 用 load/store 访问，但这些区域通常有不同于普通 RAM 的缓存与排序属性。驱动不能靠普通指针或 `volatile` 推导跨设备顺序，应使用 MMIO accessor、DMA API 与 barrier。

## 页缓存：多层缓存叠加

一次文件读取会穿过：应用 buffer → page cache → 块层与设备队列 → 控制器 cache → 持久介质。

CPU cache、TLB、page cache、buffer pool 与设备 cache 缓存的对象不同，持久化边界各异。`write()` 返回、进 page cache、设备确认、介质落盘是四个时刻；须按故障模型选 `fsync`、FUA 或 WAL。

### 实验：把访问模式和 I/O 分开测

构造相同数据与计算量的顺序、跨步、随机指针追逐实验，记录工作集、访问次数、编译选项并重复测量；`perf stat -r 5 -e cycles,instructions,cache-references,cache-misses ./benchmark` 依平台及权限可能不可用。对照两个线程修改同一缓存行与分离缓存行，分别核对结果和耗时。I/O 还需区分系统调用、page cache 与真实设备操作；`O_DIRECT` 有对齐与文件系统约束，不保证更快。

## 必须记住的结论

1. 缓存按 line 搬运数据，收益取决于局部性；工作集超容量或访问随机时须实测，不能套经验。
2. `AMAT` 只在单级、无请求重叠时成立；多级与乱序执行下只是定性工具。
3. 写策略由微架构与内存类型决定；store buffer 与脏行写回是两个机制。
4. coherence 只保证同一地址副本可见，不提供原子性；共享数据必须靠同步原语。
5. 修 false sharing 要让每个热点独占一条 line，而非给结构体加 alignas，改完须实测吞吐。
6. DMA 免的是逐字节拷贝，不是队列管理、映射与中断处理；非 coherent 平台需 cache 维护。
7. `write()` 只表示数据进了 page cache；持久化要 `fsync`/FUA，按故障模型选择。

> [!warning] 常见误区
> - 背固定延迟表，却不记录 CPU 型号、频率、NUMA 与工作集。
> - 给结构体整体加 `alignas(64)`，却让两个热点成员仍留在同一缓存行。
> - 把 coherence 当语言级线程安全，或用 `volatile` 代替原子与屏障。
> - 认为 DMA 绕过 CPU 就等于零成本，同时绕过 IOMMU 与一致性维护。
> - 把 `write()` 成功等同于落盘，或把 `O_DIRECT` 当默认更快。

## 练习

**第 1 题（动手）** 用同一规模数组写顺序、跨步与指针追逐微基准，记录编译选项、数据量、耗时与 miss，说明结果何时不可信。

> [!note]- 参考答案（第 1 题）
> 本机实测：Ryzen 7 8745HS，g++ 15.3.0，`-O2 -std=c++17`，256 MiB 数组，5 次取最小；miss 由 `perf stat -e cache-misses` 读取。
>
> | 模式 | 每次访问耗时 |
> | --- | --- |
> | 顺序 stride 1 | 0.15 ns/元素，约 53 GB/s |
> | stride 8（64 B） | 1.25 ns/行 |
> | stride 64（512 B） | 4.8 ns/行 |
> | 乱序指针追逐 | 106 ns/步 |
>
> 不可信的情形：数据量小于 LLC；循环被向量化或删除（需 volatile sink）；未预热；步长被预取器完全覆盖；有其他负载或迁移。

**第 2 题（机制）** 顺序扫描为何快于随机访问？命中率高是否一定意味着 I/O 快？

> [!note]- 参考答案（第 2 题）
> 顺序访问满足空间局部性与预取器的步长假设，一次 miss 取回的 line 被后续访问用满，TLB 与 DRAM 行缓冲也连续命中；随机访问每步都可能是新 miss 与 page walk，带依赖链时没有并行度。
>
> 命中率只是必要不充分条件：端到端 I/O 还受 page cache、调用次数、队列深度与排队影响，用 `strace -c` 与 `iostat -xz` 分项看。

**第 3 题（计算）** L1 为 32 KiB、8-way、line 64 B，地址 48 位，求 set 数、index 与 tag 位数；命中 4 周期、miss rate 5%、penalty 60 周期，按简化公式算 AMAT，并说明何时偏低。

> [!note]- 参考答案（第 3 题）
> sets = 32768 / (8 × 64) = 64 → index 6 位；offset 6 位；tag = 48 − 12 = 36 位。AMAT = 4 + 0.05 × 60 = 7 周期。
>
> 偏低的情形：penalty 取了理想值，未计 TLB miss、多级串联、DRAM 排队与缺页，也未计乱序重叠。

## 参考资料

- Intel, *IA-32 Architectures Optimization Reference Manual* — 适用酷睿/至强各代。
- AMD, *Software Optimization Guide for Family 19h* — 适用 Zen 3/4。
- Linux, *Dynamic DMA mapping* 与 *Memory barriers*（`Documentation/core-api/`）— 适用 5.x 及以后内核。
- `man 2 fsync`、`man 2 open`（`O_DIRECT` 对齐）、`man 1 perf-stat` — 以本机 man-pages 为准。

### 原文依据与学习路径

- [Intel 64 and IA-32 Optimization Reference Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel64-and-ia32-architectures-optimization.html)
- [Linux kernel: Dynamic DMA mapping](https://kernel.org/doc/html/next/core-api/dma-api.html)
- [Linux kernel memory barriers](https://kernel.org/doc/html/latest/core-api/wrappers/memory-barriers.html)
