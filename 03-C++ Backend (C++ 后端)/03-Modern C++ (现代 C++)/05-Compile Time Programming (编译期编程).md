---
study_stage: backlog
review_due:
tags: [language/cpp, topic/type-systems]
---

> [!abstract] 本篇要点
> 能判断一次调用是否**必须**在常量求值中完成，并区分 `constexpr`、`consteval`、`constinit` 和 `if constexpr` 的职责；不用“编译期更快”代替真实成本分析。

# `constexpr`：允许常量求值，不等于每次都在编译期执行

`const` 只限制对象在该接口上的修改；`constexpr` 变量的初始化必须是常量表达式。`constexpr` 函数可用于常量表达式，也可接受运行期实参而在运行期求值。

```cpp
#include <cassert>

constexpr int fibonacci(int n) {
    if (n <= 1) return n;
    int a = 0, b = 1;
    for (int i = 2; i <= n; ++i) {
        int next = a + b;
        a = b;
        b = next;
    }
    return b;
}

static_assert(fibonacci(10) == 55); // 这里必须常量求值

int main(int argc, char**) {
    const int runtime_n = argc;      // 运行期值
    assert(fibonacci(runtime_n) >= 0); // 普通运行期调用
}
```

示例仅用于小的非负输入；大 `n` 可能让 `int` 溢出。`constexpr` 函数能否在某个常量上下文求值，还取决于该次执行是否满足常量表达式规则；不能仅看函数声明。C++11 到 C++20 持续放宽可写的函数体与类型，项目需按最低语言标准编译验证。

## `const`、`constexpr` 与对象

```cpp
#include <array>

constexpr int capacity = 16;
std::array<int, capacity> values{}; // 模板实参需要常量表达式

int runtime_source();
void example() {
    const int snapshot = runtime_source(); // 运行期初始化的 const 对象
    (void)snapshot;
}
```

上例的 `runtime_source()` 仅声明，用于说明 `const` 与常量求值区别；若要运行 `example()`，必须提供该函数定义。静态数组界、非类型模板参数和 `static_assert` 等上下文要求常量表达式，无法在运行期“退回”求值。

# `if constexpr`：模板实例化时选择实现分支

`if constexpr` 根据编译期条件选分支，常用于模板实现差异；未选中分支仍要满足一般语法和非依赖的检查，不能藏任意非法代码。

```cpp
#include <type_traits>

template<class T>
constexpr const char* group() {
    if constexpr (std::is_integral_v<T>)
        return "integral";
    else if constexpr (std::is_floating_point_v<T>)
        return "floating";
    else
        return "other";
}

static_assert(group<int>()[0] == 'i');
static_assert(group<double>()[0] == 'f');
```

这个分支用于**选定模板之后**的实现；对调用方能否实例化 API 的限制，优先在 C++20 使用 `concept` / `requires`，或按旧标准使用 traits、SFINAE。

# `consteval` 与 `constinit`（C++20）

`consteval` 声明立即函数，其受常量求值约束的调用必须产生常量表达式；不能像一般 `constexpr` 函数那样把运行期实参直接交给它。`constinit` 则用于静态或线程存储期变量，要求**静态初始化**，但不使变量成为只读常量。

```cpp
consteval int square(int x) { return x * x; }
constexpr int table_size = square(8);

constinit int startup_counter = table_size; // 静态初始化
int main() {
    startup_counter += 1; // 运行期可修改
    return startup_counter == 65 ? 0 : 1;
}

// square(startup_counter); // 故意编译失败：实参不是常量表达式
```

`constinit` 有助于避免动态初始化顺序问题，但**不解决并发访问**：若多个线程写 `startup_counter`，仍需同步。`std::is_constant_evaluated()` 可查询当前是否处于常量求值上下文，使用前应明确两条路径是否保持相同业务语义。

# 何时值得放到编译期

把不变量、固定小表或类型约束放在编译期，能更早发现错误；代价是编译时间、诊断复杂度与可能的代码膨胀。先用 `static_assert` 固定边界，再分别编译运行期和常量求值调用；对性能收益也要像运行时代码一样测量。不要为展示模板技巧而搬移普通业务流程。

参考：[C++ 标准草案：常量表达式](https://eel.is/c++draft/expr.const)、[立即函数](https://eel.is/c++draft/dcl.constexpr)。

# 实战：同一函数的两种求值上下文

C++20 示例用 `static_assert` 强制常量求值，并通过命令行参数个数构造运行期输入。正常执行无额外参数，结果为 9。

```cpp
#include <cassert>
constexpr int triple(int x) { return x * 3; }
consteval int fixed_triple(int x) { return x * 3; }
static_assert(triple(3) == 9 && fixed_triple(3) == 9);
int main(int argc, char**) {
    int runtime = argc + 2;
    assert(triple(runtime) == runtime * 3);
    // fixed_triple(runtime); // 非常量实参：应编译失败
}
```

注释中的负例可单独取消注释验证；运行时路径可被优化器提前计算，但这种优化不等于语言规则要求常量求值。此示例只用小整数，避免有符号溢出。

## 自测：先推导再运行

在 main 取消 fixed_triple(runtime) 的注释会怎样？

> [!note]- 核对答案
> 编译失败：立即函数调用要求常量表达式，而 runtime 来自 argc。triple(runtime) 则是合法的普通调用。

# 考察题目

## 1. 动手题

写同一计算的 `constexpr` 和 `consteval` 版本，分别传常量与运行时值，记录哪些能编译。

> [!note]- 验收要点
> `constexpr` 可运行时求值，`consteval` 要求常量求值；用 `static_assert` 验证编译期结果。

## 2. 机制追问

constexpr 函数是否每次调用都在编译期执行？

> [!note]- 参考答案
> 不是，它允许常量求值；实际是否在编译期取决于上下文和实参。consteval 则要求调用可在编译期求值；编译期计算还要考虑编译成本。
