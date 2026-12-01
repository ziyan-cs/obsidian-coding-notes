---
study_stage: backlog
review_due:
tags: [topic/algorithms]
---

# 贪心与滑动窗口

贪心和滑动窗口都不回退：一个在决策上一去不返，一个在区间上只向右收缩。但两者成立的理由不同——贪心要交换论证证明"这一步不排除最优解"，滑动窗口要约束随边界单调变化。这篇给出可写下来的证明、排序键选错的反例，以及单调队列与双指针补上的短板。

## 先看它接在哪

- 前置：[排序算法](<./08-Sorting Algorithms (排序算法).md>)（贪心前置）、[数组与链表](<./01-Arrays and Linked Lists (数组与链表).md>)（窗口在连续存储上滑动）。
- 后续：[一维动态规划](<./10-One Dimensional Dynamic Programming (一维动态规划).md>)（写不出交换论证时的退路）、[字符串与位运算](<./15-String and Bit Algorithms (字符串与位运算).md>)。

## 贪心成立的两块地基

每步取局部最优并承诺不再更改，要求两个性质同时成立。**贪心选择性质**指存在某个最优解包含当前选择；**最优子结构**指选定后剩余问题与原问题同型。前者保证这一步不亏，后者让归纳接上。

常见证明形态包括：交换论证（替换最优解首项，仍可行且不变差）、领先不变量（前缀不劣）、归纳切分。三者都在回答同一问题：这一步会不会把更优解挡在门外；答不上来就构造反例。

## 交换论证：活动选择为什么按结束时间排

问题：选最多互不重叠的区间。按结束时间升序，依次取与上一个不冲突者。命题：贪心结果等于最优值。

1. 记排序后第一个区间为 $g$，任一最优解按结束时间升序为 $o_1,\dots,o_k$。
2. 因 $g$ 结束最早，$g.\text{end}\le o_1.\text{end}$。
3. 用 $g$ 替换 $o_1$：$o_2$ 起的区间起点不早于 $o_1.\text{end}$，故也不早于 $g.\text{end}$，替换后仍互不重叠，大小不变。
4. 于是存在以 $g$ 开头的最优解，第一步安全；删去 $g$ 后剩余区间都从 $g.\text{end}$ 之后开始，是同类更小实例，归纳得证。

关键是第 3 步：可行性只由"结束得够早"决定，最早结束把可用尾部留得最长；换成"起点最早"就没有这句不等式。端点约定也要先定：半开区间用 $s\ge\text{last\_end}$，闭区间用 $s>\text{last\_end}$。

## 靠前排序的局限

按起点排序最直觉，也最容易错。反例 $[0,10],[1,2],[3,4]$：先取 $[0,10]$ 与后两个都冲突，得 1；最优取后两个，得 2。起点早只说明开始得早，不代表占用短。

按长度排序同样错：$[0,4],[3,5],[4,8]$ 中最短的 $[3,5]$ 两侧都冲突，取它后只剩 1 个，最优是 $[0,4]$ 加 $[4,8]$。

判据是排序键能否刻画**选它之后剩余可行域的大小**，且能用交换论证写出来；结束时间满足，起点与长度不满足。

## 排序后扫描：合并与覆盖

合并区间（闭区间语义）按起点排序，维护当前段 $[l,r]$：新起点不大于 $r$ 时并入且右端取 $\max(r,e)$（不能直接赋 $e$，否则被包含的区间会改小右端），否则输出并另起一段。跳跃游戏维护最远可达 $farthest=\max(farthest,i+a_i)$，$i>farthest$ 即断点；求最少跳数时按层维护"本层右边界"与"下一层最远"，走到边界才加一步，本质是 BFS 分层。

## 滑动窗口成立的条件

窗口 $[left,right]$ 随 $right$ 右扩，约束被破坏时移动 $left$ 收缩。线性时间来自摊还：两端各最多前进 $n$ 次，总移动 $2n$，与嵌套循环无关。

成立需要两个前提：状态可增量维护（加减元素都能 $O(1)$ 更新计数与和），以及**单调性**（收缩方向唯一，并确保被排除的候选不可能优于已记录答案）。全正数组中扩张只会让和变大，"和不小于阈值"的收缩方向明确；含负数时单调性消失，收缩可能跨过最短解，应改用前缀和加哈希或单调队列。

固定长度 $k$：加入右端，超长移除左端，恰为 $k$ 时更新答案；$k=0$ 与 $k>n$ 返回空。

最小覆盖子串：维护目标频次 need、窗口频次与已满足的种类数；覆盖后收缩并更新最短答案。目标有重复字符时不能只用集合。

## 单调队列：窗口极值

计数与和可增量维护，最大值不行：新元素会淘汰一批旧候选，无法用单个变量概括。单调队列存下标，队内下标递增、值单调不增。右移时从队尾弹出所有不大于新值的元素（更早过期且更小，永不再成为答案），队首超出左界时弹出。每个下标进出各一次，均摊 $O(1)$。

存下标而非值，因为要靠下标判断过期。

## 双指针：同向与相向

同向双指针用快指针探查、慢指针维护合法前缀，适合原地删除、去重、移动零。相向双指针要求有序：两数之和若当前和小于目标，左端右移；大于目标时右端左移。每步排除一整批候选，所以是 $O(n)$。

前提仍是单调性：被跳过的候选必须能一句话证明不可能更优。

## 实测：三个模板与断言

```cpp
// 完整示例：区间调度、无重复子串、单调队列求窗口最大值
#include <algorithm>
#include <array>
#include <cassert>
#include <cstddef>
#include <deque>
#include <iostream>
#include <string_view>
#include <utility>
#include <vector>

int max_activities(std::vector<std::pair<int, int>> iv) {  // 按结束时间升序
    std::sort(iv.begin(), iv.end(),
              [](const auto& a, const auto& b) { return a.second < b.second; });
    int count = 0, last_end = 0;
    for (const auto& [s, e] : iv)
        if (count == 0 || s >= last_end) { ++count; last_end = e; }
    return count;
}

std::size_t longest_unique(std::string_view s) {  // 按字节处理；UTF-8 非字符语义
    std::array<int, 256> last;
    last.fill(-1);
    int left = 0, best = 0;
    for (int right = 0; right < static_cast<int>(s.size()); ++right) {
        int& prev = last[static_cast<unsigned char>(s[right])];
        if (prev >= left) left = prev + 1;
        prev = right;
        best = std::max(best, right - left + 1);
    }
    return static_cast<std::size_t>(best);
}

std::vector<int> window_max(const std::vector<int>& a, std::size_t k) {
    std::vector<int> out;
    if (k == 0 || k > a.size()) return out;
    std::deque<std::size_t> dq;  // 下标递增，值单调不增
    for (std::size_t i = 0; i < a.size(); ++i) {
        while (!dq.empty() && a[dq.back()] <= a[i]) dq.pop_back();
        dq.push_back(i);
        if (dq.front() + k <= i) dq.pop_front();
        if (i + 1 >= k) out.push_back(a[dq.front()]);
    }
    return out;
}

int main() {
    assert(max_activities({{1, 2}, {3, 4}, {0, 6}}) == 2);
    assert(max_activities({{1, 2}, {2, 3}, {3, 4}}) == 3);   // 半开区间可接触
    assert(max_activities({{0, 10}, {1, 2}, {3, 4}}) == 2);  // 按起点会得 1
    assert(max_activities({}) == 0);

    assert(longest_unique("abcabcbb") == 3);
    assert(longest_unique("abba") == 2);
    std::vector<int> a = {1, 3, -1, -3, 5, 3, 6, 7};
    assert((window_max(a, 3) == std::vector<int>{3, 3, 5, 5, 6, 7}));
    assert(window_max(a, 0).empty());

    std::cout << "activities=" << max_activities({{0, 10}, {1, 2}, {3, 4}})
              << " longest=" << longest_unique("abba") << " max=";
    for (int x : window_max(a, 3)) std::cout << x << ' ';
    std::cout << "\nall assertions passed\n";
}
```

编译运行（g++ 15.3.0）：

```bash
g++ -std=c++20 -O2 -Wall -Wextra -o gw gw.cpp && ./gw
```

```text
activities=2 longest=2 max=3 3 5 5 6 7 
all assertions passed
```

区间调度排序 $O(n\log n)$ 加扫描 $O(n)$，其余严格 $O(n)$；若用支持删除过期元素的堆，窗口最大值是 $O(n\log k)$；惰性删除堆可能积累到 $O(n)$。

## 何时换工具

选哪种工具，取决于哪条前提先失效：

| 条件 | 更可能的工具 |
| --- | --- |
| 正数数组、窗口和阈值 | 双指针或滑窗 |
| 含负数的区间和 | 精确和可用前缀和加哈希；最短和至少 T 可用前缀和加单调队列 |
| 固定长度聚合 | 固定窗口 |
| 窗口内极值 | 单调队列 |
| 需要回退选择 | DP 或搜索 |

## 必须记住的结论

1. 贪心正确性要落到两句：这一步的交换论证，以及剩余问题同型；缺一句都只是"看起来对"。
2. 区间调度的键是结束时间：最早结束留下最长尾部；起点最早、长度最短都有反例。
3. 滑窗的线性来自摊还，前提是约束单调且状态可增量维护。
4. 窗口极值用单调队列，存下标不存值；弹掉的是更早过期且更小的候选。
5. 双指针每步必须排除一整批候选，说不清就该退回暴力。

## 常见误区

> [!warning] 常见误区
> - 把"每步取最大"当贪心，没有交换论证，样例通过只是巧合。
> - 区间调度按起点或按长度排序，恰好在小数据上正确。
> - 忽略闭区间与半开区间差别，端点相等时多算或少算一个。
> - 含负数仍套滑窗求和，收缩时跨过最短解。
> - 单调队列存值而不存下标，无法判断队首是否出窗。

## 练习

1. 用交换论证说明按结束时间排序正确，并指出按起点排序时第 3 步卡在哪。
2. 含负数时求和不小于 $T$ 的最短子数组，滑窗为何漏解？给反例与替代方案。
3. 求长度恰为 $k$ 的窗口最大值：写出单调队列维护步骤，说明每个下标最多进出几次。

> [!note]- 参考答案（第 1 题）
> 设 $g$ 结束最早、最优解首项 $o_1$，则 $g.\text{end}\le o_1.\text{end}$，$o_2$ 起起点不早于此，故用 $g$ 替换 $o_1$ 不破坏可行性，归纳得证。按起点排序时 $g$ 可能很晚结束，替换后与后续冲突，第 3 步不成立。

> [!note]- 参考答案（第 2 题）
> 取 $a=[1,-1,5]$、$T=5$：窗口扩到下标 2 时和为 5，记录长度 3；移除 1 后和变 4，停止收缩，漏掉最短解 $[5]$。可用前缀和加单调队列。

> [!note]- 参考答案（第 3 题）
> 弹出队尾所有不大于新元素的下标，压入新下标；队首下标不大于 $i-k$ 时弹出；$i\ge k-1$ 时队首即最大值。每个下标入队一次、出队至多一次，均摊 $O(1)$。

## 参考资料

- Cormen《Introduction to Algorithms》4th ed., Ch. 15–16：贪心选择性质与交换论证。
- Kleinberg《Algorithm Design》Ch. 4：区间调度与延迟决策的证明模板。
- [cppreference: std::deque](https://en.cppreference.com/w/cpp/container/deque)、LeetCode 435/76/239：容器复杂度与题面约定。
- 实测：g++ 15.3.0，`-std=c++20 -O2 -Wall -Wextra`，Linux 6.18.57。
