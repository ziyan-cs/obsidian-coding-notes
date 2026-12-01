---
study_stage: backlog
review_due:
tags: [topic/algorithms]
---

# 排序算法

排序的难点不在写出六种算法，而在看清稳定性、最坏界、额外空间与键结构这四条约束。这篇给出比较模型的下界、各策略的核心不变量，以及标准库排序的定位。

## 先看它接在哪

- 前置：[数组与链表](<./01-Arrays and Linked Lists (数组与链表).md>)、[堆与 Top K](<./03-Heap and Top K (堆与 Top K).md>)、[二分查找](<./07-Binary Search (二分查找).md>)
- 向下延续：[回溯与状态空间搜索](<./09-Backtracking and State Space Search (回溯与状态空间搜索).md>)

## 排序前先定四件事

按哪个键、升序还是降序；相等键是否保持输入顺序，即稳定；数据能否全放内存、是否近乎有序、键是否在有限整数区间；要完整有序，还是第 k 个、前 k 个。稳定性能保留等键记录的原始顺序，不只用于多键排序：先按时间再按分数，第二次不稳定就会打乱第一次的成果。

## 比较模型为什么给出 Ω(n log n)

每次比较是决策树的一次分支，n! 种排列都要落到叶子上，树高至少 log2(n!) = Θ(n log n)，所以只靠比较的算法最坏做不到更快。下界约束的是最坏情况，不是每个输入：插入排序在有序数组上只需 n-1 次比较。它也不约束利用键结构的算法：计数排序直接拿键值当下标，代价从比较转移到值域 k。

## 插入排序：维护有序前缀

[0, i) 始终有序，把 a[i] 插到正确位置。内层遇到相等就停，相等元素不跨过彼此，稳定性来自"严格大于才移动"。最好 O(n)，平均与最坏 O(n²)，空间 O(1)。常数小，混合排序用它收尾小区间，std::sort 也如此。

## 归并排序：合并规则决定稳定性

递归排好两半，再线性合并；相等时取左半，稳定性就来自这一条。最坏 O(n log n)，常规数组版需 O(n) 缓冲；链表自底向上归并、原地重连节点可用 O(1) 辅助空间，递归链表归并仍需 O(log n) 调用栈；外部排序以它为骨架。合并时右侧 a[j] 小于左侧 a[i]，就与左侧剩余 mid-i 个元素构成逆序，顺带可统计逆序对。

## 快速排序：分区质量决定复杂度

选枢轴，把区间分成小于、等于、大于三段，再递归两侧；三路分区让重复键一次排除。

```text
[ < pivot ) [ == pivot ] [ 未处理 ) [ > pivot )
```

首元素作枢轴遇有序输入会退化为 O(n²)、栈深 O(n)；随机化只降低概率，不改上界。内省排序在深度超过 2 log n 时转堆排序，把最坏钉回 O(n log n)。快排不稳定。

## 堆排序：原地的最坏界

自底向上建最大堆 O(n)，再反复把堆顶换到末尾、缩小堆、下沉新堆顶，n 次 O(log n) 调整得到全序。空间 O(1)、最坏 O(n log n)，适合内存紧且不能赌概率的场合；缓存不友好，通常慢于 std::sort，且不稳定。

## 计数、基数与桶

计数排序要求键在 [0, k)：统计频次、前缀和定位、逆序回填；逆序加递减槽位保证稳定，时间空间都是 O(n+k)。k 是值域宽度，远大于 n log n 时反而更差。基数排序逐位稳定排序，LSD 从低位起，O(d(n+b))；某一趟不稳定，前面几趟就白做。桶排序依赖均匀分布，退化时最坏 O(n²)。

## 复杂度对照

| 算法 | 平均 | 最坏 |
| --- | ---: | ---: |
| 插入排序 | O(n²) | O(n²) |
| 归并排序 | O(n log n) | O(n log n) |
| 快速排序 | O(n log n) | O(n²) |
| 堆排序 | O(n log n) | O(n log n) |
| 计数排序 | O(n+k) | O(n+k) |
| 基数排序 | O(d(n+b)) | O(d(n+b)) |

| 算法 | 额外空间 | 稳定 |
| --- | ---: | :---: |
| 插入排序 | O(1) | 是 |
| 归并排序 | O(n) | 是 |
| 快速排序 | 期望 O(log n) | 否 |
| 堆排序 | O(1) | 否 |
| 计数排序 | O(n+k) | 是 |
| 基数排序 | O(n+b) | 是 |

递归栈计入空间；快排的期望空间依赖随机枢轴等模型，最坏为 O(n)。数组归并排序表中含 O(n) 缓冲与 O(log n) 栈。

## 工程中为什么用 std::sort

libstdc++ 的 std::sort 是内省排序：小区间插入排序收尾、快排分区为主（三数取中）、超深转堆排，C++20 要求 O(N log N) 次比较，不稳定。std::stable_sort 用归并，有缓冲 O(N log N)，否则 O(N log²N)。只要第 k 个用 nth_element，平均 O(N)；要前 k 个有序用 partial_sort，O(N log k)。

## 比较器必须是 strict weak ordering

要求 comp(x, x) 为假、comp(x, y) 与 comp(y, x) 不同时为真、小于传递、不可比也传递。写 a <= b 会让相等元素互"小于"，属未定义行为。NaN 与任何值不可比，须先过滤；按原始下标 tie-break 可确保结果保留原键相等元素的输入顺序，但它改变了比较器的等价关系，并不使排序算法本身变稳定。

## C++20 实测

```cpp
// g++ -std=c++20 -O2 -Wall -Wextra sort_demo.cpp -o sort_demo
#include <algorithm>
#include <cassert>
#include <cstddef>
#include <iostream>
#include <vector>

struct Item {
    int key;
    int seq;  // 原始下标，校验稳定性
};

// 插入排序：[0, i) 为有序前缀
void insertion_sort(std::vector<Item>& a) {
    for (std::size_t i = 1; i < a.size(); ++i) {
        Item cur = a[i];
        std::size_t j = i;
        while (j > 0 && a[j - 1].key > cur.key) {  // 严格大于才后移
            a[j] = a[j - 1];
            --j;
        }
        a[j] = cur;
    }
}

// 归并：相等取左以稳定，并返回逆序对数
long long merge_sort(std::vector<Item>& a, std::vector<Item>& buf,
                     std::size_t lo, std::size_t hi) {
    if (hi - lo < 2) return 0;
    std::size_t mid = lo + (hi - lo) / 2;
    long long inv = merge_sort(a, buf, lo, mid) + merge_sort(a, buf, mid, hi);
    std::size_t i = lo, j = mid, k = lo;
    while (i < mid && j < hi) {
        if (a[j].key < a[i].key) {
            inv += static_cast<long long>(mid - i);  // 右侧小于左侧剩余
            buf[k++] = a[j++];
        } else {
            buf[k++] = a[i++];  // 相等取左，稳定
        }
    }
    while (i < mid) buf[k++] = a[i++];
    while (j < hi) buf[k++] = a[j++];
    std::copy(buf.begin() + static_cast<std::ptrdiff_t>(lo),
              buf.begin() + static_cast<std::ptrdiff_t>(hi),
              a.begin() + static_cast<std::ptrdiff_t>(lo));
    return inv;
}

bool stable_sorted(const std::vector<Item>& a) {
    for (std::size_t i = 1; i < a.size(); ++i) {
        if (a[i].key < a[i - 1].key) return false;
        if (a[i].key == a[i - 1].key && a[i].seq < a[i - 1].seq) return false;
    }
    return true;
}

int main() {
    std::vector<Item> base{{3, 0}, {1, 1}, {3, 2}, {2, 3}, {1, 4}, {3, 5}, {2, 6}};

    auto a = base;
    insertion_sort(a);
    assert(stable_sorted(a));

    auto b = base;
    std::vector<Item> buf(b.size());
    long long inv = merge_sort(b, buf, 0, b.size());
    assert(stable_sorted(b));

    long long brute = 0;
    for (std::size_t i = 0; i < base.size(); ++i)
        for (std::size_t j = i + 1; j < base.size(); ++j)
            if (base[j].key < base[i].key) ++brute;
    assert(inv == brute && inv == 9);

    auto s = base;
    std::stable_sort(s.begin(), s.end(),
                     [](const Item& x, const Item& y) { return x.key < y.key; });
    assert(stable_sorted(s));
    std::sort(s.begin(), s.end(),
              [](const Item& x, const Item& y) { return x.key < y.key; });
    for (std::size_t i = 1; i < s.size(); ++i) assert(!(s[i].key < s[i - 1].key));

    std::vector<int> kth{9, 4, 7, 1, 8, 2, 6};
    const std::size_t k = 3;
    std::nth_element(kth.begin(), kth.begin() + static_cast<std::ptrdiff_t>(k),
                     kth.end());
    assert(kth[k] == 6);
    for (std::size_t i = 0; i < k; ++i) assert(!(kth[k] < kth[i]));
    for (std::size_t i = k + 1; i < kth.size(); ++i) assert(!(kth[i] < kth[k]));

    std::cout << "inversions=" << inv << " kth=" << kth[k]
              << " all assertions passed\n";
}
```

本机 GCC 15.3.0 编译运行，输出：

```text
inversions=9 kth=6 all assertions passed
```

## 必须记住的结论

1. Ω(n log n) 只约束"仅靠两两比较、看最坏情况"的算法；键在 [0, k) 时计数排序可到 O(n+k)。
2. 稳定性是实现属性：归并相等取左、插入严格大于才移动；常见原地快排与堆排不稳定；以原下标 tie-break 能得到原键的稳定次序，但算法本身的稳定性保证不变。
3. 快排平均 O(n log n)、最坏 O(n²) 且栈深 O(n)；工程上靠随机枢轴加内省深度上限兜底。
4. 归并最坏 O(n log n) 且稳定，代价是 O(n) 缓冲；链表与外部排序是它的强项。
5. 计数排序的 k 是值域宽度，k 远大于 n log n 时反而更慢；基数排序每趟必须稳定，32 位整数按 8 位一轮共 4 轮。
6. 只要第 k 个或前 k 个时，不要为此全排：nth_element 平均 O(N)，partial_sort 为 O(N log k)。

> [!warning] 常见误区
> - 以为 std::sort 稳定，或以为 stable_sort 一定更慢。
> - 比较器写成 `a <= b`，或对含 NaN 的浮点数组直接排序。
> - 认为随机枢轴消除了 O(n²) 最坏情况；随机化只改概率，不改上界。
> - 把计数排序当成"总是 O(n)"，忽略值域 k 与 O(n+k) 空间。
> - 把"原地"理解为零空间，漏掉递归栈；快排最坏栈深 O(n)。

## 练习

**第 1 题（动手）** 把归并的 `a[j].key < a[i].key` 改成 `<=`，把插入的 `>` 改成 `>=`，分别运行并记录哪条断言失败，解释原因。

> [!note]- 参考答案（第 1 题）
> 两处都会让 `stable_sorted` 断言失败（实测 exit 134）。归并改 `<=` 后相等时取右半，右半元素跨到左半相等元素之前，seq 逆序；插入改 `>=` 后相等元素继续后移，当前元素插到同键元素之前。
>
> 恢复严格比较即可；stable_sort 不受影响，std::sort 不保证相等元素次序。

**第 2 题（机制）** 比较模型下界为什么不阻止计数排序 O(n+k)？快排随机化后最坏是多少，为什么？

> [!note]- 参考答案（第 2 题）
> 下界假设算法只读取比较结果，n! 种排列需要 log2(n!) 次比较。计数排序直接拿键值当下标，一次写入就确定最终位置，信息不来自比较；代价是键要可映射到有限区间，并付出 O(k) 空间。
>
> 随机化只让极端枢轴成为小概率事件，期望 O(n log n)；固定输入仍有非零概率退化，最坏 O(n²)。消除最坏要靠深度上限转堆排。

**第 3 题（选型）** 100 万条记录，键为 0 到 255 的整数且要求稳定，选什么？键换成完整 32 位整数呢？

> [!note]- 参考答案（第 3 题）
> 第一种用计数排序：k=256，时间与空间都是 O(n+256)，前缀和加逆序回填保证稳定，比 stable_sort 少一个 log 因子。
>
> 第二种计数排序要 2³² 个计数器，不可行；改用 LSD 基数排序，8 位一轮共 4 轮，O(4(n+256))，稳定，缓冲 O(n+256)。不需要稳定时 std::sort 也够。

## 参考资料

- Cormen 等，*Introduction to Algorithms*，4th ed.，第 2、6、7、8 章。
- ISO/IEC 14882:2020，[alg.sorting]——排序算法复杂度与比较器要求。
- cppreference：`std::sort`、`std::stable_sort`、`std::nth_element`（C++20）。
- libstdc++ `bits/stl_algo.h`，本机 GCC 15.3.0。
