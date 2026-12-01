---
study_stage: backlog
review_due:
tags: [topic/algorithms]
---

# 区间动态规划

区间 DP 的难处不在递推式，而在两件事：说清"最后一次操作"落在哪里，并让所有更短的子区间先算完。这篇用石子合并、矩阵链乘、回文与括号走完这两步，并交代环形输入如何通过复制数组处理。读完后应先判断最优解能否由"切一刀"或"合并两段"拼成，再决定是否开区间状态。

## 先看它接在哪

- 前置：[一维动态规划](<./10-One Dimensional Dynamic Programming (一维动态规划).md>)（状态、转移、边界、顺序），[回溯与状态空间搜索](<./09-Backtracking and State Space Search (回溯与状态空间搜索).md>)（重复子问题从哪来）。
- 并列：[背包动态规划](<./11-Knapsack Dynamic Programming (背包动态规划).md>)、[序列动态规划](<./13-Sequence Dynamic Programming (序列动态规划).md>)。
- 后续：树形与状压 DP 同样靠"最后一步"分解。

## 区间状态先定义，再谈转移

`dp[l][r]` 表示闭区间 $[l, r]$ 上的最优值、方案数或可行性。写循环前必须定死两件事：单元素区间取什么值（多为 0 或 1），空区间是否合法（矩阵链乘、最长回文子序列按 0 参与转移）。约定错一位，错误会从最小规模继承到答案，小数据测试看不出来。

切分点范围由"最后一次操作"决定，各题只是范围不同：

| 题目 | 最后一次操作 | 切分点范围 |
| --- | --- | --- |
| 石子合并 | 合并 `[l,k]` 与 `[k+1,r]` | `k` 取 `[l, r-1]` |
| 矩阵链乘 | `A[l..k]` 乘 `A[k+1..r]` | `k` 取 `[l, r-1]` |
| 戳气球 | 最后戳破 `k` | `k` 取开区间 `(l, r)` |
| 括号补全 | `s[l]` 与 `s[k]` 配对 | `k` 取 `[l+1, r]` |

范围不是风格问题：漏掉端点，某类最优解就永远取不到。戳气球枚举最后戳破的气球使左右子问题独立：开区间状态 `dp[l][r] = max(dp[l][k] + value[l]*value[k]*value[r] + dp[k][r])`，空区间为 0。先戳会改变邻居。

## 为什么必须按区间长度递增

`dp[l][r]` 只引用 `dp[l][k]` 与 `dp[k+1][r]`，长度分别是 $k-l+1$ 与 $r-k$，都严格小于 $r-l+1$。**长度就是依赖关系的拓扑序**：长度小于 `len` 的区间全部算完，长度为 `len` 的格子所需状态必然齐备。

常见的错误写法是左端点外层升序、右端点内层升序。算 `dp[0][2]` 时 `dp[0][1]` 已就绪，但 `dp[1][2]` 的左端点更大、所在行尚未处理，读到初始 0，从长度 3 起就少加一次代价，且不会报错。合法顺序不止一种（右端点升序、左端点降序也成立）；长度递增通用，是因为它对开区间状态和 `len-1` 型子问题一并成立。

## 石子合并：代价每次都要加

最后一次合并把 `[l,k]` 与 `[k+1,r]` 并成一堆，本次搬运量恰为整段之和：

```text
dp[l][r] = min over k of ( dp[l][k] + dp[k+1][r] ) + sum(l, r)
```

`sum` 与 `k` 无关，可提到 `min` 外，用前缀和 $O(1)$ 取得；边界 `dp[i][i] = 0`。状态约 $n^2/2$ 个、每个枚举 $O(n)$ 个切分点，时间 $O(n^3)$、空间 $O(n^2)$。Knuth 等优化还需满足相应的单调决策点、代价结构等条件，不能仅凭代价可分离就套用。

## 矩阵链乘：括号只改乘法次数

$A_i$ 的维度是 $d[i] \times d[i+1]$，最后一次乘发生在 `k`：

```text
dp[l][r] = min over k of ( dp[l][k] + dp[k+1][r] + d[l] * d[k+1] * d[r+1] )
```

数学上结果不变，浮点计算的舍入结果可能随括号变化；标量乘法次数也会变。三个 $10^4$ 量级的维度相乘已达 $10^{12}$，应使用足够宽的类型并检查乘加溢出（`long long` 也有上限）；要输出方案就另存 `split[l][r]`，空间翻倍。

## 回文与括号：区间状态不一定是合并

判断回文是布尔型区间状态，可用来预处理：

```text
pal[l][r] = (s[l] == s[r]) && (r - l <= 2 || pal[l+1][r-1])
```

最长回文子序列在两端相等时取 `dp[l+1][r-1] + 2`，否则取 `max(dp[l+1][r], dp[l][r-1])`。括号补全要么给 `s[l]` 补个配对字符，要么让它与 `s[k]` 配对、两侧各自补全。

但"成段"不等于该用区间 DP：最少回文切割用一维 `cuts[i]` 更快更省。状态维度服务依赖，不服务外观。

## 环形：复制数组，而不是固定切口

最优合并可能跨过下标 0，不能在 0 处切开。复制成 $2n$ 长，在长度不超过 $n$ 的区间上递推，答案取 $n$ 个起点的最小值；表变 4 倍，时间仍是 $O(n^3)$。`{1, 2, 1}` 是最小反例：线性 7，环形 6（先并首尾两个 1）。

## 实测：对拍与长度表

```cpp
// 完整示例：石子合并的线性版、环形版，与枚举合并顺序的暴力对拍
#include <algorithm>
#include <cassert>
#include <iostream>
#include <random>
#include <vector>

using ll = long long;
constexpr ll INF = 1LL << 60;

// dp[l][r]：把闭区间 [l, r] 合成一堆的最小代价
std::vector<std::vector<ll>> stone_dp(const std::vector<int>& w) {
    const int n = (int)w.size();
    std::vector<ll> pre(n + 1, 0);
    for (int i = 0; i < n; ++i) pre[i + 1] = pre[i] + w[i];
    std::vector<std::vector<ll>> dp(n, std::vector<ll>(n, 0));
    for (int len = 2; len <= n; ++len)              // 长度递增
        for (int l = 0; l + len <= n; ++l) {
            const int r = l + len - 1;
            const ll add = pre[r + 1] - pre[l];     // 本次搬运的总重
            dp[l][r] = INF;
            for (int k = l; k < r; ++k)             // 最后一次合并的分界
                dp[l][r] = std::min(dp[l][r], dp[l][k] + dp[k + 1][r] + add);
        }
    return dp;
}

// 环形：复制成 2n 长，取 n 个起点长度为 n 的区间最小值（本演示实现额外算到长度 2n）
ll stone_circular(const std::vector<int>& w) {
    const int n = (int)w.size();
    if (n <= 1) return 0;
    std::vector<int> a(2 * n);
    for (int i = 0; i < 2 * n; ++i) a[i] = w[i % n];
    const auto dp = stone_dp(a);
    ll best = INF;
    for (int i = 0; i < n; ++i) best = std::min(best, dp[i][i + n - 1]);
    return best;
}

// 对拍用：枚举所有相邻合并顺序
ll stone_brute(std::vector<int> w) {
    if (w.size() <= 1) return 0;
    ll best = INF;
    for (std::size_t i = 0; i + 1 < w.size(); ++i) {
        const ll cost = (ll)w[i] + w[i + 1];
        std::vector<int> nxt;
        for (std::size_t j = 0; j < w.size(); ++j) {
            if (j == i) { nxt.push_back(w[i] + w[i + 1]); ++j; }
            else nxt.push_back(w[j]);
        }
        best = std::min(best, cost + stone_brute(nxt));
    }
    return best;
}

int main() {
    assert(stone_dp({1, 2, 3, 4})[0][3] == 19);
    assert(stone_circular({1, 2, 1}) == 6);

    std::mt19937 rng(20261130);
    for (int t = 0; t < 300; ++t) {
        const int n = 1 + (int)(rng() % 7);
        std::vector<int> w(n);
        for (int& x : w) x = 1 + (int)(rng() % 9);
        assert(stone_dp(w)[0][n - 1] == stone_brute(w));
    }

    // 环形答案应等于“枚举起点切开后按线性做”的最小值
    const std::vector<int> ring = {3, 1, 4, 2, 5};
    ll best = INF;
    std::vector<int> cut = ring;
    for (int s = 0; s < 5; ++s) {
        best = std::min(best, stone_brute(cut));
        std::rotate(cut.begin(), cut.begin() + 1, cut.end());
    }
    assert(stone_circular(ring) == best);

    const auto dp = stone_dp({1, 2, 3, 4});
    for (int len = 1; len <= 4; ++len) {
        std::cout << "len=" << len << ":";
        for (int l = 0; l + len <= 4; ++l) std::cout << " " << dp[l][l + len - 1];
        std::cout << "\n";
    }
    std::cout << "ring=" << stone_circular(ring) << " best=" << best << "\n";
    std::cout << "all assertions passed\n";
    return 0;
}
```

编译运行（g++ 15.3.0）：

```bash
g++ -std=c++20 -O2 -Wall -Wextra -o interval interval.cpp && ./interval
```

```text
len=1: 0 0 0 0
len=2: 3 5 7
len=3: 9 14
len=4: 19
ring=34 best=34
all assertions passed
```

长度表按 `len` 分行，正是执行顺序。300 组随机石子（$n \le 7$）与枚举相邻合并顺序的暴力结果相等，环形结果也与枚举起点的暴力最小一致。

## 必须记住的结论

1. 边界先于转移：端点含不含、单元素取什么、空区间是否合法，一起决定循环上下界。
2. 按长度递增，因为依赖区间都严格更短；左端点外层升序在长度 3 就错。
3. 切分点范围随题型变：合并型 `[l, r-1]`，配对型 `[l+1, r]`，开区间型 `(l, r)`。
4. 时间 = 状态数 × 切分点数，通常 $O(n^3)$；降到 $O(n^2)$ 需代价满足单调性。
5. 环形复制成 $2n$ 再取 $n$ 个长为 $n$ 的区间，空间 4 倍；固定切口只在能证明不跨边界时成立。

## 常见误区

> [!warning] 常见误区
> - 区间写成左闭右开，却按闭区间的长度公式取 `r`，整体错一位。
> - 忘了先把 `dp[l][r]` 置 `INF`，结果恒为 0，所有分割点看起来等价。
> - 分割点写成 `k <= r`，让右子区间为空，递推退化成自己依赖自己。
> - 环形问题直接在 0 处切开，或复制数组后仍只取 `dp[0][n-1]`。
> - 见到 $O(n^3)$ 就上四边形不等式，没有验证代价函数是否满足条件。

## 练习

1. 石子 `{1, 2, 1}` 排成环，最优合并顺序是什么，总代价多少？为什么线性 DP 得 7？
2. 解释"左端点外层升序、右端点内层升序"为什么错，并给出最早出错的区间长度。
3. 矩阵维度 `{5, 10, 3, 12, 5}`，求最少标量乘法次数与对应的括号方案。

> [!note]- 参考答案（第 1 题）
> 先并末尾与开头的两个 1（代价 2），得 `{2, 2}` 再并（代价 4），合计 6。线性 DP 不能跨首尾，只能先并 1 与 2（代价 3），再并 3 与 1（代价 4），得 7。

> [!note]- 参考答案（第 2 题）
> `dp[l][k]` 左端点相同、右端点更小，已算；`dp[k+1][r]` 左端点更大，所在行尚未处理，读到初始 0。最早在长度 3 出错：`dp[0][2]` 用到仍是 0 的 `dp[1][2]`，如 `{1,2,3}` 得 6 而非 9。

> [!note]- 参考答案（第 3 题）
> 最少 405 次，括号 `((A1A2)(A3A4))`：`A1A2` 为 $5 \times 10 \times 3 = 150$，`A3A4` 为 $3 \times 12 \times 5 = 180$，最后一步 $5 \times 3 \times 5 = 75$，合计 405。

## 参考资料

- Cormen 等《Introduction to Algorithms》4th ed., Ch. 14.2：矩阵链乘的递推与 15125 算例。
- Knuth, "Optimum Binary Search Trees", Acta Informatica 1 (1971)：单调决策点与 $O(n^2)$ 优化。
- LeetCode 312、516、921：戳气球、最长回文子序列、括号补全的最少插入数。
- 实测：g++ 15.3.0，`-std=c++20 -O2 -Wall -Wextra`，Linux 6.18.57，输出见上。
