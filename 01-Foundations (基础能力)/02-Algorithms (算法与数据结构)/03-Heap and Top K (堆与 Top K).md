---
study_stage: backlog
review_due:
tags: [topic/algorithms, topic/data-structures]
---

# 二叉堆与 Top-K 选择

堆用一条偏序换取极值的高效维护：根是极值，增删只沿一条根到叶的路径修补。Top-K 正是它的用途：只关心最大的 $k$ 个时，不必把 $n$ 个排好。下面说清形状与序为何成对、上滤下滤的比较次数、建堆为何 $O(n)$，以及 Top-K 怎么选。

## 先看它接在哪

- 前置：[数组与链表](<./01-Arrays and Linked Lists (数组与链表).md>)（下标算术）、[栈、队列与哈希](<./02-Stack Queue and Hashing (栈队列与哈希).md>)（容器适配器）。
- 对照：[排序算法](<./08-Sorting Algorithms (排序算法).md>)。
- 向下延续：[树遍历与路径](<./04-Tree Traversal and Paths (树遍历与路径).md>)、[二叉搜索树](<./05-Binary Search Trees (二叉搜索树).md>)（更强的序）、[图、并查集与最短路](<./06-Graphs Union Find and Shortest Paths (图并查集与最短路).md>)（Dijkstra 用堆取最近点）。

## 堆序、完全二叉树与下标

两个条件缺一不可。**完全二叉树**除最后一层外全满、最后一层靠左连续，于是非空树按边计的树高恰为 $\lfloor \log_2 n \rfloor$，节点按层序正好填满数组前 $n$ 格，没有空洞。**堆序**要求父节点不小于（最大堆）或不大于（最小堆）自己的孩子，只约束父子，不约束兄弟。

"没有空洞"让下标可以算出来：`parent = (i-1)/2`、`left = 2*i+1`、`right = 2*i+2`。$d$ 叉堆（$d\ge2$）的下标为 `parent=(i-1)/d`、`child=d*i+1..d*i+d`；非空时按边计高度是 $\lfloor\log_d((d-1)(n-1)+1)\rfloor$。每层在至多 $d$ 个孩子中选极值。由此读根 $O(1)$、插入与删顶各 $O(\log n)$，唯独建堆能到 $O(n)$。

堆序远弱于搜索树序：第 $k$ 位不含"第 $k$ 小"，查值只能线性扫描；"部分有序"指根到叶的链单调，不是分段有序。

## 上滤、下滤与建堆的 $O(n)$

插入把新元素放到末尾，与父比较、逆序就交换，直到不再逆序，即上滤，每层一次比较、至多 $\lfloor \log_2 n \rfloor$ 次。删除堆顶把末尾元素搬到根，与较大的孩子比较并交换，直到孩子都不更大，即下滤，每层至多两次键比较（一个孩子时一次）；实际次数取决于形状和提前停止，不能断言恰好两倍。

建堆可原地完成：从最后一个非叶节点 $\lfloor n/2 \rfloor - 1$ 起向前逐个下滤，即 Floyd 建堆。按"$n$ 次 × $\log n$"估得 $O(n\log n)$，那是把深树当普遍情况。高度至少为 $h$ 的节点至多 $\lfloor n/2^h\rfloor$ 个。把每节点的高度按层累加，全部下滤层数至多 $\sum_{h\ge1}\lfloor n/2^h\rfloor<n$，每层至多两次键比较，故比较次数小于 $2n$。对固定 $d$，按相同方法逐层累加得到线性建堆；逐个 `push` 建堆最坏 $\Theta(n\log n)$，并非所有输入都达到该界。

## Top-K：三条路怎么选

取最大的 $k$ 个，先答三问：输入是流还是可随机访问的数组？输出要不要有序？能否接受最坏 $O(n^2)$？

- 全排序：比较排序通常为 $O(n\log n)$，输出全序；需要全序时是直接选择，但并非唯一合理方案。
- 大小为 $k$ 的小根堆：令 $m=\min(k,n)$，扫描与输出有序结果总计 $O(n\log(m+1)+m\log(m+1))$、$O(m)$ 空间，单遍，适配数据流；$k=0$ 直接返回空。
- `nth_element`：平均 $O(n)$，可原地，输出前 $k$ 个无序，最坏 $O(n^2)$。

小根堆够用，因为堆顶是候选里最小的，即"进前 $k$ 名的门槛"：新值超过门槛才可能入榜，此时弹出堆顶、压入新值，否则一次比较就丢弃。不变量：处理完前缀 $a[0..i]$ 后，堆内是其中最大的 $\min(k,i+1)$ 个。

在键互异且顺序随机的模型下，前 $k$ 个后的第 $i$ 个入榜概率为 $k/i$，期望替换次数约 $k\ln(n/k)$；每次替换还需一次 pop 和一次 push，比较数取决于实现，不能把估算当实测。输出有序还需弹出并排序候选。

`std::priority_queue<T>` 默认最大堆，第三参数写 `std::greater<T>` 才是最小堆；比较器描述"谁的优先级更低"，写反不报错只给反序。适配器不暴露迭代器，不能改键也不能删元素。Dijkstra 一类需要更新的算法改用重复入堆：松弛成功就压入新条目，弹出时键已过期就丢弃，空间上界是边数；真要改键则用 `make_heap` 系列维护裸数组，另存值到下标表。

## 最小可运行实现

```cpp
// 编译: g++ -std=c++20 -O2 -Wall heap_demo.cpp -o heap_demo
#include <algorithm>
#include <cassert>
#include <functional>
#include <iostream>
#include <queue>
#include <vector>

void sift_down(std::vector<int>& a, std::size_t i) {
    const std::size_t n = a.size();
    for (;;) {
        std::size_t top = i;
        const std::size_t l = 2 * i + 1;
        const std::size_t r = l + 1;
        if (l < n && a[l] > a[top]) top = l;
        if (r < n && a[r] > a[top]) top = r;
        if (top == i) return;
        std::swap(a[i], a[top]);
        i = top;
    }
}

void build_heap(std::vector<int>& a) {          // 从最后一个非叶节点起下滤
    for (std::size_t i = a.size() / 2; i-- > 0;) sift_down(a, i);
}

std::vector<int> top_k_largest(const std::vector<int>& a, std::size_t k) {
    std::priority_queue<int, std::vector<int>, std::greater<int>> heap;
    for (int x : a) {
        if (heap.size() < k) { heap.push(x); continue; }
        if (k != 0 && x > heap.top()) { heap.pop(); heap.push(x); }
    }
    std::vector<int> out;
    while (!heap.empty()) { out.push_back(heap.top()); heap.pop(); }
    std::reverse(out.begin(), out.end());       // 弹出升序，反转得降序
    return out;
}

int main() {
    std::vector<int> a{3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5};
    build_heap(a);
    assert(std::is_heap(a.begin(), a.end()) && a.front() == 9);

    const std::vector<int> top3 = top_k_largest(a, 3);
    assert((top3 == std::vector<int>{9, 6, 5}));
    assert(top_k_largest(a, 0).empty());
    assert(top_k_largest(a, 99).size() == a.size());   // k > n 时截断

    std::cout << "heap_top=" << a.front() << " top3:";
    for (int x : top3) std::cout << ' ' << x;
    std::cout << '\n';
}
```

本机 `g++ 15.3.0 -O2` 实测输出：

```text
heap_top=9 top3: 9 6 5
```

边界：`k=0` 返回空，`k>=n` 退化为全排序；重复值按多重集处理，"去重 Top-K"须先定义语义。

## 堆的其他应用

- 合并 $k$ 个有序序列：堆保存每路当前候选，处理 $N$ 个元素需 $O(N\log(k+1))$。
- 数据流中位数：最大堆保存较小一半、最小堆保存较大一半，维持两堆大小差不超过 1。
- 任务调度用优先队列选择候选，但取消、优先级更新及公平性需额外设计。

## Quickselect 与堆排序

Quickselect 用 partition 把枢轴放到最终位置，只进入含目标下标的一侧。随机枢轴下期望比较是 $n$ 的线性函数，常数随 $k/n$ 变（中位数约 $3.4n$，Floyd–Rivest 约 $1.5n$），最坏仍 $O(n^2)$。`std::nth_element` 只承诺指定位置的元素与排序后同位、之前者不大于之后者，两侧内部无序，标准只要求平均 $O(n)$。重排输入，`const` 数据需先拷贝。

堆排序是建堆 $O(n)$ 加 $n$ 次取最大，共 $\Theta(n\log n)$，最坏同界，原地。代价是每次取顶都要把末尾搬到根再下滤，访存跨层、分支难料，交换打乱相等元素次序，故不稳定；`std::sort` 走 introsort，普遍更快。堆排的价值在"最坏 $O(n\log n)$ 加 $O(1)$ 额外空间"。

## 必须记住的结论

1. 堆 = 完全二叉树 + 父子单调，只保证根是极值，查任意值仍 $O(n)$。
2. 非空二叉堆按边计高 $\lfloor \log_2 n \rfloor$；$d$ 叉堆高度见上式，下滤每层至多 $d$ 次键比较。
3. 插入上滤至多 $\lfloor \log_2 n \rfloor$ 次比较，删顶下滤至多 $2\lfloor \log_2 n \rfloor$ 次。
4. 自底向上建堆 $O(n)$，二叉时比较不超过 $2n$，依据按高度逐层计数；逐个插入建堆最坏是 $\Theta(n\log n)$。
5. 取最大 $k$ 个可用大小为 $k$ 的小根堆；令 $m=\min(k,n)$，扫描与输出排序共 $O(n\log(m+1)+m\log(m+1))$、$O(m)$ 空间，按需求与排序或选择比较。
6. `nth_element` 平均 $O(n)$、最坏 $O(n^2)$，只保证第 $k$ 位与划分性质，并重排输入。
7. 堆排序 $\Theta(n\log n)$ 最坏、原地、不稳定，常数不如 introsort。

> [!warning] 常见误区
> - 把堆当"大致有序"，在其数组上二分查找：父子单调不蕴含分段有序。
> - 用 $n$ 次 `push` 建堆并声称最坏 $O(n)$：最坏是 $\Theta(n\log n)$。
> - 找最大 $k$ 个先建大根堆再弹 $k$ 次：空间 $O(n)$，流式不可用。
> - 以为 `greater` 比较器表示"更大优先"：它给出最小堆。
> - 以为 `nth_element` 后前 $k$ 个有序：只有第 $k$ 位到位。

## 练习

**第 1 题（动手）** 用本文的 `build_heap` 与 `top_k_largest`，补出 `k=0`、`k>n`、含重复值、全相等四组输入，各与 `std::sort` 结果对照断言；再统计建堆比较次数与 $n$ 之比。

> [!note]- 参考答案（第 1 题）
> 对照写法：拷贝排序后取末尾 $\min(k,n)$ 个反转，逐元素比对。
>
> 比较次数在 `sift_down` 的有效孩子键比较处加计数器；具体次数取决于输入，单次测量不能证明渐近复杂度。

**第 2 题（机制）** 自底向上建堆为什么是 $O(n)$？换成 4 叉堆，上界是多少，为什么 $d$ 不是越大越好？

> [!note]- 参考答案（第 2 题）
> 二叉堆高度至少 $h$ 的节点至多 $\lfloor n/2^h\rfloor$，按层求和得下滤层数小于 $n$，每层至多两次键比较，总计小于 $2n$。
>
> 4 叉堆每层最多 4 次键比较，树更浅；固定叉数的自底向上建堆仍为 $O(n)$。最优叉数依赖工作负载、实现和缓存，应基准测试，不能断言固定值最好。

**第 3 题（计算）** $n=10^6$、$k=1000$，估小根堆 Top-K、`nth_element` 与全排序的比较次数量级；若 $k=5\times10^5$ 结论怎么变？

> [!note]- 参考答案（第 3 题）
> 随机互异输入下，$k=1000$ 的期望替换次数约 $1000\ln 1000\approx6908$；$k=500000$ 时约 $500000\ln2\approx346574$。各替换包含 pop 和 push，具体比较次数由实现决定。`nth_element` 平均线性但结果未排序；有序输出还需排序选出的元素。

## 参考资料

- Cormen 等，*Introduction to Algorithms*, 4th ed., Ch. 6 "Heapsort"——建堆 $O(n)$ 证明与堆排界。
- ISO/IEC 14882:2020，`[alg.nth.element]`、`[alg.heap.operations]`——复杂度以标准为准。
- Floyd, "Algorithm 245: Treesort 3", *CACM* 7(12), 1964——Floyd 建堆出处。
