---
study_stage: backlog
review_due:
tags: [topic/algorithms, topic/data-structures]
---

# 树遍历与路径

二叉树题只有三件事：以什么顺序碰节点、往下带什么状态、往回带什么答案。空树与路径端点定义清楚后，前中后序、层序、直径与最近公共祖先都是同一副骨架的填法。

## 先看它接在哪

- 前置：[数组与链表](<./01-Arrays and Linked Lists (数组与链表).md>)、[栈队列与哈希](<./02-Stack Queue and Hashing (栈队列与哈希).md>)。
- 后续：[二叉搜索树](<./05-Binary Search Trees (二叉搜索树).md>)、[图、并查集与最短路](<./06-Graphs Union Find and Shortest Paths (图并查集与最短路).md>)、[回溯与状态空间搜索](<./09-Backtracking and State Space Search (回溯与状态空间搜索).md>)。

## 空树与路径端点先定义

约定决定边界：空树高 0 还是 -1、叶高 1 还是 0、直径按点还是按边。本文取空树 0、叶高 1、直径按边，单节点直径 0；直径改按点计加一，高度改按边计减一，递归结构不变。混用两套定义才会差一。

所有权也要先定：示例节点放栈上，裸指针只表达结构；生产代码用容器或智能指针。

## 三种深序只差处理时机

```text
前序：节点 → 左 → 右    进入即处理，适合传状态、序列化
中序：左 → 节点 → 右    BST 上得到有序键
后序：左 → 右 → 节点    退出时汇总，适合高度、直径、释放
```

同一棵树前序 8 3 1 6 4 7 10 14 13，中序 1 3 4 6 7 8 10 13 14，后序 1 4 7 6 3 13 14 10 8；三个函数只差 `push_back` 位置。

时间 $O(n)$，空间是调用栈深 $O(h)$：平衡树 $\log n$，链状树 $n$，十万节点足以溢出。

## 递归的两套设计

参数状态属于"根到当前节点"：深度、前缀和、已选路径，进入更新、退出撤销；返回值属于"当前子树"：高度、节点数、是否平衡、可向上延伸的最优值。高度（深度）要先拿左右结果，所以后序；序列化先写自己，所以前序。

## 显式栈替代调用栈

递归深度由数据决定。前序弹出即访问，先压右再压左；中序沿左链压栈，弹出后访问并转右；后序压"节点 + 是否已展开"，展开标记出栈才访问，避开"上次访问节点"的易错写法。

时间 $O(n)$，空间最坏 $O(n)$；溢出风险移到堆。

Morris 借叶子空指针做线索，中序可到 $O(1)$ 额外空间；代价是改写 `right`，只适用于独占可写的树，只读或并发会出错。内存不紧时优先显式栈。

## 层序的边界在队列快照

分层靠每轮开始时的 `q.size()`：它是本层节点数，新生孩子只进队、不参与本轮。时间 $O(n)$，空间 $O(w)$，完全二叉树最后一层约 $n/2$，最坏 $O(n)$。"BFS 省空间"是误解：宽浅树 BFS 更费，窄深树 DFS 更费。

## 路径问题先问四个问题

先问：端点是否必须是根或叶；能否回到父节点再拐向另一分支；求存在、条数、最大值还是恢复路径；值能否为负。答案不同，算法就不同。

根到叶路径用回溯：进入加入路径，递归孩子，返回弹出；路径和边递归边减目标值，只在叶节点判定。时间 $O(n)$，空间 $O(h)$ 栈加 $O(h)$ 路径。

直径与最大路径和可拐弯，用后序：返回"只走一侧的最大贡献"，同时用左右拼出经过当前节点的路径更新全局。直径按边 `best = max(best, l + r)`；最大路径和把负贡献截断为 0，`best = max(best, 值 + l + r)`，返回 `值 + max(l, r)`。双边和只更新全局，不能上返，否则路径分叉。

## 最近公共祖先

返回值表示"子树里找到的目标，或已确定的 LCA"。左右都非空说明 p、q 分居两侧，当前节点即 LCA；只有一侧非空就上传。前提是两者都存在；缺失时须返回命中数量，为 2 才承认。时间 $O(n)$、空间 $O(h)$；BST 上按键只走一侧可降到 $O(h)$，重复键会让按值定位失去唯一性。

下面程序覆盖三种深序、迭代后序、层序、高度与 LCA，断言即验收标准：

```cpp
#include <algorithm>
#include <cassert>
#include <iostream>
#include <queue>
#include <utility>
#include <vector>

struct TreeNode {
    int value;
    TreeNode* left = nullptr;
    TreeNode* right = nullptr;
    explicit TreeNode(int v) : value(v) {}
};

void preorder(const TreeNode* n, std::vector<int>& out) {
    if (!n) return;
    out.push_back(n->value);
    preorder(n->left, out);
    preorder(n->right, out);
}

void inorder(const TreeNode* n, std::vector<int>& out) {
    if (!n) return;
    inorder(n->left, out);
    out.push_back(n->value);
    inorder(n->right, out);
}

void postorder(const TreeNode* n, std::vector<int>& out) {
    if (!n) return;
    postorder(n->left, out);
    postorder(n->right, out);
    out.push_back(n->value);
}

std::vector<int> postorder_iter(TreeNode* root) {   // 节点 + 是否已展开
    std::vector<int> out;
    std::vector<std::pair<TreeNode*, bool>> st;
    if (root) st.push_back({root, false});
    while (!st.empty()) {
        auto [n, expanded] = st.back();
        st.pop_back();
        if (expanded) {
            out.push_back(n->value);
            continue;
        }
        st.push_back({n, true});
        if (n->right) st.push_back({n->right, false});
        if (n->left) st.push_back({n->left, false});
    }
    return out;
}

std::vector<std::vector<int>> level_order(TreeNode* root) {
    std::vector<std::vector<int>> levels;
    if (!root) return levels;
    std::queue<TreeNode*> q({root});
    while (!q.empty()) {
        std::vector<int> layer;
        for (std::size_t n = q.size(); n > 0; --n) {   // 固定本层大小
            TreeNode* cur = q.front();
            q.pop();
            layer.push_back(cur->value);
            if (cur->left) q.push(cur->left);
            if (cur->right) q.push(cur->right);
        }
        levels.push_back(layer);
    }
    return levels;
}

int height(const TreeNode* n) {
    if (!n) return 0;
    return 1 + std::max(height(n->left), height(n->right));
}

TreeNode* lca(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root || root == p || root == q) return root;
    TreeNode* l = lca(root->left, p, q);
    TreeNode* r = lca(root->right, p, q);
    if (l && r) return root;
    return l ? l : r;
}

int main() {
    // 8 | 3,10 | 1,6,-,14 | -,-,4,7,13
    TreeNode n8(8), n3(3), n10(10), n1(1), n6(6), n14(14);
    TreeNode n4(4), n7(7), n13(13);
    n3.left = &n1; n3.right = &n6; n6.left = &n4; n6.right = &n7;
    n10.right = &n14; n14.left = &n13; n8.left = &n3; n8.right = &n10;
    TreeNode* root = &n8;

    std::vector<int> pre, in, post;
    preorder(root, pre);
    inorder(root, in);
    postorder(root, post);
    assert(pre == std::vector<int>({8, 3, 1, 6, 4, 7, 10, 14, 13}));
    assert(in == std::vector<int>({1, 3, 4, 6, 7, 8, 10, 13, 14}));
    assert(post == std::vector<int>({1, 4, 7, 6, 3, 13, 14, 10, 8}));
    assert(postorder_iter(root) == post);

    auto lv = level_order(root);
    assert(lv.size() == 4 && lv[2] == std::vector<int>({1, 6, 14}));
    assert(level_order(nullptr).empty());
    assert(height(nullptr) == 0 && height(root) == 4);

    assert(lca(root, &n1, &n7) == &n3);
    assert(lca(root, &n3, &n13) == &n8);

    for (int v : pre) std::cout << v << ' ';
    std::cout << "\nh=" << height(root) << " | all asserts passed\n";
}

```

输出两行：前序序列与 `h=4 | all asserts passed`。

## 必须记住的结论

1. 空树高、叶高、直径的计量先约定；混用只差 1，边界全错。
2. 三种深序只差处理时机；时间 $O(n)$、栈 $O(h)$，链状树退化为 $n$。
3. 参数状态进入更新、退出撤销；返回值只汇总子树；要孩子结果用后序，先传状态用前序。
4. 层序靠 `q.size()` 快照分层；BFS 空间 $O(w)$ 最坏 $O(n)$。
5. 可拐弯路径只返回单边贡献；双边答案只更新全局。
6. LCA 默认两目标存在；缺失时带命中计数；BST 的 $O(h)$ 依赖键唯一。

> [!warning] 常见误区
> - 空树高度取 -1、叶又按 1 算，两套定义混用。
> - 认为递归一定安全，链状输入下 $O(n)$ 栈深溢出。
> - 层序不分层，按出队顺序输出，误当逐层结果。
> - 路径和把空孩子当终点，或在非叶节点提前判定成功。
> - 最大路径和把双边和返回给父节点，路径在父节点分叉。
> - LCA 在目标可能缺失时仍用"找到一个就返回"的模板。

## 练习

**第 1 题（动手）** 实现层序遍历与根到叶路径和，覆盖空树、单节点、含负值三条用例，说明队列与递归各保存什么状态。

> [!note]- 参考答案（第 1 题）
> 层序只存队列，靠每轮 `q.size()` 分层；路径和存"路径 + 剩余目标"，叶节点判定 `target == node->value`，失败后 `pop_back`。
>
> 实测（g++ 15.3.0，`-O2 -std=c++20`）：层序 `[8] [3,10] [1,6,14] [4,7,13]`；21 命中路径 `8,3,6,4`，22 不命中；空树层序为空，单节点高 1。

**第 2 题（机制）** 为什么高度、直径、最大路径和都用后序？$O(h)$ 何时退化成 $O(n)$，此时怎么办？

> [!note]- 参考答案（第 2 题）
> 三者都要先知道左右子树结果：高度取较大加一，直径在拼接左右链时更新，最大路径和在拐点合并两侧。信息自底向上，所以是后序。
>
> $O(h)$ 是栈深。平衡树约 $\log n$，链状输入让 $h=n$，8 MB 栈在十万级深度溢出；可改显式栈或 Morris。

**第 3 题（计算）** 对 `-10, 9, 20, null, null, 15, 7` 求最大路径和，写出返回值与全局答案；若返回值改成左右之和，结果会怎样？

> [!note]- 参考答案（第 3 题）
> 路径 15-20-7 的和为 42，是全局最优；9 只构成单臂，未入选。
>
> 在 20 处：左右贡献 15、7，全局更新为 42，向上返回 35。到 -10 处：左 9、右 35，候选 34，仍小于 42。
>
> 若返回双边和，父节点再加便接成"Y"形，不再是简单路径，答案偏大。

## 参考资料

- Cormen 等，*Introduction to Algorithms*，4th ed.，第 10、12 章：二叉树表示与遍历。
- Sedgewick，*Algorithms*，4th ed.，§3.2：递归遍历。
- cppreference，`std::queue`、`std::pair`：C++20 接口与结构化绑定；语言行为以 ISO/IEC 14882:2020 为准。
