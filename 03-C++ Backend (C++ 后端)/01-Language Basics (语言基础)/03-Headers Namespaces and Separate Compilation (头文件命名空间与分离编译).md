---
study_stage: backlog
review_due:
tags: [language/cpp, topic/build]
---

> [!abstract] 本篇要点
> 头文件声明接口，源文件提供定义，命名空间隔离名称；编译器分别生成目标文件，链接器再解析跨文件符号。读完应能分辨声明、定义、翻译单元与链接错误，并据此安排头文件边界。
>
> 分离编译让每个 `.cpp` 独立编译，只通过头文件看到依赖接口。头文件必须可重复包含且尽量稳定；普通函数或变量的定义不要放进头文件，否则多个翻译单元可能触发 ODR 冲突。模板和 `inline` 实体通常需要让使用点看到定义。

# 翻译单元与构建过程

一个 `.cpp` 经过预处理后形成一个 translation unit（翻译单元）。典型过程是：

```text
源文件 + 头文件
      |
      v
预处理 -> 编译 -> 汇编 -> 目标文件
                          |
                          v
                    链接 -> 可执行文件
```

- 编译错误：当前翻译单元无法通过语法或类型检查。
- 链接错误：声明存在，但最终找不到唯一可用的定义。
- 运行错误：构建成功，执行时才违反程序约束。

# 声明与定义

```cpp
// math.hpp
#pragma once
namespace app {
int add(int lhs, int rhs);  // 声明
}

// math.cpp
#include "math.hpp"
int app::add(int lhs, int rhs) {  // 定义
    return lhs + rhs;
}
```

声明告诉编译器“名称和类型是什么”，定义提供实体或实现。一个程序中，同一非 `inline` 实体通常只能有一个定义，这就是 One Definition Rule（ODR）的核心约束。

# 头文件边界

## 应当放入

- 对外类型、函数和常量的声明。
- 模板定义，以及必须在使用点可见的 `inline` 定义。
- 接口所需的最小依赖。

## 不应轻易放入

- `using namespace ...;`，它会污染所有包含者。
- 具有外部链接的普通变量定义。
- 与接口无关的大量实现细节和重量级依赖。

能前置声明时可以降低耦合，但按值成员、继承关系以及访问类型成员时通常需要完整定义。

# 命名空间与名称查找

命名空间解决大型程序中的重名问题，不负责访问控制。优先写清限定名，在局部作用域使用 `using` 声明；不要在公共头文件使用 `using namespace`。

```cpp
namespace storage {
class Client;
}

void connect(storage::Client& client);
```

# 最小验证

- [ ] 建立 `main.cpp`、`math.hpp`、`math.cpp`，分别编译后链接。
- [ ] 故意只声明不定义，观察 undefined reference / unresolved external symbol。
- [ ] 把普通函数定义放进头文件并由两个 `.cpp` 包含，观察 ODR 问题，再用正确结构修复。

> [!question]- 自测：先回答再展开
> 1. 为什么 `#include` 更接近文本展开，而不是导入已编译模块？
> 2. 哪些错误发生在编译期，哪些发生在链接期？
> 3. 前置声明为什么不能支持按值成员？

**参考资料：** 模块验收：[00-C++ Backend Standard (C++ 后端标准与自测)](<../00-C++ Backend Standard (C++ 后端标准与自测).md>) · 前置：[01-Core Syntax and Functions (核心语法与函数)](<./01-Core Syntax and Functions (核心语法与函数).md>) · 延伸：[01-CMake Project and Targets (CMake 项目与目标)](<../../02-Engineering Fundamentals (工程基础)/02-Build and Dependencies (构建与依赖)/01-CMake Project and Targets (CMake 项目与目标).md>)

# 完整实验：两个翻译单元共享一个状态

把下面三个代码块分别保存为标注的文件。`extern` 声明让使用者知道对象类型，但本身不在每个包含者中定义对象；`counter.cpp` 提供唯一的定义。include guard 防止同一个翻译单元重复处理头文件，不会跨翻译单元合并普通定义。

`counter.hpp`：

```cpp
#ifndef APP_COUNTER_HPP
#define APP_COUNTER_HPP
namespace app {
extern int count;
void increment();
}
#endif
```
`counter.cpp`：

```cpp
#include "counter.hpp"
int app::count = 0;
void app::increment() { ++count; }
```
`main.cpp`：

```cpp
#include "counter.hpp"
#include "counter.hpp"  // 验证重复包含
#include <iostream>
int main() {
    app::increment();
    std::cout << app::count << '\n';
}
```
分别执行：

```sh
g++ -std=c++17 -Wall -Wextra -pedantic -c main.cpp
g++ -std=c++17 -Wall -Wextra -pedantic -c counter.cpp
g++ main.o counter.o -o counter
./counter
```

预期输出 `1`。如果只链接 `main.o`，编译仍可成功，但链接器找不到 `app::increment` 和 `app::count` 的定义；具体诊断取决于工具链。把 `int count = 0;` 放进头文件、由两个源文件包含则造成重复定义；可以用上述声明加单一定义修复，或者在 C++17 按规则使用 `inline` 变量。这里共享变量仅供演示；多线程并发读写需额外同步，`extern` 不提供线程安全。

前置声明只告诉编译器类型存在：可以声明指针或引用，但按值成员需要知道大小和布局，故类定义处需要完整类型。模板定义通常必须在实例化点可见；显式实例化是另一种可用方案，不能简单地把所有模板定义藏进 `.cpp`。

## 构建排障练习

删除链接命令中的 `counter.o`，判断是编译还是链接失败；再说明头文件保护宏能否修复多个 `.cpp` 各自定义同一个外部变量。

> [!note]- 参考答案
> 源文件各自可编译，最终链接因缺少定义失败。保护宏只在每个翻译单元内防止重复包含，不能阻止不同翻译单元各自生成定义；应恢复唯一源文件定义或使用符合 ODR 的 C++17 `inline` 变量。

# 考察题目

## 1. 动手题

把一个全局变量错误地定义在头文件并由两个 cpp 包含，复现链接错误，再修成声明加单一定义。

> [!note]- 验收要点
> 修复后多翻译单元可链接；能用符号表指出重复定义来自哪里。

## 2. 机制追问

头文件里定义非 inline 全局变量导致重复定义，为什么单文件编译可能没暴露？

> [!note]- 参考答案
> 每个翻译单元都包含一份定义，链接多个目标时违反一次定义规则；头文件放声明，单个源文件放定义，或按语言规则使用 inline 变量。
