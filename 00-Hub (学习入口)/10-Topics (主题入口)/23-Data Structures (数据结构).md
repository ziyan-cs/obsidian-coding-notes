---
study_stage: reference
review_due:
tags:
  - topic/data-structures
  - topic/learning
---

> [!abstract] 主题入口：数据结构
> 导航页，不解释机制。`data-structures` 出现在 3 个模块、11 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 数据结构在各模块的位置

## 01 基础能力

- [01-Arrays and Linked Lists (数组与链表)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/01-Arrays and Linked Lists (数组与链表).md>) — 能答：频繁随机读取与中间插入分别偏向数组还是链表？“链表插入 O(1)”缺了什么前提？
- [02-Stack Queue and Hashing (栈队列与哈希)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/02-Stack Queue and Hashing (栈队列与哈希).md>) — 能答：需要撤销操作、按到达顺序处理任务、快速判重，各选什么结构？哈希判重的边界是什么？
- [03-Heap and Top K (堆与 Top K)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/03-Heap and Top K (堆与 Top K).md>) — 能答：海量流数据只保留最大的 K 个值，为什么通常用大小为 K 的小根堆？
- [04-Tree Traversal and Paths (树遍历与路径)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/04-Tree Traversal and Paths (树遍历与路径).md>) — 能答：树的路径问题为什么不能只套前序遍历模板？递归状态应保存什么？
- [05-Binary Search Trees (二叉搜索树)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/05-Binary Search Trees (二叉搜索树).md>) — 能答：BST 查找为什么可能退化成线性时间？平衡树解决了什么？
- [06-Graphs Union Find and Shortest Paths (图并查集与最短路)](<../../01-Foundations (基础能力)/02-Algorithms (算法与数据结构)/06-Graphs Union Find and Shortest Paths (图并查集与最短路).md>) — 能答：依赖排序、动态连通和非负权最短路各选什么算法？

## 03 C++ 后端

- [01-Sequence Containers (顺序容器)](<../../03-C++ Backend (C++ 后端)/04-STL and Data Structures (STL 与数据结构)/01-Sequence Containers (顺序容器).md>) — 能答：vector 扩容后，原来的元素引用和迭代器还能用吗？
- [02-Associative Containers (关联容器)](<../../03-C++ Backend (C++ 后端)/04-STL and Data Structures (STL 与数据结构)/02-Associative Containers (关联容器).md>) — 能答：unordered_map 的哈希函数与相等比较不一致会怎样？何时选 map？
- [03-Iterators Algorithms and Adapters (迭代器算法与适配器)](<../../03-C++ Backend (C++ 后端)/04-STL and Data Structures (STL 与数据结构)/03-Iterators Algorithms and Adapters (迭代器算法与适配器).md>) — 能答：把只支持前向迭代的容器传给需要随机访问的算法，问题出在哪？

## 07 数据系统与分布式

- [04-InnoDB Storage and Indexes (InnoDB 存储与索引)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/04-InnoDB Storage and Indexes (InnoDB 存储与索引).md>) — 能答：二级索引命中后为何仍可能需要回表？
- [01-Redis Data Structures (Redis 数据结构)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/02-Cache and Proxy (缓存与代理)/01-Redis Data Structures (Redis 数据结构).md>) — 能答：Redis 结构选型为什么不能只看命令时间复杂度？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：data-structures -->
