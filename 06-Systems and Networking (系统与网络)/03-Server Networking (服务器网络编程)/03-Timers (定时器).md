---
study_stage: backlog
review_due:
tags: [topic/networking, topic/resource-management]
---

> [!abstract] 本篇要点
> 定时器把到期时间转换为事件循环中的待处理工作；设计取舍集中在插入/取消成本、精度、定时器规模与回调是否阻塞 loop。
>
> 服务器定时器把超时事件按到期时间组织起来，常见实现有最小堆、时间轮和有序结构。选型取决于定时器数量、精度、更新频率和取消成本，回调必须避免阻塞事件循环。

# Min Heap Timer (小根堆定时器)

**本节要点：** 小根堆定时器实现原理、定时器节点管理、超时检测与回调处理

## 定时器需求

高并发服务器中需要管理大量定时任务：
- 空闲连接超时关闭（避免资源泄漏）
- 延迟任务调度（如重试队列）
- 心跳检测保活

## 小根堆定时器原理

小根堆（Min-Heap）以**超时时间**为键值，堆顶永远是最近要超时的定时器：

```
          100ms
         /    \
      200ms   300ms
      /   \
   500ms  600ms

堆顶 = 100ms → 最早到期
```

**三个核心操作：**
- **插入** O(log n)：新定时器加入堆尾，上浮调整
- **删除** O(log n)：将目标节点与堆尾交换，删除堆尾，下沉调整
- **获取最早到期** O(1)：直接取堆顶

## 核心数据结构

```c
typedef struct timer_node {
    int id;
    uint64_t expire;        // 绝对到期时间（ms）
    timer_callback cb;       // 超时回调函数
    void *user_data;         // 用户数据
    int period;              // 周期执行间隔（0 = 一次性）
} timer_node;

typedef struct min_heap_timer {
    timer_node **nodes;      // 指针数组，连续存储
    int capacity;
    int size;
    // 辅助：id → index 映射，支持 O(1) 定位；删除及重新调整为 O(log n)
    int *id_to_idx;
} min_heap_timer;
```

## 核心操作实现

以下为局部伪代码：未实现扩容、空堆检查、索引失效、交换时更新映射和失败处理，不可直接用于生产。

```c
void min_heap_add(min_heap_timer *heap, timer_node *node) {
    // 1. 插入堆尾
    int i = heap->size++;
    heap->nodes[i] = node;
    heap->id_to_idx[node->id] = i;

    // 2. 上浮调整
    while (i > 0) {
        int p = (i - 1) / 2;       // 父节点
        if (heap->nodes[i]->expire >= heap->nodes[p]->expire)
            break;                  // 已满足堆性质
        swap(heap, i, p);          // 交换父子
        i = p;
    }
}

void min_heap_pop(min_heap_timer *heap) {
    // 1. 堆顶与堆尾交换
    swap(heap, 0, --heap->size);

    // 2. 从堆顶下沉
    int i = 0;
    while (1) {
        int smallest = i;
        int l = 2 * i + 1;
        int r = 2 * i + 2;

        if (l < heap->size && heap->nodes[l]->expire < heap->nodes[smallest]->expire)
            smallest = l;
        if (r < heap->size && heap->nodes[r]->expire < heap->nodes[smallest]->expire)
            smallest = r;
        if (smallest == i) break;
        swap(heap, i, smallest);
        i = smallest;
    }
}
```

## 超时检测（tick）

在事件循环的每次迭代中检查超时：

```text
now = monotonic_now()
while heap 非空且堆顶到期:
    node = pop_min()     // 先移除，更新索引，再调用用户代码
    if node 已取消: 释放并继续
    调用 node 回调；回调可能取消或重新调度
    if 仍有效且周期任务: 按约定的固定速率或固定延迟计算下一次并插入
    else: 释放 node
```

必须先弹出再执行回调，避免周期节点重复驻留和回调修改堆造成失效；索引、生命周期、重入与取消契约由实现明确。

**性能边界：**
```
定时器数量  |  单次堆操作的数量级示意
   100     |  树高约 7 层
   10000   |  树高约 14 层
   1000000 |  树高约 20 层
```

## 延迟删除技巧

直接删除堆中非堆顶元素需要 O(log n) 的下沉/上浮操作。优化方案——**惰性删除**：

```c
typedef struct timer_node {
    // ... 原有字段 ...
    int canceled;   // 标记位：设为 1 表示已取消
} timer_node;

// 概念示意：有有效 id → 节点索引映射时，标记取消是 O(1)
void cancel_timer(min_heap_timer *heap, int id) {
    timer_node *node = heap->nodes[heap->id_to_idx[id]];
    node->canceled = 1;
}

// tick 时跳过已取消的节点
while (heap->size > 0 && (heap->nodes[0]->expire <= now || heap->nodes[0]->canceled)) {
    if (heap->nodes[0]->canceled) {
        // 丢弃已取消的定时器
    } else {
        // 正常超时处理
    }
    min_heap_pop(heap);
}
```

> [!tip]- **工程要点**：小根堆适合通用到期排序，插入和真正删除通常为 O(log n)。惰性取消能让“标记”很快，但取消节点仍占内存，最终清理仍有代价；必须处理无效 id、重复取消和索引在交换节点后的更新。少量定时器可以先用简单结构，是否改为时间轮应以负载和测量决定。

# Time Wheel Timer (时间轮定时器)

**本节要点：** 时间轮定时器分槽管理、精度与效率权衡、单轮/多轮时间轮对比

## 时间轮基本原理

时间轮（Time Wheel）将时间划分为固定大小的槽（slot），每个槽对应一个时间间隔，槽内挂载该时刻到期的定时器列表。

```
单层时间轮（N 个槽，每个槽间隔 T 毫秒）：

    槽 0    槽 1    槽 2    槽 3    ...    槽 N-1
    │       │       │       │              │
    ├───────┼───────┼───────┼───────...────┤
    ↑
    当前指针 (cursor)

每个 tick（T 毫秒），指针移动到下一个槽
  槽内的所有定时器到期 → 执行回调
  新定时器插入到 (cursor + delay/T) % N 槽
```

## 槽、游标与轮转次数

下面的 C 结构只展示状态关系，`timer_callback` 与节点所有权需在实际实现中定义；它不是可直接复制编译的完整程序。
```c
#define WHEEL_SIZE 256   // 256 个槽

typedef struct timer_node {
    struct timer_node *next;
    int rotation;            // 剩余轮转次数（多轮时间轮）
    uint64_t expire;         // 绝对到期时间
    timer_callback cb;
    void *user_data;
} timer_node;

typedef struct time_wheel {
    timer_node *slots[WHEEL_SIZE];   // 每个槽是链表头
    int cursor;                       // 当前槽位置
    uint64_t tick_ms;                 // 每个槽的时间间隔（ms）
} time_wheel;
```

## 单轮时间轮操作

```text
单轮仅处理 1..N tick：ticks = max(1, ceil(delay / tick))
slot = (cursor + ticks) % N；把节点加入 slot
tick 时先移动 cursor，再摘下该槽节点；逐项检查绝对 deadline 后执行
```

插入发生在 tick 间隙时，还需根据当前单调时钟和下次 tick 边界计算槽位，不能只用 delay 整除；否则可能提前触发。回调中新加入当前槽的节点不可被本轮误删。

**单轮局限：** 最大延迟 = WHEEL_SIZE × tick_ms。如 tick_ms=10ms, WHEEL_SIZE=256，最大延迟 2.56s。

## 多轮时间轮

多轮时间轮用**多层轮**解决大延迟问题，类似水表进位：

```
多轮时间轮（5 层，每层 256 个槽）：

  第 1 层:  0-255 ticks × 10ms = 0~2.55s
  第 2 层:  0-255 ticks × 2.56s = 0~10.9min
  第 3 层:  0-255 ticks × 10.9min = 0~46.5h
  第 4 层:  0-255 ticks × 46.5h = 0~496天
  第 5 层:  0-255 ticks × 496天 = 0~348年

每层 tick_ms 是上一层的 WHEEL_SIZE 倍。
```

**添加定时器（延迟大时降级到高层）：**
```text
按绝对 deadline 与当前时钟差选择能容纳该范围的层和槽；每层的槽宽为下一层的 N 倍。
具体索引要同时处理游标、边界、溢出和向上取整；这里不提供可直接复用的算法。
```

**Tick 时降级：**
```c
void wheel_tick_multi(time_wheel_multi *wheels) {
    int level = 0;
    cursor[0] = (cursor[0] + 1) % WHEEL_SIZE;

    // 示意仅展示前两层；完整实现必须在各层绕回时递归级联 → 第 1 层
    if (cursor[0] == 0) {
        cursor[1] = (cursor[1] + 1) % WHEEL_SIZE;
        // 将第 1 层当前槽的定时器重新插入到第 0 层
        redistribute(wheels, 1, 0);
    }

    // 执行第 0 层当前槽的定时器
    execute_slot(wheels, 0);
}
```

## 小根堆 vs 时间轮

| 特性 | 小根堆 | 时间轮 |
|------|--------|--------|
| 插入 | O(log n) | 通常 O(1)，不含扩容/级联 |
| 删除 | O(log n)；惰性标记可 O(1) | 已知槽内节点位置时可 O(1) |
| 超时检测 | 弹出 k 个到期项约 O(k log n) | 与当前槽任务数及级联量有关，不能固定 O(1) |
| 精度 | 毫秒级任意 | 固定 tick 间隔 |
| 实现复杂度 | 低 | 中（多轮时较复杂） |
| 适合场景 | 通用定时 | 大量短连接超时 |

时间轮的插入和定位删除可以很便宜，但精度受 tick 约束，当前槽任务集中到期时仍需逐项处理；“连接数多”不自动说明时间轮更快。

## 实际使用

Netty 的 HashedWheelTimer 是可参考的实现之一；具体槽数、tick 与版本配置应以所用版本源码/文档为准。Linux 内核和消息系统的定时器实现也会演进，不把某个历史实现当成通用 API 契约。

> [!tip]- **工程要点**：时间轮以时间量化和槽管理换取低成本调度；大量同槽到期任务、跨层级级联和取消残留都可能形成尖峰。先估算定时器数量、精度、取消比例和超时分布，再用压测比较小根堆与时间轮。

**参考资料：** 下一步：[04-Connections Buffers and Framing (连接缓冲与分帧)](<./04-Connections Buffers and Framing (连接缓冲与分帧).md>)

# 考察题目

## 1. 动手题

实现小根堆定时器，测试同一时刻到期、取消后再插入和关闭时未到期任务。

> [!note]- 验收要点
> 顺序与精度在约定范围内，取消任务不执行，关闭不泄漏或触发失效回调。

## 2. 机制追问

取消定时器后回调仍执行，可能是什么竞态？

> [!note]- 参考答案
> 到期任务可能已从堆或时间轮取出并进入执行队列；定义取消与执行的同步契约，使用版本号或状态检查，并测试到期边界。

## 可实测：定时器取消与重建

以下是完整 Python 3 小实验，保存为 `demo.py` 后运行 `python3 demo.py`。预期：[(2, 'b'), (3, 'a')]。模拟离散到期顺序，不测时钟精度或并发取消。

```python
import heapq
heap, generation, fired = [], {}, []
def schedule(name, when):
    generation[name] = generation.get(name, 0) + 1
    heapq.heappush(heap, (when, name, generation[name]))
def cancel(name): generation[name] += 1
schedule("a", 1); cancel("a"); schedule("a", 3)
schedule("b", 2)
while heap:
    when, name, gen = heapq.heappop(heap)
    if generation[name] == gen: fired.append((when, name))
assert fired == [(2, "b"), (3, "a")]
print(fired)
```

## 完整实验：单线程堆定时器与单轮时间轮

下面用离散整数 tick 模拟单调时钟，展示弹出后回调、周期重插、单轮槽位和回调内新增。**不是生产计时器**：只支持单线程；无取消、持久化、并发或异常恢复；回调不得抛异常，tick 和 deadline 在实验中不会溢出。生产实现需要明确所有权、取消/重入契约、唤醒和溢出处理。时间轮的 `cursor` 表示最后处理的 tick；只接受未来 1..N tick，逐 tick 推进；真实时钟须把绝对 deadline 向上对齐到 tick 边界。多级轮的跨层级联仍仅为上面的示意，不可直接复用。

保存为 `timers.cpp`，运行 `g++ -std=c++17 -Wall -Wextra -pedantic -O2 timers.cpp -o timers && ./timers`；断言检验顺序，输出 `timers OK`。

```cpp
#include <array>
#include <cassert>
#include <functional>
#include <iostream>
#include <queue>
#include <stdexcept>
#include <utility>
#include <vector>

struct Timer {
    int deadline, id, period;
    std::function<void()> callback;
};
struct Later {
    bool operator()(const Timer& a, const Timer& b) const {
        return a.deadline != b.deadline ? a.deadline > b.deadline : a.id > b.id;
    }
};
class HeapTimers {
    std::priority_queue<Timer, std::vector<Timer>, Later> heap;
public:
    void add(Timer t) { heap.push(std::move(t)); }
    void run_due(int now) {
        while (!heap.empty() && heap.top().deadline <= now) {
            Timer t = heap.top();
            heap.pop(); // 回调可能添加定时器；绝不保留堆顶引用
            t.callback();
            if (t.period > 0) {
                t.deadline = now + t.period; // 固定延迟：以本次处理时刻为基准
                heap.push(std::move(t));
            }
        }
    }
};
class Wheel {
    static constexpr int N = 4;
    int cursor = 0;
    std::array<std::vector<std::function<void()>>, N> slots;
public:
    void add(int deadline, std::function<void()> cb) {
        if (deadline <= cursor || deadline - cursor > N)
            throw std::out_of_range("deadline outside single wheel");
        slots[deadline % N].push_back(std::move(cb));
    }
    void tick() {
        ++cursor;
        auto ready = std::move(slots[cursor % N]);
        slots[cursor % N].clear(); // 先摘槽；回调新增的节点不被本轮清除
        for (auto& cb : ready) cb();
    }
};
int main() {
    std::vector<int> fired;
    HeapTimers h;
    h.add({1, 1, 2, [&] { fired.push_back(1); }});
    h.add({2, 2, 0, [&] { fired.push_back(2); }});
    h.run_due(1); h.run_due(2); h.run_due(3);
    assert((fired == std::vector<int>{1, 2, 1}));
    fired.clear();
    Wheel w;
    w.add(1, [&] { fired.push_back(1); w.add(5, [&] { fired.push_back(5); }); });
    w.add(4, [&] { fired.push_back(4); });
    bool rejected = false;
    try { w.add(5, [] {}); } catch (const std::out_of_range&) { rejected = true; }
    assert(rejected);
    for (int i = 0; i < 5; ++i) w.tick();
    assert((fired == std::vector<int>{1, 4, 5}));
    std::cout << "timers OK\n";
}
```
