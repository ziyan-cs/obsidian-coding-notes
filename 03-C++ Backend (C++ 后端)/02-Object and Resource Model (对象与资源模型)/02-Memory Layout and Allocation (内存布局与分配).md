---
study_stage: backlog
review_due:
tags: [language/cpp, topic/resource-management, topic/systems]
---

> [!abstract] 本篇要点
> 分清 C++ 对象存储期、操作系统进程映射和 ABI 对齐布局，不把常见 Linux 图当成标准保证。
>
> 内存布局回答对象和程序的字节在哪里；分配策略回答谁申请、谁释放以及分配成本是否值得优化。先用值类型、容器和 RAII 管理资源；对齐、placement new、内存池只在 profile 或明确约束证明必要时使用。

# 心智模型

| 层次 | 关注问题 |
| --- | --- |
| 对象布局 | 成员顺序、padding、`alignof`、ABI 边界 |
| 栈与堆 | 生命周期、分配成本、局部性 |
| 进程地址空间 | text、data、BSS、heap、stack、mmap |
| 自定义分配 | 固定对象、碎片、析构、线程安全、诊断 |

# 工程边界

- `placement new` 只负责构造；调用方仍要在正确时机析构并归还存储。
- 内存池必须定义对象构造、析构、归还与泄漏诊断；只复用字节块不是完整设计。
- 不要为了几个字节随意改变公开结构体布局；协议、持久化格式和 ABI 需要版本策略。

> [!question]- 自测：先回答再展开
> 1. 为什么成员顺序会改变 `sizeof(T)`？
> 2. 什么证据足以支持引入内存池？
> 3. placement new 后为什么仍需显式析构？

# Memory Layout (内存布局)

> [!note] 下面是典型 Linux ELF 进程的教学示意，不是 C++ 规定的固定“四区”。ASLR、共享库、线程栈和 mmap 会让实际地址空间更复杂，栈/堆也不要求按图中方向相向增长。

```text
┌──────────────────────────────────────────────┐
│  HIGH ADDRESS                                │
├──────────────────────────────────────────────┤
│  Stack                                       │
│    (local variables, function parameters,    │
│     return addresses)                        │
│    ↓ grows downward                          │
├──────────────────────────────────────────────┤
│  Heap                                        │
│    (dynamic allocation via new/malloc)       │
│    ↑ grows upward                            │
├──────────────────────────────────────────────┤
│  BSS Segment                                 │
│    (uninitialized global/static variables,   │
│     zero-filled at program startup)          │
├──────────────────────────────────────────────┤
│  Data Segment                                │
│    (initialized global/static variables)     │
├──────────────────────────────────────────────┤
│  Text Segment (Code Segment)                 │
│    (read-only, stores machine instructions)  │
├──────────────────────────────────────────────┤
│  LOW ADDRESS                                 │
└──────────────────────────────────────────────┘
```

```cpp
#include <memory>

int   g_init   = 42;          // 静态存储期；典型实现放在 data 段
int   g_uninit;               // 静态存储期、零初始化；典型实现放在 BSS
static int s_var = 10;        // 静态存储期

void foo() {
    int local = 1;            // 自动存储期；实现可放寄存器或优化掉
    static int s = 0;         // 静态存储期，首次经过声明时初始化
    auto p = std::make_unique<int>(2); // 动态存储，由 RAII 管理
}
// 典型 ELF 文件中的指令映射来自 text 段；段位置不由 C++ 规定
```

## 栈 vs 堆

| |栈|堆|
|---|---|---|
|分配方式|自动存储期，具体可由编译器优化|动态分配接口/分配器；通常交给 RAII 管理|
|成本|通常无需显式分配调用，但仍受对象构造成本影响|依实现、尺寸、缓存与竞争而变，需测量|
|容量|线程栈限制依平台和配置，不能记固定值|受地址空间、限制和可用资源约束|
|生命周期|离开作用域结束（例外见延长生命周期规则）|由所有者决定，常通过 RAII 结束|
|碎片|不是这种分配方式的主要问题|可能产生，取决于分配模式和分配器|

# Memory Alignment (内存对齐)

**本节要点：** 内存对齐规则、padding 与 sizeof、alignof/alignas 关键字

## 对齐规则

每种对象类型都有**对齐要求（alignment requirement）**，但不能推断它通常等于 `sizeof(T)`。实现可为成员和对象增加 padding；下列偏移与大小是常见 ABI 下的观察值，不是跨平台公式：

```cpp
struct Bad {
    char  a;    // 1 字节，offset 0
    // 3 字节 padding
    int   b;    // 4 字节，offset 4（4 的倍数）
    char  c;    // 1 字节，offset 8
    // 3 字节 padding（使结构体总大小为 4 的倍数）
};
// sizeof(Bad) = 12，而非 6

struct Good {
    int   b;    // 4 字节，offset 0
    char  a;    // 1 字节，offset 4
    char  c;    // 1 字节，offset 5
    // 2 字节 padding
};
// sizeof(Good) = 8（大字段放前面，减少 padding）
```

```cpp
// 查询
alignof(int);              // 4
alignof(double);           // 8
sizeof(Bad);               // 12

// 手动指定对齐（C++11）
struct alignas(16) SIMD { float data[4]; };
alignas(64) char cacheline_buf[64];  // 要求 64 字节对齐；不保证等于目标机器的缓存行大小
```

## 结构体大小计算规则

1. 对象地址必须满足 `alignof(T)`；实现安排成员时还要遵守成员顺序和布局规则。
2. `sizeof(T)` 是 `alignof(T)` 的整数倍，以便数组元素连续放置；显式 `alignas` 也可能提高整个结构体的对齐要求。

```cpp
struct Example {
    char   a;    // 1,  offset=0
    // pad 1
    short  b;    // 2,  offset=2
    int    c;    // 4,  offset=4
    double d;    // 8,  offset=8
    char   e;    // 1,  offset=16
    // pad 7     使总大小为 8 的倍数
};
// sizeof = 24

// 在目标平台用 sizeof(Example)、alignof(Example) 和
// offsetof(Example, b) 等观察实际布局；不要把示例数值做跨平台断言。
```

# Memory Pool (内存池)

**本节要点：** 先证明分配是瓶颈，再选择内存资源；池化必须守住对齐、生命周期和回收边界。

## 为什么需要内存池

频繁 `new`/`delete` 的问题：

- 分配器本身可能有开销，但一次 `new`/`malloc` 不等于一次系统调用；不同实现的锁策略也不同。
- 内存碎片（长时间运行后堆碎片化）
- 缓存不友好（分配的内存分散）

## 先使用标准内存资源

旧版固定大小池直接把 `char[]` 转成 `Chunk*` 使用，未证明 `T` 的对齐、块容量、节点对象生命周期和构造失败时的回收；照抄可能导致未定义行为。用 C++17 PMR 建立正确模型：

```cpp
#include <array>
#include <cstddef>
#include <iostream>
#include <memory_resource>
#include <vector>

int main() {
    std::array<std::byte, 4096> buffer{};
    std::pmr::monotonic_buffer_resource arena{buffer.data(), buffer.size()};
    std::pmr::vector<int> values{&arena};
    for (int i = 0; i < 100; ++i) values.push_back(i);
    std::cout << values.size() << '\n';
} // values 先析构，arena 后析构，buffer 最后析构
```

`monotonic_buffer_resource` 适合一批对象共享生命周期：单次 `deallocate` 不回收，资源析构或 `release()` 时整体释放；缓冲区耗尽可向上游资源申请。不能在仍有对象使用资源时调用 `release()`。需要频繁独立回收时再比较 pool resource，并按线程共享方式选择同步版本。

## Placement New

```cpp
// 在已分配的内存上构造对象（不分配内存）
alignas(T) std::byte storage[sizeof(T)];
T* p = new (storage) T(args);
p->~T();  // 不可对 p 调用 delete；T 必须在此作用域中是完整类型
```

**参考资料：** 下一步：[03-Object Lifetime and Copy Control (对象生命周期与拷贝控制)](<./03-Object Lifetime and Copy Control (对象生命周期与拷贝控制).md>)

# 从存储到对象

存储满足容量和对齐只是构造前提；构造成功后才有可使用对象。析构结束后，原存储仍在，但不能继续把它当作存活的对象访问。下例在栈缓冲区演示顺序，不依赖对象地址数值。

```cpp
#include <cstddef>
#include <iostream>
#include <new>
struct Item { int n; ~Item() { std::cout << "destroy\n"; } };
int main() {
    alignas(Item) std::byte storage[sizeof(Item)];
    Item* p = new (storage) Item{7};
    std::cout << p->n << '\n';
    p->~Item();
}
```

输出 `7`、`destroy`。不能对 `p` 使用 `delete`：缓冲区不是由匹配的 new 表达式分配的。若构造抛异常，则不能析构未构造成功的对象。

## 验证与追问

析构之后 storage 能否继续存在？还能否读取 `p->n`？

> [!note]- 参考答案
> 存储持续至所在作用域结束；对象已经结束生命周期，不能按原对象读取。

# 考察题目

## 1. 动手题

用 placement new 在预分配存储中构造对象，明确调用析构和释放存储的顺序；记录地址与对齐。

> [!note]- 验收要点
> 构造/析构次数各一次，存储释放与对象销毁分开；避免在失效对象上访问。

## 2. 机制追问

对象占用的存储与对象生命周期是同一回事吗？

> [!note]- 参考答案
> 不是。存储可已分配但对象尚未构造，或对象析构后存储仍在；对齐、栈/堆位置和分配器不决定所有权，需分别跟踪构造、析构与释放。

## 3. 预测题

```cpp
struct Bad  { char a; double b; char c; };
struct Good { double b; char a; char c; };
```

在常见 x86-64 ABI 下先写下 `sizeof` 与 `alignof`，再运行验证：

1. 两者 `sizeof` 各是多少？差出来的字节由谁插入？
2. 为什么 `sizeof` 必须是 `alignof` 的整数倍？

> [!note]- 判分锚
> `Bad` 是 24、`Good` 是 16，`alignof` 都是 8；差额来自成员之间的 padding 与尾部补齐。第二问要答“数组元素连续放置时每个元素都要对齐”，只背“会补齐”记 L2。

## 4. 迁移题

把这套布局知识搬到跨边界场景：

1. 把 `struct Bad` 直接 `memcpy` 到共享内存或网络缓冲，接收方按 `char[10]` 解析会出什么问题？
2. 声明 `alignas(64) char buf[64]` 是为了解决什么，不解决什么？

> [!note]- 判分锚
> 第 1 问要说出 padding 垃圾字节与端序/版本约定缺失；第 2 问要区分“提供 64 字节对齐，可能有利于特定 SIMD 或伪共享优化”与“不保证缓存行大小、不单独保证避免伪共享，也不解决并发正确性”。只答“对齐更快”记 L2。
