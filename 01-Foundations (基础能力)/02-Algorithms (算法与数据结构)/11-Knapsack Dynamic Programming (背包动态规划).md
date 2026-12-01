---
study_stage: backlog
review_due:
tags: [topic/algorithms]
---

# 背包动态规划

背包题的分支很多，实际只在三处分叉：物品能用几次、容量是"至多"还是"恰好"、转移聚合最大值还是方案数。定下这三处，循环方向、初始化与复杂度随之确定，模板再按次数约束分三种。

## 先看它接在哪

- 前置：一维动态规划（状态定义、边界、压缩），这里把状态推到"物品 × 容量"。
- 后续：[区间动态规划](<./12-Interval Dynamic Programming (区间动态规划).md>)、[序列动态规划](<./13-Sequence Dynamic Programming (序列动态规划).md>)。
- 对照：[贪心与滑动窗口](<./14-Greedy and Sliding Window (贪心与滑动窗口).md>)：那里不回头，这里枚举容量。

## 从二维状态开始

`dp[i][c]` 表示只考虑前 `i` 件、容量不超过 `c` 的最大价值。第 `i-1` 件的两种选择：

```text
不选：dp[i-1][c]
选：  dp[i-1][c - weight[i-1]] + value[i-1]
```

二维版显式读 `i-1` 层，"每件一次"由结构保证；压成一维后这层信息消失，方向要替它承担同样职责。时间是 $(n+1)(C+1)$ 个状态 × $O(1)$ 次转移。

## 0-1 背包：容量必须倒序

```cpp
// 片段：一维 0-1 背包，容量递减
for (std::size_t i = 0; i < w.size(); ++i)
    for (int c = cap; c >= w[i]; --c)
        dp[c] = std::max(dp[c], dp[c - w[i]] + v[i]);
```

递减时 `dp[c - w[i]]` 尚未被本轮写过，仍是上一层，故同一件不重复计入；改成正序就滑向完全背包：`w={1}, v={1}, C=3` 倒序得 1、正序得 3。语义是"不超过"，全 0 初始化合法。重量 0 的物品在 0-1 里最多计一次价值；完全背包里若价值为正，最优值无界，必须拒绝。

## 完全背包：容量正序

```cpp
// 片段：完全背包，容量递增
for (std::size_t i = 0; i < w.size(); ++i)
    for (int c = w[i]; c <= cap; ++c)
        dp[c] = std::max(dp[c], dp[c - w[i]] + v[i]);
```

只差方向：正序读到的状态已含当前物品，可叠加。`w={2,3,4}, v={3,4,5}, C=6` 时 0-1 得 8，完全得 9。

## 多重背包：把数量拆成二进制

逐个枚举数量，单次转移试 `count` 种，代价为 $(n+1)(C+1)$ 个状态 × $O(\text{count})$ 次转移；按 `1, 2, 4, ...` 拆成打包物品退回 0-1 后，单次转移回到 $O(1)$，物品数只增到 $O(\log \text{count})$。末组取剩余量，不必是 2 的幂：5 拆成 `1, 2, 2`，子集和覆盖 `0..5`。

## 初始化决定"恰好"还是"至多"

```cpp
// 片段：恰好装满的初始化
constexpr long long NEG = std::numeric_limits<long long>::lowest() / 4;
std::vector<long long> dp(capacity + 1, NEG);
dp[0] = 0;
```

转移前必须判前态可达，否则哨兵加价值会溢出或造出伪答案；最少物品数用正无穷，可行性用 `bool`。`w={3}, v={10}, C=4` 时至多得 10 而恰好不可达，全 0 初始化会把不可达伪装成 10。

## 方案数：循环顺序决定组合还是排列

物品在外、容量在内，每个组合只生成一次；容量在外、物品在内，不同顺序各算一次。`coins={1,2}, amount=3` 时组合 2（1+1+1、1+2），排列 3（111、12、21）。这是路径计数：外层循环决定转移边加入顺序，取模要进每次加法。

## 变体映射

| 问题 | 映射 |
| --- | --- |
| 分割等和子集 | 0-1 可行性，目标和为总和一半 |
| 目标和 | 0-1 子集计数，容量倒序 |
| 零钱兑换 | 完全背包 + `min`，恰好 |
| 零钱兑换 II | 完全背包 + 计数，物品在外 |
| 二维费用 | 容量扩成两维，各按次数定方向 |
| 分组背包 | 每组至多一件，组内读同一层 |

示例输入约束：容量非负；数组长度一致；0-1 重量非负，完全背包与硬币重量严格为正；多重数量非负，组合币值互不重复。所有中间计算及方案数须在整数类型范围内；代码仅演示小输入，不执行参数校验。

## 实测：多个版本同台校验

```cpp
#include <algorithm>
#include <cassert>
#include <iostream>
#include <limits>
#include <vector>

constexpr long long NEG = std::numeric_limits<long long>::lowest() / 4;

// 一维版：容量倒序，dp[c - w] 仍来自上一层
long long knap01_1d(const std::vector<int>& w, const std::vector<int>& v, int cap) {
    std::vector<long long> dp(cap + 1, 0);
    for (std::size_t i = 0; i < w.size(); ++i)
        for (int c = cap; c >= w[i]; --c)
            dp[c] = std::max(dp[c], dp[c - w[i]] + v[i]);
    return dp[cap];
}

// 完全背包：容量正序，允许当前物品重复贡献
long long complete(const std::vector<int>& w, const std::vector<int>& v, int cap) {
    std::vector<long long> dp(cap + 1, 0);
    for (std::size_t i = 0; i < w.size(); ++i)
        for (int c = w[i]; c <= cap; ++c)
            dp[c] = std::max(dp[c], dp[c - w[i]] + v[i]);
    return dp[cap];
}

// 恰好装满的最大价值：不可达状态保持 NEG
long long exact_max(const std::vector<int>& w, const std::vector<int>& v, int cap) {
    std::vector<long long> dp(cap + 1, NEG);
    dp[0] = 0;
    for (std::size_t i = 0; i < w.size(); ++i)
        for (int c = cap; c >= w[i]; --c)
            if (dp[c - w[i]] != NEG)
                dp[c] = std::max(dp[c], dp[c - w[i]] + v[i]);
    return dp[cap];
}

// 多重背包：按 1,2,4,... 拆分，最后一组取剩余数量
long long multiple_binary(const std::vector<int>& w, const std::vector<int>& v,
                          const std::vector<int>& cnt, int cap) {
    std::vector<int> bw, bv;
    for (std::size_t i = 0; i < w.size(); ++i) {
        int left = cnt[i];
        for (int p = 1; left > 0; p = (p > left / 2 ? left : p * 2)) {
            const int take = std::min(p, left);
            bw.push_back(w[i] * take);
            bv.push_back(v[i] * take);
            left -= take;
        }
    }
    return knap01_1d(bw, bv, cap);
}

// 组合数：物品在外，组合 1+2 只生成一次
long long count_combinations(const std::vector<int>& coin, int amount) {
    std::vector<long long> dp(amount + 1, 0);
    dp[0] = 1;
    for (int c : coin)
        for (int a = c; a <= amount; ++a) dp[a] += dp[a - c];
    return dp[amount];
}

// 排列数：容量在外，1+2 与 2+1 各计一次
long long count_permutations(const std::vector<int>& coin, int amount) {
    std::vector<long long> dp(amount + 1, 0);
    dp[0] = 1;
    for (int a = 1; a <= amount; ++a)
        for (int c : coin)
            if (a >= c) dp[a] += dp[a - c];
    return dp[amount];
}

int main() {
    const std::vector<int> w{2, 3, 4}, v{3, 4, 5};

    // 手算表：cap=0..12 的 0-1 最优值，用来校验压缩后的一维版
    const std::vector<long long> expect{0, 0, 3, 4, 5, 7, 8, 9, 9, 12, 12, 12, 12};
    for (int cap = 0; cap <= 12; ++cap) assert(knap01_1d(w, v, cap) == expect[cap]);

    assert(complete(w, v, 6) == 9);
    assert(complete(std::vector<int>{1}, std::vector<int>{1}, 3) == 3);
    assert(knap01_1d(std::vector<int>{1}, std::vector<int>{1}, 3) == 1);

    assert(exact_max(w, v, 6) == 8);
    assert(exact_max(w, v, 1) == NEG);
    assert(knap01_1d(w, v, 5) == 7);

    assert(multiple_binary({2}, {3}, {5}, 11) == 15);
    assert(multiple_binary({3}, {4}, {3}, 12) == 12);

    assert(count_combinations({1, 2}, 3) == 2);
    assert(count_permutations({1, 2}, 3) == 3);

    assert(knap01_1d({0, 1}, {5, 1}, 1) == 6);

    std::cout << "01(6)=" << knap01_1d(w, v, 6) << " complete(6)=" << complete(w, v, 6) << "\n";
    std::cout << "wrong-order(w=1,C=3)=" << complete({1}, {1}, 3)
              << " correct=" << knap01_1d({1}, {1}, 3) << "\n";
    std::cout << "exact(6)=" << exact_max(w, v, 6) << " exact(1)="
              << (exact_max(w, v, 1) == NEG ? "unreachable" : "reachable") << "\n";
    std::cout << "comb(3)=" << count_combinations({1, 2}, 3)
              << " perm(3)=" << count_permutations({1, 2}, 3) << "\n";
    std::cout << "multiple(C=11)=" << multiple_binary({2}, {3}, {5}, 11) << "\n";
    std::cout << "all assertions passed\n";
    return 0;
}
```

编译运行：

```bash
g++ -std=c++20 -O2 -Wall -Wextra -o knap knap.cpp && ./knap
```

```text
01(6)=8 complete(6)=9
wrong-order(w=1,C=3)=3 correct=1
exact(6)=8 exact(1)=unreachable
comb(3)=2 perm(3)=3
multiple(C=11)=15
all assertions passed
```

一维版与手算表在 `cap=0..12` 上逐点相等；方向唯一不同的两版给出 1 与 3。

## 必须记住的结论

1. 复杂度按"状态数 × 转移代价"估：0-1 与完全是 $(n+1)(C+1)$ 个状态各 $O(1)$ 次转移；二进制分组增加处理的物品层数。
2. 一维 0-1 必须倒序容量，条件是保住上一层；正序即成完全背包。
3. 完全背包正序的前提是没有重量 0、价值为正的物品，否则最优值无界。
4. 初始化的 0 与哨兵决定"至多"还是"恰好"；恰好语义下先判前态可达。
5. 计数题物品在外得组合、容量在外得排列；取模进每次加法。
6. 分组背包组内从同一层旧状态转移；二维费用按每一维的次数定方向。

## 常见误区

> [!warning] 常见误区
> - 把倒序当背诵项，"每组只能选一件"也照抄正序，同组被选多次。
> - 恰好装满仍用全 0 初始化，不可达被当成 0 价值，答案偏大。
> - 完全背包里放过重量 0、价值为正的物品，答案无界。
> - 二进制分组把最后一组写成 2 的幂，可表示数量超过 `count`。

## 练习

1. `w={2,3,4}, v={3,4,5}, C=6`。写出 0-1 与完全背包的最优值和方案，差异来自哪一层？
2. `w={2}, v={3}, count=5, C=11`。分组把 5 拆成哪几组？能表示哪些次数？价值多少？
3. `w={3}, v={10}, C=4`。按"至多""恰好"求解，说明全 0 初始化为何出错，并写出正确初始化与转移检查。

> [!note]- 参考答案（第 1 题）
> 0-1：取 2 与 4，重量 6，价值 8；完全：取三件 2，价值 9。正序时 `dp[c-2]` 已含当前物品，倒序时仍是上一层。

> [!note]- 参考答案（第 2 题）
> 拆成 1、2、2 三组，末组是剩余量 2，子集和覆盖 0 到 5。`C=11` 取全部 5 件，重量 10、价值 15。

> [!note]- 参考答案（第 3 题）
> 至多得 10：装重量 3，余 1 空着；恰好下容量 4 拼不出，应返回不可达。全 0 初始化把 不可达的 `dp[1]` 当作合法前态，再加价值，故也得 10。正解是 `dp` 全置 `NEG`、`dp[0]=0`，转移前判可达。

## 参考资料

- Cormen 等《Introduction to Algorithms》4th ed., Ch. 14–15：最优子结构。
- [cppreference: std::numeric_limits](https://en.cppreference.com/w/cpp/types/numeric_limits)：`lowest()` 与哨兵。
- LeetCode 416、494、322、518、474：各行的题面约定。
- 实测：g++ 15.3.0，`-std=c++20 -O2 -Wall -Wextra`。
