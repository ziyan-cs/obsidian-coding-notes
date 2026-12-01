---
study_stage: backlog
review_due:
tags: [language/cpp, topic/type-systems]
---

> [!abstract] 本篇要点
> 用对象、类型、初始化、表达式、控制流与函数组成可运行的小程序，并解释每个边界。示例以 C++17 为基线。

# 对象、类型与初始化

声明引入名称；对象有类型、存储和生命周期。类型决定可表示的值及合法操作。不要把常见机器上的大小当成语言保证：`sizeof(char) == 1`，但一个 byte 有多少位由 `CHAR_BIT` 决定；`int`、`long`、`long double` 的宽度依实现而定。若实现提供精确宽度类型，可用 `<cstdint>` 中的 `std::int32_t` 等表达需求；容器大小与下标通常用 `std::size_t`。

```cpp
#include <iostream>
#include <limits>

int main() {
    int count{3};              // 列表初始化拒绝缩窄
    double ratio{0.5};
    const int limit{10};       // 不能通过此名称修改
    std::cout << count << ' ' << ratio << ' ' << limit << '\n';
    std::cout << sizeof(int) << ' ' << std::numeric_limits<int>::max() << '\n';
}
```

局部 `int n;` 可能未初始化；`int n{};` 值初始化为零。`int n{3.5};` 因缩窄而无法编译。字符串字面量 `"hello"` 是 `const char[6]`，只在很多表达式中转换为首元素指针，不是天生的 `const char*`。普通 `char` 的有符号性由实现决定，不能用 `char c = 200;` 推断统一结果。

## 运算、转换与溢出

无符号整数运算按模数回绕；有符号溢出是未定义行为。混用有符号与无符号数时先明确转换规则，`-1 < 1u` 不能靠直觉判断。“char → short → int → long → float”不是通用转换链：整型提升和 usual arithmetic conversions 要分开理解。

```cpp
unsigned int quota{10};
int delta{-1};
if (delta >= 0) quota += static_cast<unsigned int>(delta);

int flags{0x100};
if ((flags & 0xFF) == 0) { /* 低八位全为零 */ }
```

给混合位运算和比较加括号。`&&`、`||` 短路，`&`、`|` 不短路；不要在一个表达式中反复修改同一变量。

# 控制流与循环不变量

`if` 选择分支，`switch` 对整型或枚举多路选择，`for` 适合遍历，`while` 适合状态驱动。每个循环都要说明不变量和终止条件。

```cpp
#include <vector>

int sum_positive(const std::vector<int>& values) {
    int total{};
    for (int value : values) {
        if (value <= 0) continue;
        // 真实业务还需检查 total + value 是否溢出。
        total += value;
    }
    return total;
}
```

范围 `for` 遍历大对象时可用 `const auto& item` 避免拷贝；修改元素用 `auto& item`。`break` 退出当前循环或 `switch`，`continue` 进入下一轮循环。刻意穿透 `switch` 分支时可用 C++17 的 `[[fallthrough]]`。

# 函数把约束放在接口上

函数不能只按返回类型重载。小标量通常按值传；只读大对象通常用 `const T&`；要修改调用者对象用 `T&`；可缺席且非拥有的参数可用指针。仍需结合生命周期、所有权判断，不能机械套字节阈值。

```cpp
#include <limits>
#include <optional>

std::optional<int> divide_exact(int numerator, int denominator) {
    if (denominator == 0) return std::nullopt;
    if (numerator == std::numeric_limits<int>::min() && denominator == -1)
        return std::nullopt;  // 避免有符号溢出
    if (numerator % denominator != 0) return std::nullopt;
    return numerator / denominator;
}
```

`std::optional` 明确表示可能没有整数结果。`inline` 允许符合 ODR 约束的定义出现在多个翻译单元，并不保证机器码内联展开。默认实参通常写在头文件声明处，调用点决定采用哪个默认值。递归要有基例并评估栈深；C++ 不保证尾调用优化。

# 运算符重载：让类型表达自然操作

运算符应保留读者熟悉的语义。`operator+=` 修改左侧并返回其引用；`operator+` 可以基于它返回新值。自定义下标访问要有明确契约：`operator[]` 通常由调用者保证索引有效，需检查边界时提供 `at()`。需要左操作数隐式转换的对称运算符通常写成非成员。

```cpp
#include <cstddef>
#include <iostream>
#include <stdexcept>

class Vec2 {
    double x_{};
    double y_{};

public:
    Vec2(double x = 0, double y = 0) : x_(x), y_(y) {}

    Vec2& operator+=(const Vec2& rhs) {
        x_ += rhs.x_;
        y_ += rhs.y_;
        return *this;
    }
    friend Vec2 operator+(Vec2 lhs, const Vec2& rhs) {
        lhs += rhs;
        return lhs;
    }
    friend Vec2 operator*(double scale, const Vec2& v) {
        return {scale * v.x_, scale * v.y_};
    }
    friend std::ostream& operator<<(std::ostream& out, const Vec2& v) {
        return out << '(' << v.x_ << ", " << v.y_ << ')';
    }

    double& operator[](std::size_t index) noexcept { // 前置条件：index < 2
        return index == 0 ? x_ : y_;
    }
    double& at(std::size_t index) {
        if (index >= 2) throw std::out_of_range("Vec2 index");
        return (*this)[index];
    }
};

int main() {
    Vec2 a{1, 2}, b{3, 4};
    Vec2 c = a + b;
    Vec2 scaled = 2.0 * a;
    std::cout << c << ' ' << scaled << '\n'; // (4, 6) (2, 4)
}
```

转换运算符如果容易产生意外重载，标为 `explicit`。例如 `explicit operator bool() const` 可用于 `if (value)`，但不会作为普通隐式数值转换。重载比较运算符时，浮点数的精确相等是否符合业务语义要单独决定。`::`、`.`、`.*`、`?:`、`sizeof`、`typeid` 不能重载。

## 动手验证

1. 用 `-std=c++17 -Wall -Wextra -Wconversion` 编译首段示例，改成 `int n{3.5};` 观察诊断。
2. 测试 `sum_positive` 的空数组、全负数和大正数，指出溢出边界。
3. 测试 `divide_exact` 的除零、不整除、精确整除和 `INT_MIN / -1`。
4. 运行 `Vec2` 示例，解释 `operator+` 为什么复用 `operator+=`，并验证 `at(2)` 的异常边界。

**参考资料：** [02-Arrays Strings and IO (数组字符串与输入输出)](<./02-Arrays Strings and IO (数组字符串与输入输出).md>) · 规范依据：[基础类型](https://eel.is/c++draft/basic.fundamental)、[列表初始化](https://eel.is/c++draft/dcl.init.list)

# 从约束推导安全加法

当输入可能来自请求而不可信时，先做 `a + b` 再判断溢出已经太晚：有符号溢出本身是未定义行为。先根据 `b` 的符号比较边界，只有证明和可表示时才执行加法。`hi - b` 仅在 `b > 0` 时计算，`lo - b` 仅在 `b < 0` 时计算；短路求值使这两个检查本身也不溢出。

下面是完整 C++17 程序，输出依次为 `2`、`overflow`、`overflow`。`optional` 的空值是接口约定，不是异常，也不能在空值时解引用。

```cpp
#include <iostream>
#include <limits>
#include <optional>

std::optional<int> checked_add(int a, int b) {
    const int hi = std::numeric_limits<int>::max();
    const int lo = std::numeric_limits<int>::min();
    if ((b > 0 && a > hi - b) || (b < 0 && a < lo - b))
        return std::nullopt;
    return a + b;
}
int main() {
    for (auto result : {checked_add(3, -1),
                        checked_add(std::numeric_limits<int>::max(), 1),
                        checked_add(std::numeric_limits<int>::min(), -1)}) {
        if (result) std::cout << *result << '\n';
        else std::cout << "overflow\n";
    }
}
```

编译运行：`g++ -std=c++17 -Wall -Wextra -Wconversion checked.cpp -o checked && ./checked`。把 `checked_add(0, 0)` 加入测试应得到 `0`；不同实现的 `int` 范围可以不同，所以使用 `numeric_limits` 而不是假定 32 位。

## 边界练习：先判断再执行

若 `a = INT_MAX`，分别传入 `b = 0` 和 `b = 1`，会返回什么？检查表达式自身为什么安全？

> [!note]- 参考答案
> `b = 0` 返回 `INT_MAX`；`b = 1` 返回空值。正分支只计算 `hi - b`，负分支只计算 `lo - b`，各自都在可表示范围内；短路避免计算另一分支。

# 考察题目

## 1. 动手题

写一个函数同时支持“只读输入”和“修改输出”两种需求，分别用 `const&`、值或返回值设计接口并测试。

> [!note]- 验收要点
> 避免用可变引用隐藏副作用；测试覆盖空输入、边界和调用方对象是否被修改。

## 2. 机制追问

函数接收一个对象时，值、引用和 const 引用分别表达什么契约？

> [!note]- 参考答案
> 值传递产生独立参数对象，引用可修改调用方对象，const 引用借用且不允许经该引用修改；还要考虑生命周期、空值和接口意图。
