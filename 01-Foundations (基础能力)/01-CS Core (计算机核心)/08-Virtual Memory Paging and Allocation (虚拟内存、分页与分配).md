---
study_stage: backlog
review_due:
tags: [topic/resource-management, topic/systems]
---

# 虚拟内存、分页与分配

`malloc(1GB)` 立刻返回成功，`ps` 里 RSS 却只有几 MB——这不是"内存泄漏"，也不是"系统骗人"，而是虚拟内存把**地址**与**物理页**拆成了两件事。这一篇把这条链走一遍：虚拟地址 → VMA → 页表 → TLB → 物理页。

## 先看它接在哪

- 前置：[计算机系统总览](<./01-Computer System Overview (计算机系统总览).md>)（地址与分层）、[数据表示](<./02-Data Representation (数据表示).md>)（地址是定宽整数）。
- 后续：[文件系统与存储](<./09-File Systems and Storage (文件系统与存储).md>)、缓存与性能相关笔记。

## 契约：地址连续 ≠ 物理连续 ≠ 已分配

虚拟内存给每个进程独立地址空间，提供四件事：隔离、按页权限、稀疏映射、按需分配。三条推论：

1. 虚拟地址连续，物理页可以散落在任意页框。
2. "已映射"不等于"已在 RAM"：可能在文件里、可能在 swap、也可能还没有物理页。
3. 同一物理页可被多个地址空间映射（共享库、`mmap` 共享、COW）。

## 一次访问经过什么

```mermaid
flowchart TD
    A[虚拟地址] --> B{TLB 命中?}
    B -->|命中| F[物理页框 + 权限]
    B -->|未命中| C[页表遍历]
    C --> D{映射存在且权限允许?}
    D -->|否| E[page fault]
    D -->|是| F
    E --> G[内核修复：分配/装入/COW 或报错]
    G --> F
```

- **VMA**（虚拟内存区域）描述"这一段地址的权限、用途与后备对象"，例如可执行段、堆、栈、匿名映射、文件映射。
- **页表**给到页级映射与权限位（present、读写、用户/内核、执行禁止等）。
- 两者不能互相替代：VMA 是粗粒度的"这段能做什么"，页表是细粒度的"这一页在哪"。

## 缺页不是一种故障

| 类型 | 触发 | 需要存储 I/O |
| --- | --- | --- |
| 匿名页首次访问 | 延迟分配 | 否（映射到零页或新页） |
| 写时复制 | 写共享只读页 | 否（复制内存页） |
| 文件页未缓存 | 读映射文件 | 是（major fault） |
| 权限不符 | 写只读页、执行不可执行页 | 否，直接 SIGSEGV |

所以"缺页"既可能是正常分配，也可能是崩溃信号。区分看类型与权限。

## 分配链：从 `new` 到物理页

```text
new / malloc
  → 用户态 allocator（arena、size class、空闲链表）
  → brk 或 mmap 向内核申请虚拟映射
  → 首次触碰时分配物理页
  → 内核伙伴系统提供 2 的幂次页块
```

`free` 通常先把块还给用户态分配器，**不保证立刻归还操作系统**；因此 `VmSize`、RSS 与 allocator 统计三者可以长期不一致。

大块连续物理内存的需求（DMA 等）取决于设备能力、scatter-gather 与 IOMMU，不能一概而论；长期大块连续可用 CMA 等机制。

## 回收与压力

内存紧张时，内核按"代价"选择回收对象：

- 干净文件页 → 直接丢弃，需要时重读；
- 脏页 → 先回写；
- 匿名页 → 需要 swap 才能换出。

回收跟不上分配时，任务进入 direct reclaim；再严重会触发 OOM 处理。具体回收算法随内核版本与配置变化（例如是否启用 Multi-Gen LRU 取决于 `CONFIG_LRU_GEN`），**不要把某一版的实现当通用事实**。

### 三个常被忽略的细节

- **大页**：透明大页（THP）把多个 4 KiB 页合并映射，减少 TLB 缺失；是否启用、`madvise` 还是 `always`，取决于内核配置与发行版默认，不要假设一定开启。
- **ASID / PCID**：地址空间标识让切换地址空间时不必整表刷 TLB；是否使用由 CPU 特性与内核决定。
- **回收的具体算法**：`folio`、活跃/非活跃链表、多代 LRU（`CONFIG_LRU_GEN`）都属于实现细节，随版本变化；能稳定依赖的是"干净页可丢弃、脏页需回写、匿名页需 swap"这三条。

## 局部性：跨页步长

页大小以系统为准（x86-64 常见 4 KiB）。若页 4 KiB、`int` 4 字节，跨页步长约为 1024 个 `int`。顺序访问与跨页访问的差距，主要来自 TLB 与 cache 的行为，而不是"数组变慢了"。

可用工具：

```bash
cat /proc/$$/maps
cat /proc/$$/smaps_rollup
perf stat -e page-faults,minor-faults,major-faults -- ./program
```

## 动手验证（Linux 6.18.57）

```c
// 完整程序：先写 1 个字节，再触碰全部字节
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static void show(const char *tag) {
    FILE *f = fopen("/proc/self/status", "r");
    char line[256];
    while (fgets(line, sizeof line, f))
        if (strncmp(line, "VmSize:", 7) == 0 || strncmp(line, "VmRSS:", 6) == 0)
            printf("%s%s", tag, line);
    fclose(f);
}

int main(void) {
    show("before  ");
    char *p = malloc(100UL << 20);
    volatile char *observed = p;  // 防止优化器删除实验写入
    if (!p) return 1;
    show("after malloc ");
    observed[0] = 1;
    show("after touch  ");
    for (size_t i = 0; i < (100UL << 20); ++i) observed[i] = 1;
    show("after all writes ");
    free(p);
    return 0;
}
```

旧版使用 `memset` 的未优化构建曾观测到下表；原写入在 `-O2` 下可被全部消除，本版使用 volatile 写入以保留观察。数值随环境变化：

| 时刻 | VmSize | VmRSS |
| --- | ---: | ---: |
| 起始 | 2664 kB | 1612 kB |
| malloc 之后 | 105068 kB | 1812 kB |
| 写 `p[0]` 之后 | 105068 kB | 1812 kB |
| 全量写入之后 | 105068 kB | 104212 kB |

地址空间在 malloc 时就到位；物理页要等真正写入才逐页驻留。单页 RSS 变化可能被采样与其他运行时活动掩盖，不保证每次都可见。
`free` 之后 `VmSize` 可能不下降——内存还留在 allocator 手里。

### 物理分配与碎片

伙伴系统按二的幂阶管理物理页；需要单块物理连续内存的分配可能因外部碎片失败，即使总空闲页足够。SLUB 等在页之上复用内核对象。DMA 是否需要物理连续取决于设备、scatter-gather、IOMMU 和 API；大页可扩大 TLB 覆盖，也可能增加内部碎片和整理成本。现代 Linux 的 Multi-Gen LRU 是否启用取决于配置和运行状态，不可假设。

## 必须记住的结论（含适用条件）

1. **虚拟地址连续 ≠ 物理连续 ≠ 已分配**（按需分配与 COW 下尤其如此）。
2. **VMA 管权限与用途，页表管页级映射**，两者不能互相替代。
3. **缺页有多种**：匿名首访、COW、文件页 major fault、权限错误；只有后者是故障。
4. **`free` 不保证归还内核**；看 RSS 与 allocator 统计要分开看。
5. **回收算法与 LRU 变体随内核版本变化**；只能按 `CONFIG_*` 与 `/proc` 实际观察。

## 常见误区

> [!warning] 常见误区
> - 认为 `malloc` 成功就占用了同等物理内存。
> - 认为"缺页"一定是坏事或一定读磁盘。
> - 认为 `free` 后 RSS 必然立刻下降。
> - 把某版内核的回收算法（如 Clock）当成所有 Linux 的事实。

## 练习

1. 复现上面的实验，记录三次 `VmSize`/`VmRSS`，解释每一段变化。
2. 一个进程 RSS 不高却被 OOM 杀掉，可能有哪些原因？
3. `fork` 之后子进程立刻 `exec`，为什么比"子进程继续跑"便宜？若继续跑，代价出现在哪一步？

> [!note]- 参考答案（第 1 题）
> `VmSize` 反映虚拟地址范围，malloc 后增加；`VmRSS` 只统计已驻留物理页，touch 后约增一页；`free` 未必缩减 `VmSize`。

> [!note]- 参考答案（第 2 题）
> 可能是 overcommit 与 cgroup 限额、页缓存计入、共享映射、或分配峰值触发 OOM killer；单看 RSS 会漏。

> [!note]- 参考答案（第 3 题）
> `exec` 直接替换地址空间，几乎不复制页；继续跑会在写入时逐页 COW，产生大量缺页与内存增长。

## 参考资料

- `man 3 malloc`、`man 2 mmap`、`man 5 proc`（`/proc/pid/status` 的 `VmSize/VmRSS`）
- Linux 内核文档：`Documentation/admin-guide/mm/`（回收与 LRU 相关章节，随版本变化）
- Intel SDM 第 3 卷（分页与 TLB 的架构描述）
- 实测环境：Linux 6.18.57，x86-64；页大小与 allocator 行为需按机器复核

### 原文依据与学习路径

- [Linux Page Tables](https://docs.kernel.org/mm/page_tables.html)
- [Linux Multi-Gen LRU](https://docs.kernel.org/mm/multigen_lru.html)
- [Linux Memory Management](https://docs.kernel.org/admin-guide/mm/index.html)
