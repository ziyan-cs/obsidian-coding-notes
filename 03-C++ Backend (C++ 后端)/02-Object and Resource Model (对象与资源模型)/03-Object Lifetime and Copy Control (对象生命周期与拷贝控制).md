---
study_stage: backlog
review_due:
tags: [language/cpp, topic/resource-management]
---

> [!abstract] 本篇要点
> C++ 对象生命周期由构造、拷贝/移动、赋值与析构共同定义。类只要管理资源，就必须先写清所有权，再决定是否允许拷贝、如何移动以及析构时做什么。现代 C++ 优先使用 RAII 成员类型以遵循 Rule of Zero；只有直接管理资源时才需要 Rule of Five。

# 生命周期模型

```text
construct -> usable object -> copy or move -> assignment -> destruction

construction failure -> completed members are destroyed
moved-from object -> valid for destruction and assignment
```

## Rule of Zero 与 Rule of Five

| 设计 | 适用情况 | 要点 |
| --- | --- | --- |
| Rule of Zero | 成员已用 `vector`、`string`、智能指针等 RAII 类型 | 不自己声明析构、拷贝、移动 |
| Rule of Five | 类直接拥有裸资源、句柄或自定义分配 | 同时审视析构、拷贝构造/赋值、移动构造/赋值 |
| 禁止拷贝、允许移动 | 独占 socket、文件、锁等资源 | 删除 copy，保证 move 后源对象仍有效 |

> [!warning]- 易错点
> - 只写析构函数，却忘记自定义拷贝，导致浅拷贝与 double free。
> - 认为所有 moved-from 对象都不可再用，或都自动处于有效但未指定状态；标准库类型通常承诺有效但未指定（有具体例外），自定义类型的移动后状态必须由其契约和实现保证。
> - 为所有类手写五个函数；这通常比 Rule of Zero 更容易制造 bug。

> [!question]- 自测：先回答再展开
> 1. 一个独占 `FILE*` 的 wrapper 应该支持拷贝吗？移动后源对象必须满足什么条件？
> 2. 为什么 `std::vector<T>` 会关心 `T` 的 move constructor 是否 `noexcept`？
> 3. 哪些成员类型已经让你无需自己写析构函数？

# Construction and Destruction (构造与析构)

**本节要点：** 构造/析构顺序（基类→成员→派生类）、virtual 析构函数的重要性

## 构造顺序

```cpp
class Base {
public:
    Base()  { std::cout << "Base ctor\n"; }
    ~Base() { std::cout << "Base dtor\n"; }
};

class Member {
public:
    Member()  { std::cout << "Member ctor\n"; }
    ~Member() { std::cout << "Member dtor\n"; }
};

class Derived : public Base {
    Member m_;
public:
    Derived()  { std::cout << "Derived ctor\n"; }
    ~Derived() { std::cout << "Derived dtor\n"; }
};

// Derived d; 输出顺序：
// Base ctor       ← 1. 基类构造
// Member ctor     ← 2. 成员变量按声明顺序构造
// Derived ctor    ← 3. 派生类构造体
// --- 析构顺序严格相反 ---
// Derived dtor    ← 4. 派生类析构体
// Member dtor     ← 5. 成员变量按声明逆序析构
// Base dtor       ← 6. 基类析构
```

## 初始化列表（Member Initializer List）

```cpp
class Foo {
    const int id_;       // const 成员只能在初始化列表赋值
    std::string name_;
    int& ref_;           // 引用成员只能在初始化列表初始化
public:
    // 初始化列表：按成员声明顺序执行（与列表书写顺序无关！）
    Foo(int id, std::string name, int& r)
        : id_(id), name_(std::move(name)), ref_(r) {}
    //  ↑ 直接构造，不先默认构造再赋值（更高效）
};
```

**初始化列表 vs 构造函数体赋值：**

```cpp
// 低效：name_ 先默认构造（空字符串），再拷贝赋值
Foo::Foo(std::string name) { name_ = name; }

// 高效：直接用 name 构造 name_（一次构造）
Foo::Foo(std::string name) : name_(std::move(name)) {}
```

## 委托构造（C++11）

```cpp
class Circle {
    double x_, y_, r_;
public:
    Circle(double x, double y, double r) : x_(x), y_(y), r_(r) {}
    Circle() : Circle(0, 0, 1) {}           // 委托给主构造函数
    Circle(double r) : Circle(0, 0, r) {}   // 同上
};
```

# Copy Control and Rule of Five (拷贝控制与五法则)

**本节要点：** Rule of Five（析构/拷贝构造/拷贝赋值/移动构造/移动赋值）、浅拷贝 vs 深拷贝

```cpp
#include <algorithm>
#include <cstddef>
#include <utility>

class Resource {
    int* data_{nullptr};
    std::size_t size_{0};
public:
    explicit Resource(std::size_t n)
        : data_(n ? new int[n]{} : nullptr), size_(n) {}
    ~Resource() { delete[] data_; }

    Resource(const Resource& other) : Resource(other.size_) {
        if (size_ != 0) std::copy_n(other.data_, size_, data_);
    }
    Resource& operator=(const Resource& other) {
        if (this != &other) {
            Resource copy{other}; // 复制失败则当前对象不变
            swap(*this, copy);
        }
        return *this;
    }

    Resource(Resource&& other) noexcept
        : data_(std::exchange(other.data_, nullptr)),
          size_(std::exchange(other.size_, 0)) {}
    Resource& operator=(Resource&& other) noexcept {
        if (this != &other) {
            delete[] data_;
            data_ = std::exchange(other.data_, nullptr);
            size_ = std::exchange(other.size_, 0);
        }
        return *this;
    }

    friend void swap(Resource& a, Resource& b) noexcept {
        using std::swap;
        swap(a.data_, b.data_);
        swap(a.size_, b.size_);
    }
};

void example() {
    Resource a{3};
    Resource b{a};       // 深拷贝
    b = Resource{5};     // 移动赋值
}
```

## 编译器自动生成的规则

```cpp
// = default：显式要求编译器生成默认实现
// = delete ：禁止该操作

class NonCopyable {
public:
    NonCopyable() = default;
    NonCopyable(const NonCopyable&)            = delete;
    NonCopyable& operator=(const NonCopyable&) = delete;
    NonCopyable(NonCopyable&&)                 = default;
    NonCopyable& operator=(NonCopyable&&)      = default;
};

// 用户声明析构、拷贝构造或拷贝赋值会抑制隐式声明的移动操作。
// 仅写 = default 也要检查成员类型是否让函数变为 deleted。
// 真实项目优先使用 RAII 成员，让类遵循 Rule of Zero。
```

**参考资料：** 下一步：[04-Polymorphism and Inheritance (多态与继承)](<./04-Polymorphism and Inheritance (多态与继承).md>)

# 构造失败的清理次序

初始化按成员声明顺序进行；后一个成员构造失败时，仅已构造完成的成员逆序析构，外围对象本身的析构函数不会运行。资源一经获取就放入成员包装，才能覆盖这条路径。

```cpp
#include <iostream>
#include <stdexcept>
struct Guard { ~Guard() { std::cout << "release\n"; } };
struct Work {
    Guard g;
    Work() { throw std::runtime_error("fail"); }
    ~Work() { std::cout << "work destructor\n"; }
};
int main() { try { Work w; } catch (const std::exception&) { std::cout << "caught\n"; } }
```

依次输出 `release`、`caught`，不输出 `work destructor`。

## 验证与追问

若 `Guard` 构造本身抛异常，它的析构函数会执行吗？

> [!note]- 参考答案
> 不会；自身未完成构造，但它已经完成构造的子对象仍被清理。

# 考察题目

## 1. 动手题

实现持有文件描述符的类：禁止复制、支持移动；测试移动后析构和异常路径。

> [!note]- 验收要点
> 描述符恰好关闭一次，移动后源对象处于可析构状态；测试可用计数或系统调用追踪。

## 2. 机制追问

资源句柄类默认复制为什么可能双重释放？应怎样定义复制或移动契约？

> [!note]- 参考答案
> 默认成员复制会复制句柄值，两个对象可能都认为自己拥有资源；应禁止复制或实现深复制，并定义移动后的有效状态与析构责任。

## 3. 预测题

```cpp
struct Handles {
    int* p;
    Handles(int* q) : p(q) {}
    ~Handles() { delete p; }
};

void f() {
    Handles a(new int(1));
    Handles b = a;        // A
}
```

1. A 这一行实际调用了什么？
2. 函数返回时会发生什么：编译期报错、运行期崩溃，还是内存泄漏？
3. 若加上移动构造（`Handles(Handles&&) noexcept`），`f` 的行为变不变？

> [!note]- 判分锚
> A 调用编译器隐式生成的拷贝构造，只复制 `p`；两个对象析构时重复 `delete`，行为未定义，不能保证一定崩溃。第 3 问：用户声明移动构造后，隐式拷贝构造被定义为 deleted，因此原来的 `Handles b = a` 编译失败；使用 `std::move(a)` 能否安全取决于移动构造是否正确转移所有权并清空源。

## 4. 迁移题

把“谁负责释放”的契约搬到另外两种语言的资源管理：

1. Go 用 `defer` 释放资源，和 C++ 析构的决定性差别是什么？
2. 用 `shared_ptr` 共享所有权后，为什么“不会泄漏”这个判断是错的？

> [!note]- 判分锚
> 第 1 问要点：析构是确定时机（作用域结束），`defer` 是函数返回时执行、且循环里会积压；第 2 问要点：环形引用导致计数不到零，`weak_ptr` 才断环。只答“Go 有 GC 所以不用管”记 L1。
