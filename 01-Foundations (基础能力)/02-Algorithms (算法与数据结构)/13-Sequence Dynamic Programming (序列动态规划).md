---
study_stage: backlog
review_due:
tags: [topic/algorithms]
---

# 序列动态规划

序列 DP 的分水岭是“能不能跳过元素”：能跳过，就要在“前 i 个”与“以 i 结尾”之间选定语义；不能跳过，问题已变成子数组或子串。下面用 LIS、LCS、编辑距离与回文子序列说明状态如何决定转移方向与复杂度，以及求长度与恢复路径为何是两种工程量。

## 先看它接在哪

前置是[一维动态规划](<./10-One Dimensional Dynamic Programming (一维动态规划).md>)的状态语义与[区间动态规划](<./12-Interval Dynamic Programming (区间动态规划).md>)的区间填写顺序；tails 的二分还依赖[二分查找](<./07-Binary Search (二分查找).md>)里 `lower_bound` 的前提。

## 子序列与子数组：先定连续性

子数组与子串必须连续，子序列只保持相对顺序。前缀状态丢掉了“最后选中的是谁”。LCS 与编辑距离不关心它，“前 i 个”够用；LIS 关心，因为能否接上 `a[i]` 取决于当前末项，前缀里没有这个信息，常用下标 i 承担“结尾”语义；子数组更严，`a[i]` 必须入选。

| 类型 | 状态语义 | 中断时 |
| --- | --- | --- |
| 子数组/子串 | 以 i 结尾且必含 i | 依具体问题决定重开或归零 |
| 子序列（前缀） | 前 i 个元素 | 跳过，状态不变 |
| 子序列（结尾） | 以 i 结尾且必含 i | 取合法前驱最优 |

## LIS：以 i 结尾的二次 DP

令 `dp[i]` 为以 `a[i]` 结尾的最长严格递增子序列长度：

$$dp[i] = 1 + \max\{\,dp[j] \mid j < i,\ a[j] < a[i]\,\}$$

无合法前驱时取 1。答案是 $\max_i dp[i]$ 而非 `dp[n-1]`——最长的那条未必结束在末尾。时间 $O(n^2)$、空间 $O(n)$；恢复序列再加 `pre[i]` 记前驱，从答案位置倒推。

## tails：贪心加二分压到 $O(n\log n)$

对每个长度只关心能取到的最小结尾：结尾越小，后面可接的元素越多，绝不会更差。于是 `tails[k]` 记长度 `k+1` 的递增子序列的最小末项；新元素 `x` 替换第一个不小于它的位置，找不到就追加。

`tails` 严格递增：长度 `k+1` 的序列前 `k` 项已构成长度 `k` 的递增子序列，末项小于 `tails[k+1]`，而 `tails[k]` 又是该长度的最小末项。有序才允许二分；严格递增用 `lower_bound`，非递减用 `upper_bound`。

`tails` 通常不是真实子序列：替换只把某位置改小，留下值的原下标顺序可能已错乱，恢复要另记层级与前驱。两版复杂度：二次 DP 为 $O(n^2)$ 时间、$O(n)$ 空间；tails 为 $O(n\log n)$ 时间、$O(n)$ 空间，省掉的是枚举前驱，不是状态数。

## LCS：前缀二维状态

`dp[i][j]` 为 `a` 前 `i` 个字符与 `b` 前 `j` 个字符的 LCS 长度。字符相等时 `dp[i][j] = dp[i-1][j-1] + 1`，否则取 `max(dp[i-1][j], dp[i][j-1])`，第 0 行第 0 列为 0。

时间 $O(mn)$；完整表空间 $O(mn)$，只求长度可压成一维 $O(\min(m,n))$。恢复从 `(m,n)` 回溯：相等向左上，否则走向值更大的邻居。滚动版丢了历史行，故长度与路径是两种工程量。

最长公共**子串**只差一处：字符不等时归零而不取 max，连续段打断后不能继承前缀。两处混写会在“有公共字符但不连续”的用例上偏大。

## 编辑距离：三种操作对应三个方向

`dp[i][j]` 是把 `s` 前 `i` 个字符改成 `t` 前 `j` 个字符的最少操作数，边界 `dp[i][0]=i`、`dp[0][j]=j`。相等时免费继承 `dp[i-1][j-1]`，否则取三者最小加一：`dp[i-1][j]` 删除 `s[i-1]`，`dp[i][j-1]` 插入 `t[j-1]`，`dp[i-1][j-1]` 替换。

时间 $O(mn)$，空间 $O(mn)$，滚动后 $O(\min(m,n))$；输出编辑脚本可保留完整表回溯，或记方向。成本不等价或允许相邻转置时转移要重写；按字节比较得到的是字节距离，中文文本可先按码点切分；用户感知字符还可能需要按字素簇分割。

## 回文子序列：区间状态

`dp[l][r]` 是区间 `s[l..r]` 内最长回文子序列长度。单字符为 1，空区间（`l > r`）为 0；两端相等时 `dp[l][r] = dp[l+1][r-1] + 2`，否则取 `max(dp[l+1][r], dp[l][r-1])`。

可按区间长度递增填写，或让 `l` 倒序、`r` 正序。长度为 2 时空区间必须显式按 0 处理；不能依赖未初始化的存储。求 `s` 与 `reverse(s)` 的 LCS 长度相同，但区间状态恢复回文串更直接。

## 实测：两版 LIS 对拍与边界

```cpp
// 完整示例：LIS 两版对拍、LCS、编辑距离，全部断言
#include <algorithm>
#include <cassert>
#include <iostream>
#include <random>
#include <string>
#include <vector>

// 一：dp[i] = 以 a[i] 结尾的 LIS 长度，O(n^2) 时间、O(n) 空间
int lis_slow(const std::vector<int>& a) {
    int n = static_cast<int>(a.size()), best = 0;
    std::vector<int> dp(n, 1);
    for (int i = 0; i < n; ++i) {
        for (int j = 0; j < i; ++j) if (a[j] < a[i]) dp[i] = std::max(dp[i], dp[j] + 1);
        best = std::max(best, dp[i]);
    }
    return best;
}

// 二：tails[k] = 长度 k+1 的递增子序列的最小结尾，O(n log n) 时间、O(n) 空间
int lis_tails(const std::vector<int>& a) {
    std::vector<int> tails;
    for (int x : a) {
        auto it = std::lower_bound(tails.begin(), tails.end(), x);
        if (it == tails.end()) tails.push_back(x);
        else *it = x;  // 非递减改用 upper_bound
    }
    return static_cast<int>(tails.size());
}

int lcs(const std::string& a, const std::string& b) {
    int m = static_cast<int>(a.size()), n = static_cast<int>(b.size());
    std::vector<std::vector<int>> dp(m + 1, std::vector<int>(n + 1, 0));
    for (int i = 1; i <= m; ++i) for (int j = 1; j <= n; ++j)
        dp[i][j] = a[i - 1] == b[j - 1] ? dp[i - 1][j - 1] + 1
                                        : std::max(dp[i - 1][j], dp[i][j - 1]);
    return dp[m][n];
}

int edit_distance(const std::string& s, const std::string& t) {
    int m = static_cast<int>(s.size()), n = static_cast<int>(t.size());
    std::vector<std::vector<int>> dp(m + 1, std::vector<int>(n + 1, 0));
    for (int i = 0; i <= m; ++i) dp[i][0] = i;
    for (int j = 0; j <= n; ++j) dp[0][j] = j;
    for (int i = 1; i <= m; ++i) for (int j = 1; j <= n; ++j)
        dp[i][j] = s[i - 1] == t[j - 1] ? dp[i - 1][j - 1]
                  : 1 + std::min({dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]});
    return dp[m][n];
}

int main() {
    std::vector<int> a = {10, 9, 2, 5, 3, 7, 101, 18};
    assert(lis_slow(a) == 4 && lis_tails(a) == 4);
    assert(lis_tails({2, 2, 2}) == 1);           // 严格递增：重复值不延长
    assert(lis_slow({}) == 0 && lis_tails({}) == 0);

    std::mt19937 rng(20261130);                  // 对拍：随机含重复值
    for (int t = 0; t < 2000; ++t) {
        std::vector<int> v(rng() % 13);
        for (int& x : v) x = static_cast<int>(rng() % 7);
        assert(lis_slow(v) == lis_tails(v));
    }

    assert(lcs("ABCBDAB", "BDCABA") == 4 && lcs("", "abc") == 0);
    assert(edit_distance("kitten", "sitting") == 3);
    assert(edit_distance("", "abc") == 3 && edit_distance("abc", "abc") == 0);

    std::cout << "lis=" << lis_tails(a) << " lcs=" << lcs("ABCBDAB", "BDCABA")
              << " edit=" << edit_distance("kitten", "sitting") << "\n";
    std::cout << "all assertions passed\n";
}
```

编译运行（g++ 15.3.0）：

```bash
g++ -std=c++20 -O2 -Wall -Wextra -o seqdp seqdp.cpp && ./seqdp
```

```text
lis=4 lcs=4 edit=3
all assertions passed
```

2000 组随机数组全部一致，为两种实现提供测试证据，但不是正确性证明；`{2,2,2}` 返回 1，说明相等元素没被算进严格递增。

## 必须记住的结论

1. 先判定连续性：连续用“以 i 结尾且必含 i”；可跳过的子序列再分前缀与结尾，前者不保留末项。
2. LIS 答案是 `max dp[i]` 而非 `dp[n-1]`；恢复靠 `pre[i]`，与求长度只差一个数组。
3. tails 的有序性来自末项比较，故可二分；它不是真实子序列，严格递增用 `lower_bound`，非递减用 `upper_bound`。
4. LCS 与公共子串只差“不匹配时归零”，这一处决定连续约束。
5. 编辑距离三个方向对应删除、插入、替换；滚动后 $O(\min(m,n))$ 空间，但不能直接从滚动表回溯；可保留决策或分治重算。
6. 区间状态按长度递增填写，空区间要先定义为 0，否则读到初始化残留值。
7. 长度、方案数、具体序列是三种输出：长度可滚动压空间；恢复序列通常保留前驱或决策，也可用 Hirschberg 等分治重算降低空间。

## 常见误区

> [!warning] 常见误区
> - 前缀状态配按末项比较的转移，读了不存在的信息。
> - 把 tails 直接打印成答案序列。
> - 严格递增误用 `upper_bound`，重复值被算作可延长。
> - 公共子串转移照抄 LCS 的 max 分支，断了仍在继承。
> - 编辑距离按字节而非字符计算，中文文本距离虚高。

## 练习

1. `a = {2, 3, 1}`，写出每步 `dp[i]` 与 `tails`，说明最终 tails 不是原数组的子序列。
2. `s = "abcda"`，比较最长回文子序列与 `s`、`reverse(s)` 的最长公共子串，解释差异来源。
3. 把 LCS 压成一维，写出内层更新顺序，说明为什么必须临时保存左上角。

> [!note]- 参考答案（第 1 题）
> `dp = {1,2,1}`，tails 依次为 `{2}`、`{2,3}`、`{1,3}`；1 位于 3 之后，所以 `{1,3}` 不是原数组的子序列，长度仍为 2。

> [!note]- 参考答案（第 2 题）
> 回文子序列最长是 `aba` 或 `aca`，长度 3；`abcda` 与 `adcba` 的公共子串只有单字符，长度 1。子序列可跳跃，两端配对后中间任意取舍；子串要求连续，两端一配对中间就断了。

> [!note]- 参考答案（第 3 题）
> 用一维 `dp` 原地更新，`dp[0] = 0`，另设 `diag = 0` 代表 `dp[i-1][j-1]`。内层 j 递增：先存 `int up = dp[j]`（旧值即上方），由 `diag`（左上）、`dp[j]`（上）、`dp[j-1]`（本行左）算出新值写回 `dp[j]`，最后 `diag = up`。不存左上角，`dp[j-1]` 已被本行覆盖，斜向会读到新值。

下一步：[贪心与滑动窗口](<./14-Greedy and Sliding Window (贪心与滑动窗口).md>)。

## 参考资料

- Cormen 等《Introduction to Algorithms》4th ed., Ch. 14：最优子结构。
- [cppreference: std::lower_bound](https://en.cppreference.com/w/cpp/algorithm/lower_bound)：要求区间有序。
- LeetCode 300、1143、72、516：四类序列 DP 题面。
- 实测：g++ 15.3.0，`-std=c++20 -O2 -Wall -Wextra`，Linux 6.18.57，输出见上。
