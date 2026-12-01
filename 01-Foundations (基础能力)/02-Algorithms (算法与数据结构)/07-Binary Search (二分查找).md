---
study_stage: backlog
review_due:
tags: [topic/algorithms]
---

# 二分查找

二分不只是每次砍一半：要先确定搜哪个边界，并保证每轮真的缩小。固定区间语义与不变量后，精确查找、`lower_bound`、答案二分只是换谓词。

## 先看它接在哪

- 前置：[数组与链表](<./01-Arrays and Linked Lists (数组与链表).md>) 的下标与随机访问；若不是随机访问迭代器，比较次数仍可为对数级，但前进迭代器的步数可能为线性；具体性能取决于操作代价。
- 后续：[排序算法](<./08-Sorting Algorithms (排序算法).md>) 把"有序"变成可以量产的前提。

## 单调谓词才是二分的对象

二分不要求被搜的东西是数字，甚至不要求数组整体有序；它要求一个单调谓词：

```text
i:   0     1     2     3     4     5
p: false false false  true  true  true
                    ^ 第一个 true
```

升序数组上的 `a[i] >= target` 就是这种谓词。二分的产物是分界位置，不是"找到了"这个布尔值；"找到"只是分界恰好等于目标。先写谓词，再谈区间。

## 先选区间语义，再写循环

固定用半开区间 `[lo, hi)` 表示"答案可能落在其中"，`hi` 可以等于 `n`，表示"可能不存在"。待检查的元素区间是 `[lo, hi)`；分界点本身属于闭区间 `[lo, hi]`，因此允许返回 `n`。不变量是 `lo` 以左全为 false，`hi` 及其右侧（若存在）全为 true。

```cpp
std::size_t lower_bound_index(const std::vector<int>& a, int target) {
    std::size_t lo = 0, hi = a.size();          // 待检查元素在 [lo, hi)，分界点在 [lo, hi]
    while (lo < hi) {
        std::size_t mid = lo + (hi - lo) / 2;   // 下取整，必有 mid < hi
        if (a[mid] < target) lo = mid + 1;      // mid 及左侧不可能
        else hi = mid;                          // mid 可能是答案
    }
    return lo;                                   // lo == hi，即分界点
}
```

收缩为什么有效：`mid < hi` 保证 `hi = mid` 真的变小；谓词为假时 `lo = mid + 1 > mid >= lo`，也真的变大。每轮长度至少减一，循环必然结束。

闭区间 `[lo, hi]` 也能写，但不能和半开区间各取一半：

| 项目 | 闭区间 `[lo, hi]` | 半开区间 `[lo, hi)` |
| --- | --- | --- |
| 循环条件 | `lo <= hi` | `lo < hi` |
| 排除 mid | `mid + 1` / `mid - 1` | `mid + 1` / `mid` |
| 空区间 | `lo > hi` | `lo == hi` |

闭区间结束时 `lo` 可能等于 `n` 或指向插入点，返回要单独判断。

## 死循环与越界从哪里来

死循环几乎总能归到"某一轮区间没有缩小"。最常见的是下取整配 `lo = mid`：

```cpp
// 片段：错误写法，lo=0, hi=1, 谓词为假时 mid 恒为 0
while (lo < hi) {
    std::size_t mid = lo + (hi - lo) / 2;
    if (pred(mid)) hi = mid;
    else lo = mid;              // 应为 mid + 1
}
```

当 `hi == lo + 1` 时，下取整使 `mid == lo`；谓词为假，`lo = mid` 原地不动，下一轮完全相同。规则很硬：**下取整只能配 `lo = mid + 1`；若要写 `lo = mid`，中点必须上取整为 `lo + (hi - lo + 1) / 2`**。反过来，上取整配 `hi = mid`，在 `hi == lo + 1` 且谓词为真时也会卡住，因为 `mid == hi`。

闭区间写 `hi = mid`（不是 `mid - 1`）也会死循环：`lo == hi == mid` 且谓词为真时区间不空。

其余边界问题：

- 把 `hi = n - 1` 和 `lo < hi` 混用会漏掉最后一个元素；把 `hi = n` 和 `lo <= hi` 混用会读 `a[n]`。
- `(lo + hi) / 2` 可能溢出；写 `lo + (hi - lo) / 2`，C++20 也可用 `std::midpoint`。
- 无符号下标不要写 `mid - 1`，`mid == 0` 会回绕；浮点二分不要用 `==` 判等。

谓词不单调不会死循环，但会收敛到没有意义的位置，这是更隐蔽的错误。

## lower_bound 与 upper_bound 是同一个模板

`lower_bound(x)` 是第一个 `>= x`，谓词为 `a[mid] >= x`；`upper_bound(x)` 是第一个 `> x`，谓词为 `a[mid] > x`。常用操作都由这两个位置推出：

- 精确查找：`p = lower_bound(x)`，再检查 `p < n && a[p] == x`。
- 最后一个 `<= x`：`upper_bound(x) - 1`，先确认结果不为 0，避免无符号下溢。
- 出现次数：`upper_bound(x) - lower_bound(x)`，仅对有序区间成立。

生产代码优先用 `std::lower_bound`、`std::upper_bound` 和 `std::ranges` 版本。

## 二分答案：把最优化变成判定

当候选答案 `x` 有单调的 `feasible(x)`，且可行性随 `x` 只翻转一次，就能二分这个分界。求最小可行值：

```cpp
long long first_feasible(long long lo, long long hi, bool (*pred)(long long)) {
    // 前提：pred(hi) 为真，答案在 [lo, hi]
    while (lo < hi) {
        long long mid = std::midpoint(lo, hi);  // 下取整
        if (pred(mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
```

求最大可行值时，闭区间内用 `std::midpoint(hi, lo)` 得到向较大端取整的中点，配 `lo = mid` / `hi = mid - 1`；要求 `lo <= hi`、谓词从真变假且 `pred(lo)` 为真。不要无条件写 `std::midpoint(lo, hi) + 1`，区间宽度为偶数时它比上中点大一。方向容易记反：**最小化最大值**搜第一个可行；**最大化最小值**搜最后一个可行。

五项检查：上下界覆盖答案；`feasible` 单调；区间严格缩小；判定不溢出；无解如何表示。总代价 $O(n\log(\text{range}))$。

## 旋转数组的边界

无重复时每轮至少一半有序：判断哪半有序，再看目标是否在该半值域内。有重复值时 `a[lo] == a[mid] == a[hi]` 无法定向，只能两端各收缩一格，最坏 $O(n)$。

## 完整实现与实测

程序覆盖空数组、单元素、全小于、全大于、重复值与 `lo == hi`，并与标准库对照。环境 g++ 15.3.0，`-std=c++20 -O2 -Wall -Wextra`。

```cpp
// g++ -std=c++20 -O2 -Wall -Wextra bs.cpp -o bs && ./bs
#include <algorithm>
#include <cassert>
#include <cstddef>
#include <iostream>
#include <numeric>
#include <vector>

std::size_t lower_bound_index(const std::vector<int>& a, int target) {
    std::size_t lo = 0, hi = a.size();
    while (lo < hi) {
        std::size_t mid = lo + (hi - lo) / 2;
        if (a[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}

std::size_t upper_bound_index(const std::vector<int>& a, int target) {
    std::size_t lo = 0, hi = a.size();
    while (lo < hi) {
        std::size_t mid = lo + (hi - lo) / 2;
        if (a[mid] <= target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}

long long first_feasible(long long lo, long long hi, bool (*pred)(long long)) {
    // 前提：pred(hi) 为真，答案在 [lo, hi]
    while (lo < hi) {
        long long mid = std::midpoint(lo, hi);
        if (pred(mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}

bool enough(long long n) { return n * n >= 30; }

int main() {
    const std::vector<int> a{1, 3, 3, 5, 8};
    assert(lower_bound_index(a, 3) == 1);
    assert(lower_bound_index(a, 0) == 0);
    assert(lower_bound_index(a, 9) == a.size());
    assert(upper_bound_index(a, 3) == 3);
    assert(upper_bound_index(a, 3) - lower_bound_index(a, 3) == 2);

    const std::vector<int> empty;
    const std::vector<int> one{7};
    assert(lower_bound_index(empty, 5) == 0);
    assert(lower_bound_index(one, 7) == 0 && upper_bound_index(one, 7) == 1);

    assert(first_feasible(1, 100, enough) == 6);  // 5^2 < 30 <= 6^2
    assert(first_feasible(6, 6, enough) == 6);    // lo == hi

    assert(std::lower_bound(a.begin(), a.end(), 3) - a.begin() == 1);
    std::cout << "all asserts passed\n";
}
```

编译运行：

```bash
g++ -std=c++20 -O2 -Wall -Wextra bs.cpp -o bs && ./bs
```

输出 `all asserts passed`。另用 20000 组随机有序数组与标准库逐项对照，无差异；`lo = mid` 错误版本单独运行 2 秒超时仍未退出，确认死循环来自区间未收缩。

## 必须记住的结论

1. **二分搜索的是单调谓词的分界**，不是"数组里有没有 x"；先写谓词，再选区间。
2. **半开区间 `[lo, hi)` + `while (lo < hi)` + `hi = mid` / `lo = mid + 1`**，返回第一个 true；`hi` 可取 `n` 表示不存在。
3. **下取整只能配 `lo = mid + 1`**；要写 `lo = mid` 必须改用上取整 `lo + (hi - lo + 1) / 2`，否则 `hi == lo + 1` 时死循环。
4. **闭区间 `[lo, hi]` 配 `while (lo <= hi)`**，每个 mid 都必须被排除（`mid ± 1`）。
5. **`lower_bound` 返回 `n` 表示全部小于 x**；`upper_bound - lower_bound` 是出现次数，前提有序。
6. **答案二分要求 `feasible` 单调且上下界封闭**；最小可行与最大可行只差中点取整方向。
7. **中点用 `lo + (hi - lo) / 2` 或 `std::midpoint`**；无符号下标禁止 `mid - 1` 到 0 以下。

## 常见误区

> [!warning] 常见误区
> - 背 `+1/-1` 而不声明区间语义，闭区间与半开区间各抄一半。
> - 在 `lo < hi` 的循环里用下取整写 `lo = mid`，遇到相邻区间就死循环。
> - 用 `(lo + hi) / 2` 处理接近 `INT_MAX` 的下标，先溢出再越界。
> - 对没有单调性的谓词二分，得到一个"能过样例"的错误位置。
> - 答案二分的判定内部先乘后比，判定本身溢出，二分方向被带偏。

## 练习

1. 实现 `lower_bound` 与 `upper_bound`，覆盖空数组、单元素、全小于、全大于和重复值；写出循环不变量。
2. 解释 `while (lo < hi)` 中把 `lo = mid + 1` 误写成 `lo = mid` 为什么会在 `hi == lo + 1` 时死循环；给出具体输入和每轮数值。
3. 把"运载能力为 `c` 时能否在 `D` 天内送完包裹"写成谓词，说明单调方向、二分上下界，以及判定中如何避免溢出。

> [!note]- 参考答案（第 1 题）
> 不变量：分界点在 `[lo, hi]`，待检查元素在 `[lo, hi)`；`lo` 左侧全部 `< target`，`hi` 及右侧的元素全部 `>= target`。空数组返回 0，全大于返回 0，全小于返回 `n`；重复值返回第一次出现的位置。

> [!note]- 参考答案（第 2 题）
> 取 `lo = 0, hi = 1`，谓词在 0 处为假。下取整得 `mid = 0`，`lo = mid` 后仍是 0，区间原封不动，下一轮重复。改成 `lo = mid + 1` 后以 `lo == hi` 结束。

> [!note]- 参考答案（第 3 题）
> 谓词 `can(c)`：按顺序装船，超过 `c` 就开新船，最后船数 `<= D`。`c` 越大越可行，求第一个可行值，二分 `[max(单件重量), 总重量]`，上界必可行。判定用 `if (load > c - w)` 避免加法溢出。

## 参考资料

- cppreference：`std::lower_bound`、`std::upper_bound`、`std::ranges::lower_bound`（C++20）。
- ISO C++20 `[alg.binary.search]`；`std::midpoint` 见 `[numeric.ops.midpoint]`。
- Knuth, *TAOCP* Vol. 3, 6.2.1：有序表的二分查找。
- 实测环境：g++ 15.3.0，Linux 6.18.57；断言与随机对照程序均通过。
