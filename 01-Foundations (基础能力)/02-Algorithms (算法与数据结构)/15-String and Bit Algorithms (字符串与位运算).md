---
study_stage: backlog
review_due:
tags: [topic/algorithms]
---

# 字符串匹配与位运算

KMP、哈希、位运算都在把比较成本挪进预处理：复用 border、换指纹、用位表示集合。前提丢了不是变慢，是算错。

## 先看它接在哪

- 前置：[数据表示](<../01-CS Core (计算机核心)/02-Data Representation (数据表示).md>) 的整数宽度与补码；[栈、队列与哈希](<./02-Stack Queue and Hashing (栈队列与哈希).md>) 的等价关系。
- 向下：[背包动态规划](<./11-Knapsack Dynamic Programming (背包动态规划).md>)，位掩码 DP 是它的集合版。

## 朴素匹配丢掉了已确认的信息

在 `abababcab` 里找 `ababc`，前四个字符相等、第五个失配。朴素算法右移一位并退回文本指针，把它们重比一遍：失配否定的是这次对齐，不是那段文本等于模式前缀。

## 前缀函数只回答 border 有多长

`pi[i]` 是 `pattern[0..i]` 的最长真前缀长度，且该前缀同时是它的后缀。它只由模式串决定：

```text
i:    0  1  2  3  4  5  6
p:    a  b  a  b  a  c  a
pi:   0  0  1  2  3  0  1
```

内层 `while` 每轮让 `j` 严格减小，外层每步至多让它加一，减小量不超过增加量，预处理是 $O(m)$；`j` 只从 `pi` 取值，这条均摊才成立。

## 失配只移动模式串

`j` 是已匹配的模式前缀长度。第 `i` 位失配就令 `j = pi[j-1]`，对齐到最长 border，那段已被验证相等，不必重比。`i` 只增不减，匹配 $O(n)$，加预处理共 $O(n+m)$，空间 $O(m)$。
命中后还要回退至 `pi[j-1]`，否则无法正确继续寻找重叠匹配。`j == 0` 时 `pi[j-1]` 会越界。

## 周期从 border 直接读出

长度 `n` 的串，候选周期 `p = n - pi[n-1]`；`p` 是最短周期；只有 `n % p == 0` 且 `p < n` 才能由更短片段完整重复构成，`abcd` 的 `p` 等于 `n`，属平凡周期。

结构按查询分工：Trie 逐字符分支，查询 $O(L)$ 与集合大小无关，代价是节点数乘字符集宽度，换来前缀检索；精确查询也可用哈希表，内存与实现和数据相关。Z-function 则记录每个位置与整个字符串前缀的匹配长度。

## 哈希买常数，卖确定性

滚动哈希把子串比较从 $O(L)$ 降到 $O(1)$：预处理前缀哈希与幂次，子串哈希由 `h[r] - h[l]*B^(r-l)` 给出。代价是冲突：base 取 31 时 `Aa` 与 `BB` 的哈希都是 2112，可构造，不是小概率意外。哈希相等不保证字符串相等；只作过滤时命中后逐字符复核可保证正确。双哈希仍可能碰撞，误判率取决于随机化、输入及独立性，不能无条件给出概率；安全敏感场景应复核或使用适合威胁模型的密码学方案。

## std::string 是字节序列

`std::string` 存字节，`s[i]` 是一个 `char`；按字节遍历 UTF-8 得到代码单元，不是码点，截断可能切在多字节中间。要字符语义先解码；`string_view` 不持有内存，用完前源对象必须活着。

## 位运算先定宽度和符号

| 表达式 | 结果 | 前提或边界 |
| --- | --- | --- |
| `x & mask` | 保留 mask 为 1 的位 | mask 与 x 同宽 |
| `x \| mask` | 置位 | 同上 |
| `x ^ mask` | 翻转，两次还原 | 同上 |
| `x & ~mask` | 清位 | `~mask` 在 int 上带符号位 |
| `x & (x - 1)` | 清最低位的 1 | `x = 0` 时仍得 0 |
| `x & -x` | 取最低位的 1 | `x = 0` 得 0；`INT_MIN` 取负溢出 |

移位量必须落在 $[0, w)$；当 int 宽度为 32 位时 `1 << 32` 是未定义行为，不是 0。C++20 下该宽度的 `1 << 31` 结果为 `INT_MIN`（负数），当"第 31 位"用就错。负数左移在 C++20 前是未定义行为；C++20 起补码强制、左移按模 $2^N$ 定义、负数右移为算术移位（此前实现定义）。统一写 `std::uint32_t{1} << k`。

`x & -x` 另有陷阱：`int` 对 `INT_MIN` 取负是未定义行为，`-fsanitize=signed-integer-overflow` 会报错；lowbit 一律用无符号，`x == 0` 时结果为 0。

## lowbit、popcount 与异或的前提

C++20 `<bit>` 的 `std::countr_zero` 给出 lowbit 下标，`std::popcount` 数 1，`std::bit_width` 给最少表示位数，都按无符号语义定义。删最低位写 `x &= x - 1`，迭代次数等于 1 的个数，进循环前判 `x == 0`。

异或只在强前提下顶替计数：`x ^ x = 0` 且满足交换律、结合律，"其余恰好两次"时全体异或即答案；改成三次或有两个单次元素就失效，后者用 `lowbit(a ^ b)` 分两组。

## 位掩码 DP：状态就是一个集合

$n$ 个元素，第 $i$ 位表示已选，状态数 $2^n$。`min_match_cost` 用 `popcount(mask)` 定当前行，再选一个未选列转移，时间 $O(2^n n)$、空间 $O(2^n)$；$2^{24}$ 个 `int` 已是 64 MiB。

枚举子集用 `sub = (sub - 1) & mask`，每步严格变小，必然终止，从 `mask` 走到 `0`，空集单独处理。全部子集总数是 $\sum 2^{\mathrm{popcount}} = 3^n$，所以"对每个状态枚举子集"是 $O(3^n)$。

## 完整实现与实测

环境 g++ 15.3.0，选项 `-std=c++20 -O2 -Wall -Wextra`，断言覆盖各主题的边界。

```cpp
// g++ -std=c++20 -O2 -Wall -Wextra sba.cpp -o sba && ./sba
#include <algorithm>
#include <bit>
#include <cassert>
#include <cstddef>
#include <cstdint>
#include <iostream>
#include <limits>
#include <string_view>
#include <vector>

std::vector<std::size_t> prefix_function(std::string_view p) {
    std::vector<std::size_t> pi(p.size());
    for (std::size_t i = 1; i < p.size(); ++i) {
        std::size_t j = pi[i - 1];
        while (j > 0 && p[i] != p[j]) j = pi[j - 1];
        if (p[i] == p[j]) ++j;
        pi[i] = j;
    }
    return pi;
}

std::vector<std::size_t> kmp_find_all(std::string_view text, std::string_view p) {
    std::vector<std::size_t> hits;
    if (p.empty() || p.size() > text.size()) return hits; // 本接口约定空模式无命中
    const auto pi = prefix_function(p);
    std::size_t j = 0;
    for (std::size_t i = 0; i < text.size(); ++i) {
        while (j > 0 && text[i] != p[j]) j = pi[j - 1];
        if (text[i] == p[j]) ++j;
        if (j == p.size()) { hits.push_back(i + 1 - p.size()); j = pi[j - 1]; }
    }
    return hits;
}

std::uint64_t poly_hash(std::string_view s, std::uint64_t base) {
    std::uint64_t h = 0;
    for (unsigned char c : s) h = h * base + c;   // 无符号回绕有定义
    return h;
}

// 示例约束：方阵，0 <= n <= 20，代价非负且所有总和小于 kInf
int min_match_cost(const std::vector<std::vector<int>>& cost) {   // 位掩码 DP
    const int n = static_cast<int>(cost.size()), full = 1 << n;
    const int kInf = std::numeric_limits<int>::max() / 2;
    std::vector<int> dp(full, kInf);
    dp[0] = 0;
    for (int mask = 0; mask < full; ++mask)
        for (int j = 0; j < n; ++j)
            if (!(mask & (1 << j)))
                dp[mask | (1 << j)] = std::min(dp[mask | (1 << j)],
                    dp[mask] + cost[std::popcount(unsigned(mask))][j]);
    return dp[full - 1];
}

int main() {
    assert(prefix_function("ababaca") == (std::vector<std::size_t>{0, 0, 1, 2, 3, 0, 1}));
    assert(prefix_function("").empty());
    assert(kmp_find_all("aaaa", "aa") == (std::vector<std::size_t>{0, 1, 2}));
    assert(kmp_find_all("abc", "x").empty());

    assert(poly_hash("Aa", 31) == 2112);      // 指纹相同，内容不同
    assert(poly_hash("BB", 31) == 2112);

    const std::uint32_t x = 0b1011000u;
    assert((x & (~x + 1u)) == 0b1000u && std::countr_zero(x) == 3);
    assert((x & (x - 1)) == 0b1010000u && std::popcount(0xFFu) == 8);
    assert((0u & (0u - 1u)) == 0u);           // x = 0 时 lowbit 为 0

    const std::vector<std::vector<int>> cost{{4, 1, 3}, {2, 0, 5}, {3, 2, 2}};
    assert(min_match_cost(cost) == 5);

    std::uint64_t pairs = 0;                   // 全部子集对，应为 3^n
    for (std::uint32_t mask = 0; mask < (1u << 4); ++mask)
        for (std::uint32_t sub = mask;; sub = (sub - 1) & mask) {
            ++pairs;
            if (sub == 0) break;
        }
    assert(pairs == 81);
    std::cout << "all asserts passed\n";
}
```

输出 `all asserts passed`；

## 必须记住的结论

1. **KMP 预处理 $O(m)$、匹配 $O(n+m)$**，文本指针不回退。
2. **失配跳 `pi[j-1]`** 靠 border；命中后仍要回退，否则漏重叠。
3. **最短周期 `p = n - pi[n-1]`**；要由更短片段完整重复组成，还需 `n % p == 0` 且 `p < n`。
4. **预处理后哈希指纹可 $O(1)$ 比较，代价是冲突**；需要确定正确性时复核原文。
5. **移位量必须小于宽度**；`x & -x` 在 `0` 与 `INT_MIN` 上单独处理。
6. **全部子集对是 $O(3^n)$**；位掩码 DP 的规模由 $2^n$ 决定。

## 常见误区

> [!warning] 常见误区
> - 命中后不回退 `pi`，漏掉重叠匹配。
> - 把最短周期长度误当成必然能整除串长的重复单元；判断完整重复时要检查整除并排除 `p == n`。
> - 用单哈希相等当作子串相等的证明，在可构造碰撞上翻车。
> - 写 `1 << i` 让 `i` 到 31 或 63，得到负数或未定义行为。
> - 认为"对每个 mask 枚举子集"仍是 $O(2^n)$。

## 练习

1. 实现 `prefix_function` 与 `kmp_find_all`，覆盖空模式、超长模式、全同字符；说明两个阶段的复杂度上界。
2. base 取 31 时 `Aa` 与 `BB` 哈希相同。说明哈希判等的前提，并给出压住误判率的做法。
3. 用位掩码 DP 写出 `min_match_cost`，说明状态含义、为何用 `popcount` 定行，以及 `n` 增大时先撞时间还是内存。

> [!note]- 参考答案（第 1 题）
> 预处理时回退令 `j` 严格减小，每次外层迭代最多加一，`while` 总迭代 $O(m)$；匹配时 `i` 递增，回退总量不超过增加总量，故 $O(n)$。全同字符靠命中后回退才给出 $n-m+1$ 个位置。

> [!note]- 参考答案（第 2 题）
> 相同字符串必有相同哈希，但反过来不成立。双哈希可降低误判；只有两个碰撞事件独立且各自概率为 p 时联合概率才是 p²，不同 base 本身不保证独立。需要确定性时逐字符复核。

> [!note]- 参考答案（第 3 题）
> `dp[mask]` 是前 `popcount(mask)` 行匹配到 mask 所表示列集合的最小代价，`popcount(mask)` 即下一行行号，不必把行记进状态。时间按 $n2^n$ 涨、内存按 $2^n$ 涨，$n = 24$ 时 `int` 表已占 64 MiB。

回到：[基础能力标准与自测](<../00-Foundations Standard (基础能力标准与自测).md>)。

## 参考资料

- cppreference：`std::string_view`、`<bit>` 的 `popcount` / `countr_zero` / `bit_width`（C++20），及移位运算符的版本差异。
- ISO/IEC 14882:2020 `[expr.shift]`：有符号左移按模 $2^N$ 定义，负数右移为算术移位；C++20 前负数左移未定义。
- Knuth, Morris, Pratt, *Fast Pattern Matching in Strings*, SIAM J. Comput. 6(2), 1977。
- 实测：g++ 15.3.0，Linux 6.18.57；断言通过。
