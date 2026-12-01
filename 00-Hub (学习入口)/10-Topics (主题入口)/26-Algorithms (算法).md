---
study_stage: reference
review_due:
tags:
  - topic/algorithms
  - topic/learning
---

> [!abstract] 主题入口：算法
> 导航页，不解释机制。`algorithms` 出现在 2 个模块、18 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 算法在各模块的位置

## 01 基础能力

- [00-Foundations Standard (基础能力标准与自测)](<../../01-Foundations (基础能力)/00-Foundations Standard (基础能力标准与自测).md>) — 能答：为什么 `0.1 + 0.2` 可能不等于精确的 `0.3`，工程上应如何比较？
- [01-Arrays and Linked Lists (数组与链表)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/01-Arrays and Linked Lists (数组与链表).md>) — 能答：频繁随机读取与中间插入分别偏向数组还是链表？“链表插入 O(1)”缺了什么前提？
- [02-Stack Queue and Hashing (栈队列与哈希)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/02-Stack Queue and Hashing (栈队列与哈希).md>) — 能答：需要撤销操作、按到达顺序处理任务、快速判重，各选什么结构？哈希判重的边界是什么？
- [03-Heap and Top K (堆与 Top K)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/03-Heap and Top K (堆与 Top K).md>) — 能答：海量流数据只保留最大的 K 个值，为什么通常用大小为 K 的小根堆？
- [04-Tree Traversal and Paths (树遍历与路径)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/04-Tree Traversal and Paths (树遍历与路径).md>) — 能答：树的路径问题为什么不能只套前序遍历模板？递归状态应保存什么？
- [05-Binary Search Trees (二叉搜索树)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/05-Binary Search Trees (二叉搜索树).md>) — 能答：BST 查找为什么可能退化成线性时间？平衡树解决了什么？
- [06-Graphs Union Find and Shortest Paths (图并查集与最短路)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/06-Graphs Union Find and Shortest Paths (图并查集与最短路).md>) — 能答：依赖排序、动态连通和非负权最短路各选什么算法？
- [07-Binary Search (二分查找)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/07-Binary Search (二分查找).md>) — 能答：二分查找循环不终止或越界时，应先检查哪个不变量？
- [08-Sorting Algorithms (排序算法)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/08-Sorting Algorithms (排序算法).md>) — 能答：排序方案除了 O(n log n) 还要比较哪些性质？
- [09-Backtracking and State Space Search (回溯与状态空间搜索)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/09-Backtracking and State Space Search (回溯与状态空间搜索).md>) — 能答：组合问题含重复元素时，为什么“同层去重”和“同路径去重”不能混用？
- [10-One Dimensional Dynamic Programming (一维动态规划)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/10-One Dimensional Dynamic Programming (一维动态规划).md>) — 能答：面对一维 DP，先写代码还是先定义状态？怎样检查初始化？
- [11-Knapsack Dynamic Programming (背包动态规划)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/11-Knapsack Dynamic Programming (背包动态规划).md>) — 能答：0-1 背包一维压缩为何倒序遍历容量，完全背包为何通常正序？
- [12-Interval Dynamic Programming (区间动态规划)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/12-Interval Dynamic Programming (区间动态规划).md>) — 能答：区间 DP 为什么通常按区间长度递增计算？
- [13-Sequence Dynamic Programming (序列动态规划)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/13-Sequence Dynamic Programming (序列动态规划).md>) — 能答：最长递增子序列的 O(n log n) tails 方法为什么不能直接恢复所有 DP 信息？
- [14-Greedy and Sliding Window (贪心与滑动窗口)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/14-Greedy and Sliding Window (贪心与滑动窗口).md>) — 能答：什么时候能用滑动窗口，什么时候贪心选择需要证明？
- [15-String and Bit Algorithms (字符串与位运算)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/15-String and Bit Algorithms (字符串与位运算).md>) — 能答：KMP 失配时为什么不必回退文本指针？位运算实现时最容易忽略什么？
- [01-Discrete Logic Sets and Graphs (离散逻辑、集合与图)](<../../01-Foundations (基础能力)/03-Mathematics and Reasoning (数学与推理)/01-Discrete Logic Sets and Graphs (离散逻辑、集合与图).md>) — 能答：“所有请求都成功”与“存在一个请求成功”如何形式化？程序不变量如何用量词表达？

## 03 C++ 后端

- [03-Iterators Algorithms and Adapters (迭代器算法与适配器)](<../../03-C++ Backend (C++ 后端)/04-STL and Data Structures (STL 与数据结构)/03-Iterators Algorithms and Adapters (迭代器算法与适配器).md>) — 能答：把只支持前向迭代的容器传给需要随机访问的算法，问题出在哪？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：algorithms -->
