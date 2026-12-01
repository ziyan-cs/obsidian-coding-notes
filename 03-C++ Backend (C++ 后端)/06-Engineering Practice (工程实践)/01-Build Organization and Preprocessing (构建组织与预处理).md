---
study_stage: backlog
review_due:
tags: [language/cpp, topic/build]
---

> [!abstract] 本篇要点
> 沿源文件到可执行文件的构建链理解预处理、编译、汇编与链接，再把头文件边界、ODR 和宏放回各自阶段；能从错误信息判断应检查构建流程的哪一层。

# Compilation & Linking (编译与链接)

**本节要点：** 编译的四个阶段、符号解析与重定位、静态链接 vs 动态链接、常见链接错误

## 编译的四个阶段

```text
Compilation Pipeline:

source.cpp  ──→  source.ii  ──→  source.s  ──→  source.o  ──→  a.out
(preprocessing)  (compilation)  (assembly)    (linking)    (executable)
    │                                                                 ▲
    │ g++ -E                        g++ -S      g++ -c       ld       │
    ↓                                                                 │
(expand macros,                                                 ┌─────┴──────┐
 include headers)                                               │  libfoo.a  │
                                                                │  libbar.so │
                                                                └────────────┘
```

```bash
g++ -E main.cpp -o main.i     # 预处理
g++ -S main.i -o main.s       # 编译到汇编
g++ -c main.s -o main.o       # 汇编到目标文件
g++ main.o -o main            # 链接
g++ main.cpp -o main
```

## 目标文件的节区（Section）

```text
ELF 目标文件结构：
┌──────────────┐
│ ELF Header   │  文件头（魔数、入口地址、节区表位置）
├──────────────┤
│ .text        │  代码段（只读，机器指令）
├──────────────┤
│ .rodata      │  只读数据（字符串常量、const 变量）
├──────────────┤
│ .data        │  已初始化全局/静态变量
├──────────────┤
│ .bss         │  零初始化静态存储期对象（常见为 SHT_NOBITS，不存放初始化字节）
├──────────────┤
│ .symtab      │  符号表（函数名、全局变量名）
├──────────────┤
│ .rel.text    │  重定位表（需要修改的地址）
├──────────────┤
│ .debug       │  调试信息（-g 时生成）
└──────────────┘
```

## 符号解析与重定位

```cpp
// a.cpp
extern int global;       // 引用外部符号
void foo();              // 引用外部符号
int main() {
    foo();
    return global;
}

// b.cpp
int global = 42;         // 定义符号
void foo() { /* ... */ } // 定义符号
```

**链接过程**：
1. **符号解析**：收集所有目标文件的符号表，将引用与定义匹配
2. **重定位**：依据重定位记录、符号值与节布局，修补目标文件中的地址或偏移字段

**常见链接错误**：

```text
// 未定义引用（undefined reference）
undefined reference to `foo()'
→ 忘记链接 foo 所在的目标文件或库

// 多重定义（multiple definition）
multiple definition of `global'
→ 在头文件中定义了全局变量（应在 .h 中 extern，.cpp 中定义）

// 解决：头文件中应只声明，不定义
// ❌ common.h: int counter = 0;
// ✅ common.h: extern int counter;
// ✅ common.cpp: int counter = 0;
```

## 静态链接 vs 动态链接

| | 静态链接 (.a) | 动态链接 (.so / .dll) |
|--|-------------|-------------------|
| 链接时机 | 编译时 | 运行时（加载时链接）|
| 可执行文件大小 | 大（包含库代码） | 小（只记录依赖）|
| 内存占用 | 库代码进入最终目标文件；实际物理页是否共享取决于 OS | 共享库代码页通常可由多个进程共享 |
| 更新库 | 通常需重新链接 | 可替换兼容的共享库；仍须满足 ABI、依赖查找路径与部署约束 |
| 部署 | 不依赖该静态库的运行时文件；仍可能依赖其他动态库 | 需提供兼容的运行时共享库 |
| 启动速度 | 取决于二进制大小、加载器与系统缓存 | 取决于依赖数量、加载器与系统缓存 |
| 性能 | 取决于编译优化、调用边界与实际工作负载 | 取决于符号解析、调用边界与实际工作负载 |

```bash
g++ -c lib.cpp -o lib.o
ar rcs libfoo.a lib.o
g++ main.cpp -L. -lfoo -o main

g++ -fPIC -shared lib.cpp -o libfoo.so
g++ main.cpp -L. -lfoo -o main
```

## 动态链接的细节：PLT & GOT

```text
调用共享库函数时的跳转流程：
main() 调用 foo():
  → call foo@PLT      (PLT: 过程链接表)
    → jmp *(foo@GOT)  (GOT: 全局偏移表)
      → 首次: 跳转到动态链接器，解析 foo 地址，更新 GOT
      → 之后: 直接跳转到 foo
```

**延迟绑定（Lazy Binding）** 是 ELF 平台上的一种可选策略；构建/运行配置、安全加固和平台实现可改为启动时绑定。PLT/GOT 图只表示典型路径，并非所有函数调用都必经此流程。

## 工程最佳实践

```cpp
// ✅ 头文件守卫
#pragma once  // 或 #ifndef...#define...#endif

// ✅ 尽量减少头文件依赖（前向声明代替 #include）
class Foo;  // 前向声明，在头文件中只需要指针/引用时使用

// ✅ 内联函数放在头文件中
inline int square(int x) { return x * x; }

// ❌ 不要在头文件中定义全局变量
// ❌ 不要在两个 .cpp 中定义同名全局函数
// ❌ 不要在头文件中 using namespace std;
```

> **面试重点**：**声明 vs 定义**的区别——声明引入名字，定义提供实体（对对象而言通常也提供存储）。头文件通常放声明；需要放在头文件的 inline 函数、模板、`inline` 变量等是例外。避免在普通头文件定义具有外部链接的全局变量。

> [!summary] 核心摘要
>
> 编译把源文件分别变成目标文件，链接器再解析跨文件符号并重定位地址。`undefined reference` 先查“声明有了但定义/库没有参与链接”，`multiple definition` 先查“同一外部符号被定义多次”。静态/动态链接是部署、更新、隔离与启动成本的权衡，不能只用“谁更快”概括。
>
>

# Header & Source Organization (头文件与源文件组织)

**本节要点：** 头文件职责、源文件职责、include 顺序、模块化设计

## 头文件职责

```cpp
// foo.h — 接口声明
#pragma once

#include <string>  // 必要的标准库
#include <memory>  // 前向声明不足以替代时才 include

// ✅ 前向声明减少依赖
class Bar;  // 只需要指针/引用时不要 #include "Bar.h"

class Foo {
public:
    explicit Foo(std::string name);
    ~Foo();

    void process(const Bar& bar);  // 引用，只需要前向声明
    std::string name() const;

private:
    struct Impl;                    // Pimpl 惯用法（不透明指针）
    std::unique_ptr<Impl> pImpl_;
};
```

**头文件放什么**：
- 函数声明（非 inline 函数）
- 类定义
- inline 函数/模板定义
- const/constexpr 常量
- extern 声明

## 源文件职责

```cpp
// foo.cpp — 实现
#include "foo.h"     // 首先包含自己的头文件（检查接口是否自洽）
#include "bar.h"     // 其他依赖
#include <iostream>  // 标准库

struct Foo::Impl {   // Pimpl 实现
    std::string name_;
};

Foo::Foo(std::string name) : pImpl_(std::make_unique<Impl>()) {
    pImpl_->name_ = std::move(name);
}

Foo::~Foo() = default;  // 必须在此处定义（Impl 完整类型）
```

## Include 顺序规范

```cpp
// Google C++ Style Guide 推荐顺序：
#include "foo.h"        // 1. 关联头文件（检查自洽性）
#include <vector>       // 2. C++ 标准库
#include <string.h>     // 3. C 标准库
#include "bar.h"        // 4. 项目内其他模块
```

**为什么关联头文件放在第一个**：
如果 `foo.h` 缺少某个 `#include`，编译 `foo.cpp` 时第一个报错，而不是在其他文件中报出难以定位的错误。

## Forward Declaration vs Include

```cpp
// 仅做接口声明时，前向声明通常足够：
class Bar;              // 声明但不定义
void func(Bar bar);     // 仅声明可使用不完整类型；定义函数/按值调用时需要完整类型
void func(Bar* bar);    // 指针：前向声明就够
void func(Bar& bar);    // 引用：前向声明就够
Bar* createBar();       // 返回指针：前向声明就够

// ❌ 需要完整类型（需要 #include）：
Bar bar;                // 创建对象
bar.someMethod();       // 调用成员函数
sizeof(Bar);            // 获取大小
```

## 模块化组织

```text
project/
├── include/             # 公共头文件（给外部用）
│   └── module/
│       ├── public_a.h
│       └── public_b.h
├── src/                 # 实现 + 私有头文件
│   ├── module/
│   │   ├── impl.cpp
│   │   └── internal.h   # 模块内私有的头文件
│   └── main.cpp
└── test/                # 测试
    └── module/
        └── test_impl.cpp
```

> [!warning]- 易错点
> ```cpp
> // ❌ 循环 include（A.h include B.h, B.h include A.h）
> // → 用前向声明打破循环
>
> // ❌ include 爆炸（间接包含大量头文件）
> // → 使用前向声明 / Pimpl 惯用法
>
> // ❌ 在头文件中写 using namespace std;
> // → 污染所有包含者的命名空间
>
> // ❌ 在头文件中定义非内联函数
> // → 多个 .cpp 包含该头文件 → multiple definition 错误
> ```
>

> [!tip]- **工程要点**：编译时间是大型 C++ 项目的重要成本。头文件之间的依赖关系直接影响增量编译速度。优先用 **前向声明**，其次用 **Pimpl 惯用法**（将实现细节对用户隐藏），最后才考虑重构成模块。

# Preprocessor & Macros (预处理与宏)

**本节要点：** 预处理指令、宏的陷阱、条件编译、与 constexpr/模板的取舍

## 预处理指令概览

```cpp
// 文件包含
#include <header>    // 标准库路径
#include "header"    // 用户路径（先搜索当前目录）

// 宏定义
#define PI 3.14159
#define SQUARE(x) ((x)*(x))    // 带参宏

// 条件编译
#ifdef DEBUG
    #define LOG(msg) std::cerr << msg
#else
    #define LOG(msg)
#endif

#if __cplusplus >= 201703L
    // C++17 特性可用
#endif

// 其他
#pragma once         // 头文件守卫
#undef PI            // 取消宏定义
#line 1 "newfile"    // 重置行号和文件名
#error "message"     // 编译错误
```

## 宏的陷阱（务必注意）

```cpp
// ❌ 问题 1：运算符优先级
#define DOUBLE(x) x+x
int result = DOUBLE(2) * 3;  // 期望 12，实际 2+2*3 = 8

// ✅ 每个参数加括号，整个表达式加括号
#define DOUBLE(x) ((x)+(x))

// ❌ 问题 2：多次求值
#define MAX(a,b) ((a) > (b) ? (a) : (b))
int x = 1, y = 2;
int m = MAX(++x, y);  // 若第一次 ++x 后 x > y，++x 会再次求值；
                       // 若条件为假则只递增一次。副作用依赖分支，难以推理。

// ✅ C++ 中用模板或 std::max 替代
// 优先使用 <algorithm> 的 std::max；注意引用返回值不能超过实参寿命。
// 比较有副作用的表达式前，先求值到局部变量。

// ❌ 问题 3：分号
#define REQUIRE(cond) if (!(cond)) return false
REQUIRE(x > 0);  // 展开：if (!(x>0)) return false;
                  // 后面再接 else 会出问题

// ✅ 用 do { } while(0) 包裹多语句宏
#define REQUIRE(cond) do { if (!(cond)) return false; } while(0)
```

## 条件编译的典型用途

```cpp
// 调试日志
#ifndef NDEBUG
    #define DBG_LOG(msg) std::cerr << __FILE__ << ":" << __LINE__ \
                                    << " " << msg << std::endl
#else
    #define DBG_LOG(msg)
#endif

// 平台适配
#if defined(_WIN32) || defined(_WIN64)
    #define PLATFORM_WINDOWS
#elif defined(__linux__)
    #define PLATFORM_LINUX
#elif defined(__APPLE__)
    #define PLATFORM_MACOS
#endif

// 编译器检测
#if defined(__GNUC__) || defined(__clang__)
    #define LIKELY(x)   __builtin_expect(!!(x), 1)
    #define UNLIKELY(x) __builtin_expect(!!(x), 0)
#else
    #define LIKELY(x)   (x)
    #define UNLIKELY(x) (x)
#endif

// 禁用拷贝
#define DISABLE_COPY(Class) \
    Class(const Class&) = delete; \
    Class& operator=(const Class&) = delete;
```

## 常用预定义宏与标识符

```cpp
__FILE__             // 当前文件名
__LINE__             // 当前行号
__func__             // 函数局部预定义标识符，不是预处理宏（C++11 起）
__DATE__             // 编译日期
__TIME__             // 编译时间
__cplusplus          // 语言模式标记；常见值：C++17=201703L、C++20=202002L、C++23=202302L

#include <cassert>

// assert 是宏；定义 NDEBUG 时不求值其表达式。
assert(ptr != nullptr);         // 运行时断言（NDEBUG 时消除）
static_assert(sizeof(int) == 4, "int must be 4 bytes");  // static_assert 是语言关键字
```

仅当目标平台确实要求 `int` 为 4 字节时，这条 `static_assert` 才是合理的工程约束；不要把它当成 C++ 对所有平台的保证。判断标准库特性的可用性时，优先检查对应 `__cpp_*` feature-test macro，而不是只比较 `__cplusplus`。

## 宏 vs C++ 特性

| 目的 | 宏 | C++ 替代 |
|------|-----|---------|
| 常量定义 | `#define PI 3.14` | `constexpr double PI = 3.14;` |
| 类型别名 | `#define BYTE unsigned char` | `using Byte = unsigned char;` |
| 函数式宏 | `#define MIN(a,b) ...` | `std::min` template |
| 条件编译 | `#ifdef DEBUG` | 仍需预处理条件；`if constexpr` 只适用于可编译代码中的编译期分支 |
| token 拼接/字符串化 | `##` / `#` | 没有通用的语言级等价机制 |
| 头文件守卫 | `#ifndef...#define` | `#pragma once`（非标准但广泛支持）|

> **工程建议**：在 C++ 中尽量减少宏，把常量、类型和普通函数表达为语言实体。宏在预处理阶段工作，不遵循 C++ 作用域和类型检查；但条件编译、头文件守卫、token 拼接/字符串化以及某些跨编译器兼容层仍需要或适合使用宏。诊断位置可优先考虑 C++20 `std::source_location`；`__FILE__`、`__LINE__` 仍常见于断言和宏生成的调用点。`__DATE__`、`__TIME__` 会把构建时间带入产物，需纳入可复现构建考量。使用 `assert` 时不要放有副作用的表达式，因为定义 `NDEBUG` 后断言表达式不会求值。

**参考资料：** 下一步：[02-CMake and Dependencies (CMake 与依赖)](<./02-CMake and Dependencies (CMake 与依赖).md>)

# 从诊断信息走完整条构建链

同一头文件会被每个包含它的翻译单元分别展开；头文件守卫只防止**单个翻译单元内**重复包含，并不消除多个目标文件里同名外部定义。预处理器不知道 C++ 类型，编译器通常不知道其他目标文件，链接器才把引用与定义对上。这个分工解释了为什么“每个 `.cpp` 都能编译”仍可能链接失败。

在 Linux + GNU 工具链中，可对已有的 `a.cpp`、`b.cpp` 分别执行 `g++ -E a.cpp -o a.ii`、`g++ -c a.cpp -o a.o`、`g++ -c b.cpp -o b.o`，再以 `nm -C a.o b.o` 比较符号，最后运行 `g++ a.o b.o -o app`。`U` 表示该目标文件引用未定义符号，`T` 通常表示代码段中的全局定义；具体符号类型和输出取决于目标格式与工具。`nm` 展示的是目标文件的证据，不是所有 ODR 违规都必然被链接器检出。

**排错顺序**：语法或缺类型先看预处理结果与编译选项；`undefined reference` 看定义是否编译进目标、签名是否一致及库是否参与链接；`multiple definition` 查重复的外部定义。静态库还要考虑链接器对库和引用的处理顺序。前向声明只适用于不需要完整类型的地方，不能靠它定义按值成员或调用成员函数。

# 考察题目

## 1. 动手题

制造宏污染和重复符号两个构建问题，分别用预处理输出与符号表定位。

> [!note]- 验收要点
> 能指出宏替换后的代码及链接冲突来源；修复后从干净目录重建。

## 2. 机制追问

同名符号在多个源文件中定义，编译各自成功但链接失败，怎样定位？

> [!note]- 参考答案
> 区分翻译单元与链接阶段，检查头文件定义、宏展开、符号可见性和一次定义规则；用目标文件符号表辅助定位。

## 3. 阶段定位题

头文件定义普通外部函数 `int f() { return 1; }`，两个 `.cpp` 都包含它，各自编译成功而一起链接失败。头文件守卫是否能解决？写出修复方式。

> [!note]- 参考答案
> 不能；守卫只作用于各自翻译单元。改为头文件声明、一个 `.cpp` 定义，或在满足 ODR 条件时将定义标为 `inline`。用 `nm -C` 查两个目标中的定义；链接器不保证发现所有 ODR 违规。
