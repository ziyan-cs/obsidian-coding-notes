---
study_stage: backlog
review_due:
tags: [topic/algorithms, topic/data-structures]
---

# 图的表示、遍历与最短路

同一张图，存储方式决定遍历代价，边权决定最短路算法是否成立。下面按五步走，每步给出代价与前提。

## 先看它接在哪

邻接表就是数组套链表，见 [01-Arrays and Linked Lists (数组与链表)](<./01-Arrays and Linked Lists (数组与链表).md>)；DFS 的递归写法见 [04-Tree Traversal and Paths (树遍历与路径)](<./04-Tree Traversal and Paths (树遍历与路径).md>)；Dijkstra 依赖的堆见 [03-Heap and Top K (堆与 Top K)](<./03-Heap and Top K (堆与 Top K).md>)。

下一步：[二分查找](<./07-Binary Search (二分查找).md>)。

## 表示法决定一次遍历的代价

图由 $V$、$E$ 构成；有向/无向、有权/无权决定读入方式。两种存储的差别在代价，不在风格。

| 表示 | 空间 | 单次操作 |
|---|---|---|
| 邻接表 | $O(V+E)$ | 枚举出边 $O(\deg u)$，查边 $O(\deg u)$ |
| 邻接矩阵 | $O(V^2)$ | 查边 $O(1)$，枚举出边 $O(V)$ |

无向图一条边存两次，统计边数别拿邻接项数当边数；自环、重边、编号起点读入时定死，否则入度与并查集全错位。

## BFS 与 DFS 是同一份邻接表的两种展开

BFS 用队列按层推进，第一次到达的层数即最少边数，这是无权最短路的依据。DFS 用栈或递归深入，进出时间支撑连通分量与环检测。两者在邻接表上 $O(V+E)$，矩阵上 $O(V^2)$。

有向图判环要三色：白为未进入，灰为在当前递归栈上，黑为子树已完成。命中灰色即有环，命中黑色不是环——单一 `visited` 布尔值分不清这两者。无向简单图可跳过返回父节点的那条边；在允许重边的图中须按边 ID 只跳过进入时那一条，否则两条平行边构成的环会漏判。

## 拓扑排序：数不出来就是有环

Kahn 把入度 0 的点入队，弹出后删边；输出点数小于 $V$ 当且仅当有环——环上每点入度至少 1，永远等不到释放。拓扑序只对 DAG 存在且不唯一；要字典序最小换成最小堆，$O((V+E)\log V)$（邻接表 + 二叉堆）。

拓扑排序接口可用 `optional<vector<int>>` 区分：有环返回 `nullopt`，空图返回有效的空序列。

## 并查集：只回答是否同一集合

`find` 取代表元，`unite` 合并。路径压缩将查询路径缩短；示例用路径减半，把节点指向祖父。按大小让小集合挂到大集合，按秩则让较低秩根挂到较高秩根；路径压缩后秩只是高度的上界。两者合用，均摊 $O(\alpha(n))$，$\alpha$ 在 $n<10^{600}$ 时不超过 4；仅按大小或按秩合并可保证单次 $O(\log n)$；仅路径压缩不保证单次对数时间。它只加边不删边，也不留路径，能判连通、能跑 Kruskal，不能回答"怎么走"。

## 最短路：先看边权，再看单源还是全源

| 条件 | 算法 | 代价与前提 |
|---|---|---|
| 无权/等权 | BFS | $O(V+E)$，邻接表 |
| 权仅 0/1 | 0-1 BFS（双端队列） | $O(V+E)$，邻接表 |
| 非负权、单源 | Dijkstra + 二叉堆 | $O(V+E\log(E+1))$，邻接表 + 惰性堆 |
| 有负边、判负环 | Bellman-Ford | $O(VE)$，边表 |
| DAG 单源 | 拓扑序上松弛 | $O(V+E)$，邻接表 |
| 全源、$V$ 小 | Floyd-Warshall | $O(V^3)$、空间 $O(V^2)$，邻接矩阵 |

## Dijkstra 的不变量由非负权撑住

每次取距离最小的未定点 $u$，就把 `dist[u]` 当最终值。反证：更短路径必从某个未定点 $x$ 转入，而 $dist[x]\ge dist[u]$；只有边权非负才保证 $dist[x]+w\ge dist[u]$，矛盾。

负权拆掉这一步。取 $0\to1=1$、$0\to2=2$、$2\to1=-2$、$1\to3=1$：Dijkstra 先定 1（距离 1）并把 3 定成 2；之后处理 2 时算出到 1 的距离只有 0，但 1 已定不再展开，3 停在 2，真值是 1。它在这里不是慢，是错。

示例将 `INF` 及以上距离视为不可表示，需保证所需最短距离小于 `INF`；恢复路径可在松弛时记录 `parent[v]=u`。

堆实现不做 decrease-key，把新距离再入堆，弹出时跳过已完成条目，堆中最多 $O(E+1)$ 条，$O(V+E\log(E+1))$；简单图中可简写为 $O((V+E)\log V)$；斐波那契堆真做 decrease-key 为 $O(E+V\log V)$，常数大。

## Bellman-Ford：用轮数换负权

对所有边做 $V-1$ 轮松弛，无可达负环影响目标时，存在至多 $V-1$ 条边的最短简单路径；第 $V$ 轮仍能松弛即存在可达负环。$O(VE)$（边表），某轮无更新可提前退出；SPFA 平均更快，最坏仍 $O(VE)$。

## Floyd 的定位：全源，买的是 $V^3$

$d[i][j]$ 放矩阵，$k$ 必须在最外层，否则会用到没算好的值。$O(V^3)$ 时间、$O(V^2)$ 空间，允许负边不允许负环（对角线为负即是）。$V$ 几百以内才划算，更大用 $V$ 次 Dijkstra 或 Johnson。

## 实测：断言即证据

程序覆盖并查集、Dijkstra、Bellman-Ford，`main` 逐条断言，其中包括"负权下 Dijkstra 给 2、Bellman-Ford 给 1"。Kahn 与 Floyd 价值在前提与定位，正文已交代，不再贴出。

```cpp
#include <cassert>
#include <iostream>
#include <limits>
#include <numeric>
#include <queue>
#include <vector>

using Edge = std::pair<int, long long>;  // to, weight
using Graph = std::vector<std::vector<Edge>>;
struct WEdge { int u, v; long long w; };
constexpr long long INF = std::numeric_limits<long long>::max() / 4;

class DisjointSet {
    std::vector<int> parent_, size_;
public:
    explicit DisjointSet(int n) : parent_(n), size_(n, 1) {
        std::iota(parent_.begin(), parent_.end(), 0);
    }
    int find(int x) {
        while (x != parent_[x]) {
            parent_[x] = parent_[parent_[x]];  // 路径减半
            x = parent_[x];
        }
        return x;
    }
    bool unite(int a, int b) {
        a = find(a);
        b = find(b);
        if (a == b) return false;
        if (size_[a] < size_[b]) std::swap(a, b);
        parent_[b] = a;
        size_[a] += size_[b];
        return true;
    }
};

// 前置条件：边权非负，否则结果不保证是最短路
std::vector<long long> dijkstra(const Graph& g, int s) {
    std::vector<long long> dist(g.size(), INF);
    std::vector<char> done(g.size(), false);
    using State = std::pair<long long, int>;
    std::priority_queue<State, std::vector<State>, std::greater<State>> pq;
    dist[s] = 0;
    pq.push({0, s});
    while (!pq.empty()) {
        auto [d, u] = pq.top();
        pq.pop();
        if (done[u]) continue;  // 过期条目
        done[u] = true;
        for (auto [v, w] : g[u]) {
            if (d > INF - w) continue;  // 防加法溢出
            if (dist[v] > d + w) {
                dist[v] = d + w;
                pq.push({dist[v], v});
            }
        }
    }
    return dist;
}

// 前提：n > 0、端点合法，所有中间和均在 long long 范围内且小于 INF
// 返回 false 表示从 s 可达负环
bool bellman_ford(int n, const std::vector<WEdge>& es, int s,
                  std::vector<long long>& dist) {
    dist.assign(n, INF);
    dist[s] = 0;
    for (int round = 0; round < n - 1; ++round) {
        bool changed = false;
        for (const auto& e : es) {
            if (dist[e.u] == INF) continue;
            if (dist[e.u] + e.w < dist[e.v]) {
                dist[e.v] = dist[e.u] + e.w;
                changed = true;
            }
        }
        if (!changed) break;  // 提前收敛
    }
    for (const auto& e : es)
        if (dist[e.u] != INF && dist[e.u] + e.w < dist[e.v]) return false;
    return true;
}

int main() {
    DisjointSet dsu(6);
    assert(dsu.unite(0, 1) && dsu.unite(1, 2));
    assert(!dsu.unite(0, 2));  // 已在同一集合
    assert(dsu.find(0) == dsu.find(2) && dsu.find(0) != dsu.find(3));

    // 0=s 1=a 2=b 3=t，其中 2->1 是负权边
    std::vector<WEdge> es{{0, 1, 1}, {0, 2, 2}, {2, 1, -2}, {1, 3, 1}, {2, 3, 5}};
    Graph g(4);
    for (const auto& e : es) g[e.u].push_back({e.v, e.w});

    auto dij = dijkstra(g, 0);
    assert(dij[3] == 2);  // 错：真实最短路 0-2-1-3 = 1
    std::vector<long long> bf;
    assert(bellman_ford(4, es, 0, bf));
    assert(bf[3] == 1 && bf[3] < dij[3]);

    std::vector<long long> bad;
    assert(!bellman_ford(2, {{0, 1, 1}, {1, 0, -2}}, 0, bad));  // 负环

    std::cout << dij[3] << ' ' << bf[3] << '\n';  // 2 1
    return 0;
}
```

```console
$ g++ -std=c++20 -O2 -Wall -Wextra graph.cpp -o graph && ./graph
2 1
```

GCC 15.3.0 下无警告、断言全过。`2 1` 是 3 号点的距离：Dijkstra 给 2，Bellman-Ford 给 1。

## 必须记住的结论

- 邻接表 $O(V+E)$、按度数枚举出边；邻接矩阵 $O(V^2)$、$O(1)$ 查边。遍历代价随存储而变。
- BFS 在无权或相同非负权下给最短路；有向图判环要三色，无向图按边 ID 跳过进入时的父边以处理重边。
- 拓扑序存在当且仅当无环，Kahn 输出不足 $V$ 点即为有环；字典序最小要最小堆。
- 并查集配路径压缩与按秩合并，均摊 $O(\alpha(n))$；只加边、不给路径。
- Dijkstra 要非负权，因为"出堆即最终"依赖 $dist[x]+w\ge dist[u]$；有负边改用 Bellman-Ford，$O(VE)$，第 $V$ 轮仍松弛即负环。
- Floyd 是 $O(V^3)$ 全源算法，$k$ 必须在最外层，允许负边不允许负环。
- 选型顺序：边权、单源/全源、最后才是数据结构；堆与邻接表是上述复杂度的前提。

> [!warning] 常见误区
> - "Dijkstra 加个负权判断就能用"。负权破坏的是不变量，不是实现细节：实测它给 2，真值 1。
> - "一个 `visited` 就能判环"。有向图必须区分"在栈上"与"已完成"。
> - "Floyd 三重循环顺序随意"。标准原地递推需要 $k$ 在最外层；其他顺序不保证得到正确结果。
> - "$O(V+E)$ 是无条件的"。前提是邻接表，矩阵上是 $O(V^2)$。

## 练习

**第 1 题（机制）** 对边集 $0\to1(1)$、$0\to2(2)$、$2\to1(-2)$、$1\to3(1)$，写出 Dijkstra 的弹出顺序与各点最终距离，指出不变量在哪一步被违反。

**第 2 题（设计）** 无向图 $n,m\le2\times10^5$，边权 $1..10^9$：加边后判两点连通，并求单源最短路。选算法，给复杂度与溢出处理。

**第 3 题（分析）** Bellman-Ford 报负环，但业务只要某两点最短路。如何定位负环，此时"最短路"还能怎么定义？

> [!note]- 参考答案（第 1 题）
> 依照示例中 `std::pair` 的字典序比较，弹出并处理的顺序是 0(0)、1(1)、2(2)、3(2)；处理 2 时把 1 改成 0 并再入堆，但 1 已处理，随后弹出该条目时跳过。最终 `dist = {0, 0, 2, 2}`，违反发生在弹出 1 之后：`dist[2]=2` 看似更远、不会改进已定点，但 $2\to1$ 的 $-2$ 把 1 改回 0，3 便停在 2。

> [!note]- 参考答案（第 2 题）
> 连通性用并查集，每次 $O(\alpha(n))$；最短路用 Dijkstra + 二叉堆 + 邻接表，$O((V+E)\log V)$。距离上界 $2\times10^5\times10^9=2\times10^{14}$，`long long` 足够；`INF` 取 `LLONG_MAX/4`，松弛前判 `d > INF - w`。

> [!note]- 参考答案（第 3 题）
> 跑满 $V$ 轮，第 $V$ 轮仍被松弛的点必在负环上或其下游，沿 `parent` 回溯 $V$ 步即落进环内。仅当源点能到达某负环，且该负环能到达目标时，该对点的路径权无下界；若目标不可达则报告不可达，若负环不能到达目标，其最短距离仍可能有限。要重建某个负环，需在松弛时正确记录前驱并从第 $V$ 轮更新的点回溯；限步数 DP 是修改问题后的另一种定义。

## 参考资料

- Cormen《Introduction to Algorithms》4th ed.，第 22–25 章。
- [cp-algorithms: Dijkstra](https://cp-algorithms.com/graph/dijkstra.html)、[Bellman-Ford](https://cp-algorithms.com/graph/bellman_ford.html)、[Floyd-Warshall](https://cp-algorithms.com/graph/all-pair-shortest-path-floyd-warshall.html)。
- [cppreference: std::priority_queue](https://en.cppreference.com/w/cpp/container/priority_queue)，小顶堆写法。
