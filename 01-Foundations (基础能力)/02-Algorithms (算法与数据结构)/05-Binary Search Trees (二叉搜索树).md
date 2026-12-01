---
study_stage: backlog
review_due:
tags: [topic/algorithms, topic/data-structures]
---

# 二叉搜索树：顺序不变量与高度

BST 只比普通二叉树多一条约定：节点左子树的所有键都小于它，右子树的所有键都大于它。查找、插入、删除都走一条根到叶的路径，所以代价由树高决定，而不是节点数。下面讲清三件事：树为什么退化成链，平衡树用什么换回最坏界，什么时候该改用哈希表。

## 先看它接在哪

- [树遍历与路径](<./04-Tree Traversal and Paths (树遍历与路径).md>)：中序遍历把 BST 读成有序序列。
- [二分查找](<./07-Binary Search (二分查找).md>)：数组版“每步砍一半”，与平衡树同源。
- [栈、队列与哈希](<./02-Stack Queue and Hashing (栈队列与哈希).md>)：哈希表的平均 $O(1)$ 是这里的对照组。

## 顺序不变量约束整棵子树

不变量说的是整棵子树，不是直接孩子。下面每对父子都满足左小右大，却不是 BST：

```text
        10
       /  \
      5    15
       \
       12
```

12 是 10 的左后代却大于 10。验证要自上而下传上下界：左子树继承上界，右子树继承下界；边界需覆盖键的全部取值或用 `std::optional`，否则 `INT_MIN` 哨兵会与合法键相撞。重复键须显式规定（计数、固定一侧或拒绝），只有键唯一时中序才严格递增。

## 查找的代价是树高

每比较一次访问一个节点，成功查找比较次数等于该节点按节点计的深度；一次查找是 $O(h)$。按节点计高度（叶为 1）有 $n \le 2^h-1$，故 $h \ge \lceil\log_2(n+1)\rceil$，这是任意二叉树的高度下界，不是平衡树上界；上界须由具体平衡条件证明。

| 插入顺序 | 高度 | 操作 |
| --- | --- | --- |
| 随机 | 期望 $\approx 4.311\ln n$ | 平均 $O(\log n)$ |
| 升序或降序 | $h=n$ | 最坏 $O(n)$ |

最坏不需要恶意输入：自增主键、时间戳、已排序文件逐行导入，都会产生升序序列。

## 插入顺序决定树形

插入走到空位挂新叶，同一组键、不同顺序得到不同形状。升序插入时每个新键沿右链到底，树退化成链表。“平均 $O(\log n)$”是对插入顺序取的，不是对键集合取的。

## 删除的三个情况

1. 叶节点：直接摘除。
2. 只有一个孩子：孩子接替。
3. 两个孩子：中序后继（右子树最小值）替换键，再删除后继原位。

后继没有左孩子——有左孩子就有更小的键——所以它的删除只落入前两种情况，递归一次即终止。若节点带卫星数据，复制键会破坏对象身份，应搬运整个 payload。

## 平衡树买回最坏界

AVL 给节点记高度，要求 $|h_L-h_R| \le 1$，由最少节点递推 $N(0)=0,N(1)=1,N(h)=1+N(h-1)+N(h-2)$ 得 $h=O(\log n)$，最坏也是 $O(\log n)$。旋转只改局部指针，不改变中序顺序：

| 失衡 | 修复 |
| --- | --- |
| LL | 右旋 |
| RR | 左旋 |
| LR | 先左旋左孩子，再右旋 |
| RL | 先右旋右孩子，再左旋 |

插入只需修复最先失衡的祖先；删除可能让多个祖先依次失衡，需一路向上。红黑树用颜色换更松的界 $h \le 2\log_2(n+1)$，插入至多 2 次、删除至多 3 次旋转，更新更省、查找略长。`std::map` 与 `std::set` 通常用红黑树，但标准只要求 $O(\log n)$，不规定树型。分支因子更大的 B/B+ 树适配磁盘页，跳表用随机层级取得期望 $O(\log n)$。

## 增强 BST

每个节点维护子树大小，可沿路径在 $O(h)$ 内求第 k 小或 rank；还可维护区间聚合。插入、删除与旋转时必须同步更新这些增强字段。

下一步：[图、并查集与最短路](<./06-Graphs Union Find and Shortest Paths (图并查集与最短路).md>)。

## 与哈希表和有序数组的取舍

哈希表平均 $O(1)$ 的前提是哈希均匀、负载因子受控；冲突集中时最坏 $O(n)$，且没有顺序、范围与前驱后继。平衡树用 $O(\log n)$ 换这些能力。

| 需求 | 选择 | 代价 |
| --- | --- | --- |
| 只要等值查找 | 哈希表 | 无序，最坏 $O(n)$ |
| 有序、范围、前驱 | 平衡树 | 常数更大 |
| 数据静态 | 排序数组加二分 | 插入 $O(n)$ |

## 完整实现与实测

程序共用一份插入逻辑：`balance=false` 是 BST，`true` 是 AVL；`erase` 只演示 BST 删除，AVL 删除还需沿路径再平衡。示例拒绝重复键；若计数重复值，应在节点存计数。将相等键固定放一侧不一定经旋转保持，不能直接用于 AVL。

```cpp
// C++20：同一组键在普通 BST 与 AVL 上的高度
#include <algorithm>
#include <cassert>
#include <cstdlib>
#include <iostream>
#include <vector>

struct Node {
    int key;
    Node* left = nullptr;
    Node* right = nullptr;
    int height = 1;                 // 空树记 0，叶节点记 1
};

int height(const Node* n) { return n ? n->height : 0; }

void update(Node* n) {
    n->height = 1 + std::max(height(n->left), height(n->right));
}

Node* rotate_right(Node* y) {
    Node* x = y->left;
    y->left = x->right;
    x->right = y;
    update(y);
    update(x);
    return x;
}

Node* rotate_left(Node* x) {
    Node* y = x->right;
    x->right = y->left;
    y->left = x;
    update(x);
    update(y);
    return y;
}

Node* rebalance(Node* n) {
    update(n);
    int bf = height(n->left) - height(n->right);
    if (bf > 1) {
        if (height(n->left->left) < height(n->left->right))
            n->left = rotate_left(n->left);     // LR
        return rotate_right(n);                 // LL
    }
    if (bf < -1) {
        if (height(n->right->right) < height(n->right->left))
            n->right = rotate_right(n->right);  // RL
        return rotate_left(n);                  // RR
    }
    return n;
}

Node* insert(Node* n, int key, bool balance) {
    if (!n) return new Node{key};
    if (key < n->key) n->left = insert(n->left, key, balance);
    else if (key > n->key) n->right = insert(n->right, key, balance);
    else return n; // 拒绝重复键：旋转后仍保持严格 BST 序
    return balance ? rebalance(n) : (update(n), n);
}

int search_steps(const Node* root, int key) {
    int steps = 1;
    while (root && root->key != key) {
        root = key < root->key ? root->left : root->right;
        ++steps;
    }
    return root ? steps : -steps;   // 负数表示未命中
}

void inorder(const Node* n, std::vector<int>& out) {
    if (!n) return;
    inorder(n->left, out);
    out.push_back(n->key);
    inorder(n->right, out);
}

Node* erase(Node* root, int key) {
    if (!root) return nullptr;
    if (key < root->key) root->left = erase(root->left, key);
    else if (key > root->key) root->right = erase(root->right, key);
    else {
        if (!root->left) { Node* r = root->right; delete root; return r; }
        if (!root->right) { Node* l = root->left; delete root; return l; }
        Node* succ = root->right;       // 中序后继：右子树最小值
        while (succ->left) succ = succ->left;
        root->key = succ->key;          // 真实实现要搬运完整 payload
        root->right = erase(root->right, succ->key);
    }
    update(root);
    return root;
}

int main() {
    Node* chain = nullptr;
    for (int k = 1; k <= 7; ++k) chain = insert(chain, k, false);
    std::cout << "BST n=7 height=" << chain->height
              << " steps(7)=" << search_steps(chain, 7) << '\n';
    assert(chain->height == 7);
    assert(search_steps(chain, 7) == 7);

    Node* avl = nullptr;
    for (int k = 1; k <= 7; ++k) avl = insert(avl, k, true);
    std::cout << "AVL n=7 height=" << avl->height
              << " bf=" << height(avl->left) - height(avl->right) << '\n';
    avl = insert(avl, 4, true); // 重复键不增加节点
    assert(avl->height == 3);
    assert(std::abs(height(avl->left) - height(avl->right)) <= 1);

    std::vector<int> out;
    avl = erase(avl, 4);                // 4 在 AVL 里有两个孩子
    inorder(avl, out);
    assert(out.size() == 6);
    assert(std::is_sorted(out.begin(), out.end()));
    assert(search_steps(avl, 4) < 0);
    std::cout << "after erase 4: size=" << out.size() << " sorted=ok\n";
}
```

```console
$ g++ -std=c++20 -O2 -Wall -Wextra bst_demo.cpp -o bst_demo && ./bst_demo
BST n=7 height=7 steps(7)=7
AVL n=7 height=3 bf=0
after erase 4: size=6 sorted=ok
```

7 个键升序入 BST 得高度 7，查 7 比较 7 次；同样的键入 AVL 高度 3，平衡因子 0。

## 必须记住的结论

1. 键唯一时中序严格递增；不变量约束整棵子树，不是父子对。
2. 三种操作都是 $O(h)$；$h=O(\log n)$ 只在树平衡时成立。
3. 平均 $O(\log n)$ 以随机插入为前提；升序或降序插入最坏 $O(n)$。
4. 删除双子节点用中序后继；后继无左孩子；从右子树搜索后继仍可能经过 $O(h)$ 层。
5. 读多写少选 AVL（界更紧）；写多选红黑树（旋转更少）。
6. 需要顺序、范围、前驱时选平衡树；只需等值查找且能接受无序时选哈希表。

> [!warning] 常见误区
> - “左孩子 < 父 < 右孩子就是 BST。” 只查了父子对，跨层后代可能越界。
> - “BST 查找是 $O(\log n)$。” 那是随机插入下的期望，链上是 $O(n)$。
> - “红黑树比 AVL 更平衡。” 红黑树界更松，换来更新时更少旋转。
> - “删除双子节点复制键就行。” 带卫星数据或身份时应搬运整个 payload。
> - “哈希表 $O(1)$，所以总该优先。” 无序、无范围，最坏 $O(n)$，还有 rehash 抖动。

## 练习

1. 把 1 到 7 升序插入 BST，写出高度与查 7 的比较次数；再按 4,2,6,1,3,5,7 插入，说明差异来源。
2. 删除有两个孩子的节点时，为什么中序后继至多只有一个孩子？后继是叶节点时，这次删除归入哪种情况？
3. 场景要求范围查询、高频插入、偶尔有序导出，在哈希表、平衡树、排序数组间选型，说明平均与最坏复杂度。

> [!note]- 参考答案（第 1 题）
> 升序插入形成右链，高度 7，查 7 要比较 7 次；按 4,2,6,1,3,5,7 插入得到满二叉树，高度 3，查 7 只需 3 次。形状只由插入顺序决定，与键集合无关。

> [!note]- 参考答案（第 2 题）
> 后继是右子树最小值，若有左孩子就存在更小的键，矛盾，故它只有右孩子或没有孩子。后继是叶节点时归入“叶节点”，有右孩子时归入“只有一个孩子”。AVL 删除引起的高度变化会沿祖先链传播，可能每层都要旋转。

> [!note]- 参考答案（第 3 题）
> 选平衡树：范围查询为 $O(\log n + k)$，完整有序导出为 $O(n)$，插入最坏 $O(\log n)$。哈希表无法范围查询，导出要额外排序 $O(n\log n)$；排序数组插入 $O(n)$，高频写入不可接受。

## 参考资料

- CLRS《算法导论》第 4 版，第 12–13 章（BST 与红黑树）
- Knuth, TAOCP Vol.3, 6.2.2–6.2.3
- Adelson-Velsky 与 Landis, 1962：AVL 树的原始论文
- Devroye, 1986：随机 BST 的期望高度约为 $4.311\ln n$
- ISO/IEC 14882:2020 [container.requirements]：`std::map` 的 $O(\log n)$ 保证
- 实测环境：g++ 15.3.0，Linux 6.18.57，`-std=c++20 -O2`
