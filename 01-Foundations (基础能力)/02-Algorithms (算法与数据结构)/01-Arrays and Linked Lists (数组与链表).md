---
study_stage: backlog
review_due:
tags: [topic/algorithms, topic/data-structures]
---

# 数组与链表

数组与链表是两种内存组织方式：一个用连续布局换随机访问，一个用显式链接换节点重连。双指针、前缀和、反转、判环与合并之所以好记，是因为各自只维护一条不变量。

## 先看它接在哪

- 前置：[计算机系统总览](<../01-CS Core (计算机核心)/01-Computer System Overview (计算机系统总览).md>)、[虚拟内存、分页与分配](<../01-CS Core (计算机核心)/08-Virtual Memory Paging and Allocation (虚拟内存、分页与分配).md>)。
- 后续：[栈队列与哈希](<./02-Stack Queue and Hashing (栈队列与哈希).md>)、[二分查找](<./07-Binary Search (二分查找).md>)（$O(1)$ 下标是前提）、[排序算法](<./08-Sorting Algorithms (排序算法).md>)。

## 连续存储换来了什么

数组把等宽元素无间隙排在连续地址上，第 $i$ 个元素地址是 `base + i * sizeof(T)`：纯算术、与 $n$ 无关，所以下标访问是 $O(1)$。相邻元素共处少数缓存行，预取器能提前拉数据，吞吐高于“每元素一次访存”的估计。

代价也来自连续：中间增删搬移后缀 $O(n)$；`vector` 满时重新分配并搬走全部元素，这一次 $O(n)$，且指向旧内存的迭代器、引用、指针全部失效；链表则只有被删节点失效。变长记录也可用连续字节区加偏移索引，或用链式结构。

| 操作 | `std::vector` | 单链表 |
|---|---|---|
| 按下标访问 | $O(1)$ | $O(n)$ |
| 中间插入/删除 | $O(n)$ 搬移 | 已知前驱 $O(1)$ |
| 按值查找 | $O(n)$ | $O(n)$ |

## 复杂度必须带前提

“链表删除 $O(1)$”省掉了最关键的一半：已拿到前驱；按值查找再删仍是 $O(n)$。`push_back` 同理，均摊 $O(1)$、最坏 $O(n)$。

双指针与反转只用常数指针（$O(1)$），前缀和是 $O(n)$。链表每节点另有指针与分配器开销，“省内存”通常不成立；每跳还可能缓存未命中，小 $n$ 下 `vector` 常更快。

## 双指针压缩的是搜索空间

双指针不是“放两个变量”，而是用边界压小候选集；写前必须说出哪段区间还可能含答案，移动哪端、为何另一端可排除。

相向指针适合有序数组两数之和、回文判断、盛水容器：和偏小则固定右端时更小的左值只会更小，故左端右移，偏大对称；不变量是“若解存在仍在 `[left, right]` 内”。快慢指针原地压缩：快指针读、慢指针指向下一写入位，`[0, write)` 恒为过滤后的结果，返回值是逻辑长度。分区指针（partition、颜色分类）先写清三段边界，否则漏元素。

## 前缀和把区间和变成两次减法

令 `prefix[0] = 0`、`prefix[i+1] = a[0] + ... + a[i]`，则半开区间 $[l, r)$ 的和是 `prefix[r] - prefix[l]`；多开一格让空区间自然为 0。预处理与空间 $O(n)$，单次查询 $O(1)$。

`long long` 只降低溢出概率：$n = 10^5$、元素 $10^9$ 时约 $10^{14}$，是否够用须按元素范围与长度计算，并确保每次累加都不溢出。二维前缀和、差分、前缀和加哈希，都是缓存可组合的历史信息。

## 链表先保可达性再改指针

原则只有一条：改 `next` 前先保存之后还要访问的节点。反转顺序是“存后继、指向前驱、前移前驱、前移当前”；若先 `cur = cur->next`，后继无人记录，节点泄漏且结果错。不变量：`prev` 为已反转前缀、`cur` 为未处理后缀，结束时 `prev` 即表头。

Floyd 判环：快两步、慢一步，快遇空则无环，相遇则有环。设表头到入口 $\mu$、环长 $\lambda$，相遇时快指针多走 $\lambda$ 的整数倍，可推出相遇点到入口的距离与 $\mu$ 同余，故一指针回表头后同速再走必在入口相遇。时间 $O(n)$、空间 $O(1)$。

合并用哑节点免特判，`<=` 才稳定，不变量是结果前缀有序且含已消费节点。节点若归 `std::unique_ptr` 所有则不能照搬：`cur->next = prev` 会丢整棵子树，须用 `std::move` 重写。

## 完整程序与输出

```cpp
#include <cassert>
#include <cstddef>
#include <cstdio>
#include <optional>
#include <utility>
#include <vector>

struct ListNode { int value; ListNode* next; };

std::optional<std::pair<std::size_t, std::size_t>> two_sum(
    const std::vector<int>& a, int target) {
    if (a.empty()) return std::nullopt;
    std::size_t l = 0, r = a.size() - 1;
    while (l < r) {
        long long s = static_cast<long long>(a[l]) + a[r];
        if (s == target) return std::pair{l, r};
        (s < target ? ++l : --r);  // 和偏小左端右移，偏大右端左移
    }
    return std::nullopt;
}

std::size_t remove_value(std::vector<int>& a, int v) {
    std::size_t w = 0;  // [0, w) 是过滤后的结果
    for (int x : a)
        if (x != v) a[w++] = x;
    return w;
}

std::vector<long long> prefix_sum(const std::vector<int>& a) {
    std::vector<long long> p(a.size() + 1, 0);  // p[0] = 0，空区间自然为 0
    for (std::size_t i = 0; i < a.size(); ++i) p[i + 1] = p[i] + a[i];
    return p;
}

ListNode* reverse(ListNode* head) {
    ListNode* prev = nullptr;
    for (ListNode* cur = head; cur != nullptr;) {
        ListNode* next = cur->next;  // 先存后继，再断链
        cur->next = prev;
        prev = cur;
        cur = next;
    }
    return prev;
}

// 返回环入口，无环返回 nullptr：判环只需比较是否为空
const ListNode* cycle_entry(const ListNode* h) {
    const ListNode* slow = h;
    const ListNode* fast = h;
    while (fast != nullptr && fast->next != nullptr) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow != fast) continue;
        slow = h;
        while (slow != fast) { slow = slow->next; fast = fast->next; }
        return slow;
    }
    return nullptr;
}

ListNode* merge(ListNode* a, ListNode* b) {
    ListNode dummy{0, nullptr};
    ListNode* tail = &dummy;
    while (a != nullptr && b != nullptr) {
        ListNode*& pick = (a->value <= b->value) ? a : b;  // <= 保证稳定
        tail->next = pick;
        pick = pick->next;
        tail = tail->next;
    }
    tail->next = a ? a : b;
    return dummy.next;
}

int main() {
    assert(!two_sum({}, 3));
    assert(!two_sum({1}, 2));
    assert(!two_sum({1, 2}, 100));
    const auto duplicate = two_sum({2, 2}, 4);
    assert(duplicate && duplicate->first == 0 && duplicate->second == 1);
    std::vector<int> empty;
    assert(remove_value(empty, 3) == 0);
    assert(prefix_sum(empty) == std::vector<long long>{0});
    assert(reverse(nullptr) == nullptr && cycle_entry(nullptr) == nullptr);
    ListNode single{7, nullptr};
    assert(reverse(&single) == &single && cycle_entry(&single) == nullptr);
    single.next = &single;
    assert(cycle_entry(&single) == &single);
    single.next = nullptr;
    assert(merge(nullptr, &single) == &single);
    const std::vector<int> a{1, 2, 4, 7, 11, 15};
    const auto hit = two_sum(a, 15);
    assert(hit && hit->first == 2 && hit->second == 4);
    const auto p = prefix_sum(a);
    assert(p[4] - p[0] == 14 && p[3] - p[1] == 6 && p[2] - p[2] == 0);
    std::printf("two_sum(a,15)=[%zu,%zu] 区间和=%lld,%lld 空=%lld\n",
                hit->first, hit->second, p[4] - p[0], p[3] - p[1], p[2] - p[2]);

    std::vector<int> b{3, 1, 3, 5, 3};
    const std::size_t n = remove_value(b, 3);
    assert(n == 2 && b[0] == 1 && b[1] == 5);
    std::printf("remove_value(3): 长度=%zu 内容=%d,%d\n", n, b[0], b[1]);

    ListNode n1{1, nullptr}, n2{2, nullptr}, n3{3, nullptr};
    n1.next = &n2;
    n2.next = &n3;
    ListNode* rev = reverse(&n1);
    assert(rev == &n3 && n3.next == &n2 && n2.next == &n1 && !n1.next);
    n1.next = &n2;  // 3 -> 2 -> 1 -> 2 ... 入口是 n2
    assert(cycle_entry(rev) == &n2);
    std::printf("反转后表头=%d 次节点=%d 环入口=%d\n", rev->value,
                rev->next->value, cycle_entry(rev)->value);
    n1.next = nullptr;

    ListNode k1{1, nullptr}, k3{3, nullptr}, k6{6, nullptr};
    ListNode m5{5, nullptr}, m7{7, nullptr};
    k1.next = &k3;
    k3.next = &k6;
    m5.next = &m7;
    std::printf("合并=");
    for (const ListNode* q = merge(&k1, &m5); q != nullptr; q = q->next)
        std::printf(" %d", q->value);
    std::printf("\n");
}
```

```bash
g++ -std=c++20 -O2 -Wall al.cpp -o al && ./al
```

```text
two_sum(a,15)=[2,4] 区间和=14,6 空=0
remove_value(3): 长度=2 内容=1,5
反转后表头=3 次节点=2 环入口=2
合并= 1 3 5 6 7
```

四行输出对应四类操作，断言覆盖空数组、无解、单节点与重复值。

## 怎么选

默认用数组：随机访问、顺序遍历、紧凑存储都占优。需要稳定节点地址、频繁在已持有位置增删（如 LRU 链）才用链式；“先按值找再插入”时链表未必快，查找与缓存未命中会主导。

## 必须记住的结论

1. 下标访问 $O(1)$ 的前提是元素等宽、地址连续；代价是中间增删 $O(n)$。
2. `vector` 尾部插入均摊 $O(1)$、单次最坏 $O(n)$；扩容令迭代器与引用失效。
3. 链表删除 $O(1)$ 只在已持有前驱时成立；按值删除最坏 $O(n)$；平均代价取决于目标位置分布。
4. 双指针依赖区间不变量，说不出哪端可排除就不能动。
5. 前缀和以 $O(n)$ 预处理换 $O(1)$ 查询，下标统一为 $[l, r)$ 可免特判。
6. 反转先存后继；Floyd 判环 $O(n)$ 时间、$O(1)$ 空间，相遇后同速再走即入口。
7. 结构选择看访问模式，链表常因缓存未命中输给 `vector`。

## 常见误区

> [!warning] 常见误区
> - 把“链表增删 $O(1)$”当无条件结论，忽略查前驱。
> - 把 `push_back` 的均摊 $O(1)$ 当每次 $O(1)$。
> - 扩容后继续用旧迭代器：这是未定义行为。
> - 认为链表省内存，忽略指针与分配开销。
> - 前缀和用 `int` 累加，静默溢出。

## 练习

1. `two_sum` 对重复元素要返回下标最小的一对，原不变量够不够？
2. 一趟遍历删除链表倒数第 $k$ 个节点：初始间距、$k$ 等于长度或非法时怎么处理？
3. 长度 $n$ 的数组、$q$ 次区间和：直接累加与前缀和的时间、空间各是多少？

> [!note]- 参考答案（第 1 题）
> 不够。原不变量只保证解在 `[left, right]`，命中后要记录答案并左移 `right` 继续找；验证用随机小数组与暴力枚举比对。

> [!note]- 参考答案（第 2 题）
> 加哑节点，`fast` 先走 $k$ 步，再与 `slow` 同步走到 `fast->next` 为空，`slow` 即前驱；一趟 $O(n)$、空间 $O(1)$。$k$ 等于长度删首节点，$k=1$ 删尾；$k \le 0$ 或超长失败。

> [!note]- 参考答案（第 3 题）
> 直接累加每次 $O(r-l)$，总 $O(nq)$、空间 $O(1)$；前缀和总 $O(n+q)$、空间 $O(n)$。$q$ 远小于 $n$ 且内存紧时不划算；元素频繁修改则更新退化，改用树状数组。

## 参考资料

- C++ 标准草案 [vector]（容量增长与迭代器失效）、[container.requirements]
- Knuth, *TAOCP Vol. 1* §2.2（线性表）
- 实测环境：GCC 15.3.0，`-O2 -Wall`，Linux 6.18.57 x86-64
