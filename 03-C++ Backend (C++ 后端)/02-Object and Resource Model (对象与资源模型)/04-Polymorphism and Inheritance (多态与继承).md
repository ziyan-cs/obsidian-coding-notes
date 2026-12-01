---
study_stage: backlog
review_due:
tags: [language/cpp, topic/resource-management, topic/type-systems]
---

> [!abstract] 本篇要点
> 继承用于表达稳定的 is-a 抽象，运行时多态通过虚函数经由基类接口选择具体行为。它的代价是耦合、间接调用和对象布局复杂度；优先组合，只有确实需要以统一接口替换不同实现时再用继承。

# 使用边界

| 需求 | 更合适的方式 |
| --- | --- |
| 复用实现细节 | 组合成员，而非 public inheritance |
| 运行时替换实现 | 纯虚接口 + 明确所有权 |
| 编译期多态 | templates / concepts |
| 异构对象集合 | 基类指针或 type erasure，并管理生命周期 |

## 封装与访问控制

封装的重点是守住对象不变量：外部通过稳定的 `public` 接口操作对象，不能绕过校验直接改内部状态。`class` 默认成员访问级别是 `private`，`struct` 默认是 `public`；显式写出访问级别更利于阅读。

| 访问级别 | 类内 | 派生类 | 外部 |
| --- | --- | --- | --- |
| `private` | 可访问 | 不可直接访问 | 不可访问 |
| `protected` | 可访问 | 可访问 | 不可访问 |
| `public` | 可访问 | 可访问 | 可访问 |

继承声明还会改变基类 `public` / `protected` 成员在派生类中的访问级别：

| 继承方式 | 基类 `public` 成员 | 基类 `protected` 成员 |
| --- | --- | --- |
| `public` | `public` | `protected` |
| `protected` | `protected` | `protected` |
| `private` | `private` | `private` |

基类的 `private` 成员始终不能被派生类直接访问；它们仍属于基类子对象，可由基类自己的成员函数管理。

## 必须守住的规则

1. 多态基类通常应有 virtual destructor，否则经由基类指针删除派生对象是未定义行为。
2. 构造和析构期间虚调用不会分派到尚未构造或已经析构的派生层。
3. 多继承与虚继承只用于明确的接口组合或菱形共享基类问题，不能作为复用捷径。

> [!question]- 自测：先回答再展开
> 1. 为什么有虚函数的类不等于应该被继承的类？
> 2. 哪个场景应选择组合而非继承？
> 3. virtual destructor 缺失会怎样造成资源问题？

# Virtual Functions and VTable (虚函数与虚表)

**本节要点：** 标准规定动态分派语义；vtable/vptr 是常见 ABI 实现，不是语言要求。

## 虚函数表（VTable）

C++ 规定虚函数调用的动态分派语义，却**不规定**必须使用 vtable/vptr，更不规定对象中指针的位置、大小或表项次序。下图仅是常见 ABI 的概念示意，不代表任意编译器的真实布局：

```text
base pointer --> dynamic object --> implementation metadata
                                      |
                                      +--> final overrider of foo()
                                      +--> final overrider of bar()
```

面试时先讲动态类型与 final overrider，再补充“很多实现借助虚表”。对象大小、反汇编和布局输出可用于观察本机实现，不能拿来推导语言保证。

```cpp
#include <iostream>

class Base {
public:
    virtual void foo() { std::cout << "Base::foo\n"; }
    virtual void bar() { std::cout << "Base::bar\n"; }
    virtual ~Base() = default;
};

class Derived : public Base {
public:
    void foo() override { std::cout << "Derived::foo\n"; }
    // bar() 未覆盖，调用继承来的 Base::bar
};

// 观察本机实现：这里的 sizeof 结果由编译器、ABI 与目标平台决定。
int main() {
    std::cout << sizeof(Base) << ' ' << sizeof(Derived) << '\n';
}
```

## 虚函数调用流程

```cpp
// 接上方的 Base 与 Derived 定义：
Derived object;
Base* p = &object;
p->foo();
// 语义：根据对象动态类型调用 foo 的最终覆盖者。
// 实现可能使用虚表；优化器若证明动态类型，也可能去虚化并内联。
```

# override & final（C++11）

```cpp
class Base {
    virtual void foo(int);
    virtual void bar();
};

class Derived : public Base {
    void foo(int) override;   // 编译器检查：基类确实有此虚函数签名
    // void foo(double) override; // 故意注释：签名不匹配，取消注释会编译失败
    void bar() final;          // 禁止子类再覆盖 bar
};

class Leaf final : public Derived { };  // 禁止继承 Leaf
```

# Polymorphism and Dynamic Dispatch (多态与动态分发)

**本节要点：** 运行时多态的实现机制、动态分派性能开销、RTTI typeid 原理

```cpp
#include <iostream>

// 一个多态示例片段（调用语句应放入函数体）；动态分派是语言语义，vtable 只是常见实现方式。
struct Animal {
    virtual ~Animal() = default;
    virtual void speak() const { std::cout << "Animal\n"; }
};
struct Dog : Animal {
    void speak() const override { std::cout << "Dog\n"; }
};
struct Cat : Animal {
    void speak() const override { std::cout << "Cat\n"; }
};

void makeSpeak(Animal* a) {
    if (a) a->speak();
}

Dog d;
Cat c;
makeSpeak(&d);   // 动态分派到 Dog::speak；虚表只是可能的实现
makeSpeak(&c);   // 动态分派到 Cat::speak；虚表只是可能的实现
```

## 切片问题（Object Slicing）

```cpp
// 按值初始化时，派生类部分被切片；切片后的对象动态类型就是 Animal。
Dog dog;
Animal a = dog;    // 只保留 Animal 基类子对象
a.speak();         // 调用 Animal::speak，而非 Dog::speak

// 解决：通过指针或引用使用多态
Animal& ref = dog;
ref.speak();       // 正确，Dog::speak
```

## 虚析构函数的必要性

```cpp
class Base {
public:
    ~Base() { }          // 非虚析构！
};
class Derived : public Base {
    int* data_;
public:
    Derived() : data_(new int[100]) {}
    ~Derived() { delete[] data_; }   // 若不被调用 → 内存泄漏
};

Base* p = new Derived();
delete p;   // 静态类型 Base* 删除 Derived 且析构非虚：未定义行为，不能只描述为泄漏

// 修复：
class Base {
public:
virtual ~Base() = default;   // 允许经 Base* 删除派生对象时需虚析构
};
```

# Abstract Classes and Pure Virtual (抽象类与纯虚函数)

**本节要点：** 若类中至少有一个纯虚函数的最终覆盖者仍为纯虚，该类就是抽象类，不能创建对象；这与“虚表不完整”无关。

```cpp
class Shape {
public:
    // 纯虚函数：= 0；派生类若仍未提供非纯最终覆盖者，也保持抽象
    virtual double area()      const = 0;
    virtual double perimeter() const = 0;
    virtual void   draw()      const = 0;

    // 非纯虚：提供默认实现，子类可选择覆盖
    virtual std::string describe() const {
        return "Shape with area=" + std::to_string(area());
    }

    virtual ~Shape() = default;
};
// Shape 是抽象类：不能直接实例化 Shape s; （编译错误）

class Circle : public Shape {
    double r_;
public:
    Circle(double r) : r_(r) {}
    double area()      const override { return 3.14159 * r_ * r_; }
    double perimeter() const override { return 2 * 3.14159 * r_; }
    void   draw()      const override { std::cout << "drawing circle r=" << r_ << '\n'; }
};

// 纯虚函数也可以有实现（但仍是抽象类，必须在类外定义）
void Shape::draw() const { std::cout << "default draw\n"; }
// 子类可通过 Shape::draw() 显式调用
```

# Multiple and Virtual Inheritance (多继承与虚继承)

**本节要点：** 多继承的二义性、虚继承解决菱形继承问题、对象布局变化

## 多继承

```cpp
class Flyable { public: virtual void fly() = 0; };
class Swimmable { public: virtual void swim() = 0; };

class Duck : public Flyable, public Swimmable {
public:
    void fly()  override { std::cout << "Duck flies\n"; }
    void swim() override { std::cout << "Duck swims\n"; }
};

// 多继承时 this 指针可能调整（不同基类子对象偏移不同）
Duck d;
Flyable*   fp = &d;   // fp 可能与 &d 相同或有偏移
Swimmable* sp = &d;   // 同上，取决于布局
```

## 菱形继承问题

```cpp
struct A { int x; };
struct B : A { };
struct C : A { };
struct D : B, C { };  // D 有两份 A::x，产生歧义！

D d;
// d.x;        // 错误：歧义，是 B::A::x 还是 C::A::x？
d.B::x = 1;    // 显式指定
d.C::x = 2;
```

## 虚继承（解决菱形继承）

```cpp
struct A { int x = 0; };
struct B : virtual A { };   // 虚继承
struct C : virtual A { };   // 虚继承
struct D : B, C { };        // D 中只有一份 A

D d;
d.x = 42;    // 不再歧义，只有一个 A::x
```

**虚继承的代价：**

- 虚基类定位可能需要额外布局元数据或地址调整；`vbptr` 只是某些 ABI 的实现方式，标准不保证它存在，也不能预设固定开销
- 对象布局更复杂，构造顺序也有变化（最终派生类负责虚基类的构造）

规范核对：[虚基类子对象](https://eel.is/c++draft/class.derived) 规定共享一份基类子对象，并未规定 `vbptr` 等具体布局。

## 布局示意

```text
Diamond Virtual Inheritance Layout:

                    Base (int data)
                   /                \
                  ↓                  ↓
          Derived1               Derived2
          (+ int d1_data)        (+ int d2_data)
                  \                /
                   ↓              ↓
              DerivedFinal (+ int dd_data)
              ─────────────────────────────────
              Only one copy of Base sub-object
              (location depends on implementation)
```

# 动态类型与切片实验

同一派生对象通过基类引用调用虚函数时，选择最终覆盖者；复制为基类值后，新的基类对象不含派生部分。示例不依赖虚表布局。

```cpp
#include <iostream>
struct Base { virtual ~Base() = default; virtual int id() const { return 1; } };
struct Derived : Base { int id() const override { return 2; } };
int main() {
    Derived d; Base& ref = d; Base value = d;
    std::cout << ref.id() << ' ' << value.id() << '\n';
}
```

输出 `2 1`。引用仍借用原对象，不能超过该对象的生命周期；若通过基类指针拥有并删除派生对象，应设计虚析构。

## 验证与追问

把 `Base value = d` 换成 `Base& value = d` 后第二个数是多少？为什么？

> [!note]- 参考答案
> 为 `2`；不再产生独立基类对象，而是引用动态类型为 Derived 的原对象。

# 考察题目

## 1. 动手题

构造一个基类指针指向派生对象的例子，使用虚析构验证资源释放；再检查删除无虚析构的对应代码为何不应运行。另用组合实现一个非“is-a”关系。

> [!note]- 验收要点
> 虚析构保证派生资源被释放；无虚析构的删除属未定义行为，不能用一次运行结果证明安全。

## 2. 机制追问

通过基类指针删除派生对象，什么时候会出错？如何判断该用继承还是组合？

> [!note]- 参考答案
> 作为多态基类时析构函数需为 virtual，否则删除行为可能未定义；继承表达可替换接口，复用实现或独立部件通常优先组合。
