---
study_stage: backlog
review_due:
tags: [topic/algorithms, topic/data-structures]
---

# 栈、队列与哈希

栈、队列、哈希表各管一件事：哪些状态还没处理完、按什么顺序处理、怎样不比较就找回一个键。三者的正确性各靠一条不变量：单调性、发现次序、等价关系；下面的复杂度结论也都带前提。

## 先看它接在哪

- 前置：[数组与链表](<./01-Arrays and Linked Lists (数组与链表).md>)、[计算机系统总览](<../01-CS Core (计算机核心)/01-Computer System Overview (计算机系统总览).md>)
- 向下：[堆与 Top K](<./03-Heap and Top K (堆与 Top K).md>)、[树遍历与路径](<./04-Tree Traversal and Paths (树遍历与路径).md>)

## 栈：记录尚未闭合的状态

栈后进先出，适合表达尚未闭合的调用、括号与区间：最近打开的对象最先关闭，调用栈、表达式求值、DFS 迭代都靠这条性质。

单调栈在栈内维持单调序列，用弹栈一次性结算被弹元素。内层 `while` 看着嵌套，但每个下标只入栈、出栈各一次，总迭代不超过 $n$，整体是 $O(n)$；前提是每个元素只压一次，允许重复压栈的变体不适用这套论证。

比较符按题意选：`a[st.back()] < a[i]` 时相等元素不算更大，改成 `<=` 后重复值的边界会整体错位。柱状图最大矩形用单调递增栈，较矮柱出现时确定右边界，首尾哨兵统一清空；接雨水可按凹槽层结算，或用相向双指针维护左右最大值。

## 队列：按发现顺序推进

示例假定源点和所有邻接点均为合法下标。无权图 BFS 按边数逐层扩展，第一次到达即最少边数；$O(V+E)$ 的前提是邻接表，邻接矩阵下 $O(V^2)$。

标记时机最易错：必须在入队时置 `dist`。等出队才标记，同一节点会被每个未标记前驱各入队一次，队列涨到边数级。

多源 BFS 把所有源点一次入队，等价于添加一个以零权边连接所有源点的虚拟超级源；层数记进 `dist` 或按队列长度分层，混用会多算一步。

## 双端队列与 0-1 BFS

`std::deque` 两端插入删除摊还 $O(1)$，中间插入 $O(n)$；两端操作后引用与指针仍有效，但全部迭代器失效。

边权只有 0 和 1 时，队列始终是“距离 $d$ 段 + 距离 $d+1$ 段”，于是权 0 的转移用 `push_front`，权 1 的用 `push_back`，队首即最小距离，复杂度 $O(V+E)$。

前提严格是“非 0 即 1”；一般非负权会出现 $d+2$、$d+5$ 等层级，两段结构不成立，必须换 Dijkstra。同一节点可能多次入队，放松条件写 `nd >= dist[v]` 跳过。

## 优先队列：按优先级而非到达顺序

`std::priority_queue` 默认大顶堆，底层是 `vector` 上的二叉堆：`push`/`pop` 为 $O(\log n)$，`top` 为 $O(1)$，小顶堆传 `std::greater<>`。边权不等的单源最短路用 Dijkstra；惰性二叉堆加邻接表一般为 $O(V+E\log(E+1))$，简单图可简写为 $O((V+E)\log V)$；边权为负则前提破坏，改用 Bellman-Ford。Dijkstra 的惰性删除写法会让堆内元素达 $O(E)$。

## 哈希表：把键映射到桶

两条硬性要求：相等的键必须同哈希，否则 `find` 会漏；哈希要均匀铺开，否则冲突集中，桶退化成链表或长探测链。

- 链地址：每桶挂一条链，负载因子可大于 1，删除简单，节点分散在堆上。
- 开放寻址：表内探测找空位，负载因子必须小于 1；线性探测有主聚集，删除要留墓碑，否则截断探测链。

$\alpha=n/m$ 决定平均性能：链地址平均 $O(1+\alpha)$，前提是简单均匀哈希；在理想均匀探测下，开放寻址的不成功查找期望探测数至多 $1/(1-\alpha)$；线性探测有聚集，不可直接套用该界。超过 `max_load_factor` 触发 rehash：单次插入最坏 $O(n)$，摊还 $O(1)$，前提是容量按常数倍增长。最坏仍是 $O(n)$：全落一桶或刻意碰撞。

rehash 使全部迭代器失效；`insert` 不触发 rehash 时不失效引用与指针；`erase` 只失效被删元素的迭代器。要顺序遍历就换有序容器。

`operator[]` 在键不存在时会插入默认值，只查询用 `find`/`contains`；`reserve` 只减少已知规模下的 rehash，不保证顺序；自定义键要有与哈希一致的相等关系。

三种模式：集合判重、计数映射、值到位置；第三种只记首次出现，重复键不覆盖。

## 如何选择

| 需求 | 首选结构 | 前提与代价 |
| --- | --- | --- |
| 最近未匹配对象 | 栈 | LIFO，弹栈即结算 |
| 按层取最少边数 | 队列 | 边权相同 + 邻接表 |
| 边权仅 0 或 1 | 双端队列 | 0-1 BFS；一般权不可 |
| 近似常数判重 | 哈希表 | 平均 $O(1)$，无序 |
| 有序键与范围查询 | 平衡树 | $O(\log n)$ 换顺序 |

## 完整示例

```cpp
// 完整示例：单调栈、BFS、两数和（编译命令见文末）
#include <cassert>
#include <iostream>
#include <optional>
#include <queue>
#include <unordered_map>
#include <utility>
#include <vector>

// 单调栈：answer[i] 为右侧第一个严格更大元素的下标，不存在则 -1。
std::vector<int> next_greater(const std::vector<int>& a) {
    const int n = static_cast<int>(a.size());
    std::vector<int> answer(n, -1), st;  // st 存下标，对应值单调不增
    for (int i = 0; i < n; ++i) {
        while (!st.empty() && a[st.back()] < a[i]) {
            answer[st.back()] = i;
            st.pop_back();
        }
        st.push_back(i);
    }
    return answer;
}

// 无权图 BFS：dist[v] 是从 src 出发的最少边数，-1 表示不可达。
std::vector<int> bfs_distance(const std::vector<std::vector<int>>& g, int src) {
    std::vector<int> dist(g.size(), -1);
    std::queue<int> q;
    dist[src] = 0;                       // 入队即标记，杜绝重复入队
    q.push(src);
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        for (int v : g[u]) {
            if (dist[v] != -1) continue;
            dist[v] = dist[u] + 1;
            q.push(v);
        }
    }
    return dist;
}

// 值到位置：返回下标对 (较小, 较大)，不存在返回 nullopt。
std::optional<std::pair<int, int>> two_sum(const std::vector<int>& a, int target) {
    std::unordered_map<long long, int> first_seen;  // 只记第一次出现的位置
    for (int i = 0; i < static_cast<int>(a.size()); ++i) {
        auto need = static_cast<long long>(target) - a[i];
        auto it = first_seen.find(need);
        if (it != first_seen.end()) return std::pair{it->second, i};
        first_seen.try_emplace(a[i], i);            // 已存在则不覆盖
    }
    return std::nullopt;
}

int main() {
    // 1. 单调栈：相等的 2 不算“更大”，所以下标 2 的答案不是它本身。
    assert(next_greater({2, 1, 2, 4, 3}) == std::vector<int>({3, 2, 3, -1, -1}));
    std::cout << "next_greater: 3 2 3 -1 -1\n";

    // 2. BFS：0-1, 0-2, 2-3 三层，1 到 3 须经 0 和 2。
    std::vector<std::vector<int>> g{{1, 2}, {0}, {0, 3}, {2}};
    assert(bfs_distance(g, 0) == std::vector<int>({0, 1, 1, 2}));
    std::cout << "bfs_dist: 0 1 1 2\n";

    // 3. 两数和：{3,1,4,1,5} 命中 (1,4)；重复的 1 不覆盖首个位置。
    auto hit = two_sum({3, 1, 4, 1, 5}, 6);
    assert(hit.has_value() && hit->first == 1 && hit->second == 4);
    assert(!two_sum({1, 2}, 100).has_value());
    std::cout << "two_sum: (1,4), miss=nullopt\n";
    std::cout << "done\n";
}
```

`g++ -std=c++20 -O2 -Wall -Wextra demo.cpp -o demo && ./demo`，全部 `assert` 通过，输出：

```text
next_greater: 3 2 3 -1 -1
bfs_dist: 0 1 1 2
two_sum: (1,4), miss=nullopt
done
```

## 必须记住的结论

1. 单调栈是 $O(n)$，前提是每个下标只入栈一次。
2. `<` 与 `<=` 决定重复值能否当边界，逐题确认。
3. 无权图 BFS 的 $O(V+E)$ 依赖邻接表，邻接矩阵下 $O(V^2)$。
4. 距离在入队时标记，出队时标记会让节点重复入队。
5. 0-1 BFS 只对 0/1 权成立；一般非负权用 Dijkstra；惰性二叉堆加邻接表一般为 $O(V+E\log(E+1))$。
6. 哈希平均 $O(1)$ 的前提是均匀哈希且负载因子受控；最坏 $O(n)$，rehash 那次插入也是 $O(n)$。
7. rehash 使全部迭代器失效，`erase` 只失效被删元素。

> [!warning] 常见误区
> - 见嵌套 `while` 就判单调栈 $O(n^2)$，忽略每个元素只出栈一次。
> - BFS 出队才标记，同一节点被多个前驱重复入队。
> - 拿普通 BFS 或 0-1 BFS 跑一般非负权图，得到的是边数最短而非权和最小。
> - 把平均 $O(1)$ 当无条件结论，忽略负载因子。
> - rehash 后继续用旧迭代器，或以为删一个元素会失效别的迭代器。

## 练习

**第 1 题（动手）** 实现括号匹配，再写出“只统计左右括号数量相等”的错误版本，说明计数版为什么过不了 `")("`。

> [!note]- 参考答案（第 1 题）
> 正确版把左括号压栈，遇右括号时栈空或栈顶不匹配即失败，结束时栈必须为空；计数版只比较左右总数。
>
> `")("` 总数配平，但首个字符就让右括号多于左括号，栈版第一步即失败：总数是全局量，匹配要求每个前缀都满足右括号数不超过左括号数。

**第 2 题（机制）** 0-1 BFS 为什么能用双端队列替代优先队列？把 `w == 0` 也改成压队尾会退化成什么？

> [!note]- 参考答案（第 2 题）
> 队列里只有距离 $d$ 与 $d+1$ 两段：权 0 落在前段开头，权 1 落在后段末尾，队首始终最小，等价于只有两个键值的优先队列。一般非负权会出现 $d+2$、$d+5$ 等层级，两段结构失效，只能用堆。
>
> 若仍保留距离松弛并允许重复入队，全压队尾是队列式反复松弛，不再保证按最小距离弹出，也不再具有上述线性复杂度保证；若同时改成普通 BFS 的首次访问即定值，则可能错过 0 权捷径。

**第 3 题（计算）** 8 个桶装 6 个元素、`max_load_factor` 为 1.0，再插 10 个新键，按“容量翻倍、$\alpha\le1$”至少几次 rehash？

> [!note]- 参考答案（第 3 题）
> 插入第 3 个新键前已有 8 个元素，第 3 个使数量变成 9，超过 8 桶阈值，于是扩到 16 桶。后续插至 16 个时负载因子恰为 1，不超过阈值，因此共 1 次 rehash；若再插第 11 个新键才会扩到 32。几何扩容时累计搬迁量是几何级数，均摊到每次为常数，但触发扩容那次仍是 $O(n)$。

## 参考资料

- cppreference（C++20）与 ISO/IEC 14882:2020 [unord.req]：复杂度与失效规则的依据。
- Cormen 等，*Introduction to Algorithms* 3rd ed.，第 11、22、24 章。
- Knuth，*TAOCP* Vol. 3，6.4 节 — 冲突解决与负载因子分析。
- libstdc++（GCC 15.3.0）：`max_load_factor()` 默认 1.0。
