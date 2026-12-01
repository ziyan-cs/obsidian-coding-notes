---
study_stage: backlog
review_due:
tags: [topic/systems]
---

# 数据表示

同一串 `11111111`，可以是 255、-1、一个位掩码，或 UTF-8 里不合法的一段字节。**位模式本身没有含义，是类型、编码和协议在赋予含义。**
这一篇建立一套"看位就知边界"的判断力：什么时候会溢出、什么时候会丢精度、什么时候只是写法不同。

## 先看它接在哪

- 前置：[计算机系统总览](<./01-Computer System Overview (计算机系统总览).md>)——存储程序模型与"位串"的概念。
- 后续：[程序构建与执行](<./03-Program Build and Execution (程序构建与执行).md>)——数字如何在二进制里被链接与装载。

## 三个层次，不要混

```mermaid
flowchart LR
    A[位模式 bit pattern] --> B[类型 type：怎么解释]
    B --> C[编码 encoding：怎么跨边界交换]
    C --> D[协议约定：位宽 字节序 版本]
```

- **类型**决定运算规则（有符号/无符号、位宽、转换顺序）。
- **编码**决定写进文件或网络时的字节序列（UTF-8、IEEE 754、小端）。
- **协议**决定两端如何解释同一串字节（字段宽度、字节序、版本）。

## 整数：范围、溢出与转换

### 补码与范围

| 类型 | 范围 | 运算模型 |
| --- | --- | --- |
| 无符号 N 位 | $0 \dots 2^N-1$ | 按模 $2^N$ 回绕 |
| 有符号 N 位 | $-2^{N-1} \dots 2^{N-1}-1$ | 补码表示；越界不是"回绕" |

补码让加法器统一处理正负数，且只有一个零。8 位下 `-5` 的位模式是 `11111011`，按无符号读是 251。

> [!warning] 关键边界
> 表示法（补码）与运算规则（溢出）是两件事：**无符号溢出有定义（模运算），有符号溢出在 C++ 是未定义行为**。编译器可以假定它不发生，并据此优化。

### 转换顺序

混合整数运算先做整型提升（promotion），再按"常用算术转换"决定公共类型；结果取决于位宽、rank 与可表示范围，而不是"都变成 unsigned"。

```cpp
// 片段：仅演示语义，非完整程序
std::uint32_t u = 1;
int i = -1;
bool r = i < u;      // 常见 32 位平台：i 被转换为 uint32_t，r == false
```

工程做法：不要让符号承担两种含义（集合大小 vs 差值）；转换前用 `std::in_range<T>`（C++20）或显式检查。

## 浮点：近似的数系

IEEE 754 把数拆成"符号 + 指数 + 尾数"：

| 格式（常见类型） | 指数位 | 尾数位 |
| --- | ---: | ---: |
| binary32（`float`） | 8 | 23 |
| binary64（`double`） | 11 | 52 |

两者都有 1 位符号；正规数的尾数隐含一个前导 1。

正规数：$(-1)^s\times(1.f)\times 2^{e-bias}$。指数全 0 用于零与次正规数，全 1 用于无穷与 NaN。

由此得到三条实用结论：

1. `0.1` 不能被有限二进制小数的精度整除，存的是最近可表示值。
2. 加法不满足结合律，并行归约可能改变末位。
3. 比较要按场景选策略：同一赋值的两个值可以 `==`；计算结果用相对/绝对误差或 ULP。

`NaN` 与任何值（含自身）比较都不相等，判断用 `std::isnan`。`+0.0 == -0.0` 为真，但 `std::signbit` 能区分。

## 文本：码点 ≠ 字节 ≠ 用户看到的字符

UTF-8 用 1–4 字节编码 Unicode 标量值，ASCII 与之兼容：

| 码点范围 | 字节模式 |
| --- | --- |
| U+0000–U+007F | `0xxxxxxx` |
| U+0080–U+07FF | `110xxxxx 10xxxxxx` |
| U+0800–U+FFFF | `1110xxxx 10xxxxxx 10xxxxxx` |
| U+10000–U+10FFFF | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` |

三个"字符数"不是一回事：字节数、码点数、字素簇（grapheme cluster）。因此 `s.size()` 不代表用户看到的字符数；按字节截断还可能截在连续字节中间。

## 字节序、对齐与序列化

```text
0x12345678
小端（x86-64）：78 56 34 12
大端（网络字节序）：12 34 56 78
```

- 字节序描述多字节标量在内存中的排列，不影响单字节。
- 结构体里的 padding 由 ABI 与对齐决定，**不是传输格式**：直接把结构体内存写进网络会泄漏 padding、绑定本机端序。
- 正确做法：逐字段定义位宽、端序、合法范围、缺省值与版本。

```cpp
// 片段：常见的整型序列化
std::uint32_t net = htonl(value);      // 主机序 → 网络序
std::memcpy(buf, &net, sizeof net);    // 不依赖结构体布局
```

## 位运算、别名与 `char` 的三副面孔

- 掩码与移位：`x & (1u << n)` 提取位；`>>` 对负数在 C++20 前由实现定义；C++20 起向负无穷取整（仍不要依赖它拆位域）。
- 严格别名规则：通过不相关类型的指针访问同一对象，是未定义行为；`std::bit_cast`（C++20）与 `memcpy` 是安全的重解释方式，`reinterpret_cast` 不行。
- `char` 是否带符号由实现定义：`char`、`signed char`、`unsigned char` 是三种类型；处理字节一律用 `unsigned char` 或 `std::byte`。
- 跨字节边界交换可用 `__builtin_bswap32` 或 C++23 `std::byteswap`；手写移位在移位量为 0 时也要保证不越界。

### UTF-8 格式与无效输入

| Unicode 标量值 | UTF-8 字节模式 |
| --- | --- |
| U+0000–U+007F | `0xxxxxxx` |
| U+0080–U+07FF | `110xxxxx 10xxxxxx` |
| U+0800–U+FFFF（排除 U+D800–U+DFFF） | `1110xxxx 10xxxxxx 10xxxxxx` |
| U+10000–U+10FFFF | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` |

合法编码必须使用最短形式：拒绝过长编码、孤立续字节、截断、代理项和超过 U+10FFFF 的值；解码器按协议报告错误或明确替换，不要静默当作有效字符。截断至少按码点边界，用户界面还需按 grapheme cluster；规范化和大小写策略需由协议明确。

### 移位边界（C++）

先做整数提升，再判断移位数：右操作数必须非负且小于**提升后的左操作数位宽**，否则未定义。C++20 起有符号右移向负无穷取整；旧标准负值右移为实现定义。位掩码优先用无符号类型，避免 `x & -x` 对有符号最小值取负造成溢出；`<bit>` 的 `std::popcount`、`std::rotl` 等可表达意图。不要假设 `1u` 在所有实现都是 32 位，也不要以手写移位替代语义不同的有符号除法。

## 动手观察（实测环境：g++ 15.3.0 / Linux 6.18.57 / x86-64）

```cpp
#include <bit>
#include <bitset>
#include <cstdint>
#include <cstdio>
#include <iomanip>
#include <iostream>

int main() {
    std::uint8_t a = 255;
    std::uint8_t b = a + 1;                 // 先提升为 int，再窄化
    std::printf("b=%u\n", static_cast<unsigned>(b));

    double x = 0.1 + 0.2;
    std::printf("0.1+0.2==0.3 ? %d\n", x == 0.3);

    float f = 0.1f;
    auto raw = std::bit_cast<std::uint32_t>(f);
    std::cout << std::hex << raw << "\n";
    std::cout << (std::endian::native == std::endian::little) << "\n";
}
```

打印结果：`b=0`、`0.1+0.2==0.3 ? 0`、`3dcccccd`、`1`。
注意 `b==0` 的理由是"提升后窄化"，不是"8 位内回绕"。

## 必须记住的结论（含适用条件）

1. **位模式无语义**；含义来自类型、编码与协议。
2. **无符号溢出按模回绕**（有定义）；**有符号溢出是 UB**（C++ 标准，不随平台改变）。
3. **混合整数运算先提升再转换**；结果由位宽与符号共同决定。
4. **浮点是近似**；比较策略按场景选，不能用一句"浮点不能 `==`"概括。
5. **跨边界传输必须显式约定位宽、端序与编码**；内存布局不是协议。

## 常见误区

> [!warning] 常见误区
> - 认为"补码"意味着有符号溢出可以按回绕推理——表示法与运算规则是两件事。
> - 把 epsilon 写死成绝对值，用于所有数量级的比较。
> - 认为 Unicode 码点、UTF-8 字节和界面字符一一对应。
> - 直接把结构体内存 `send` 出去，忽略 padding 与端序。

## 练习

1. `std::uint8_t a = 255; auto b = a + 1;` 与 `std::uint8_t b = a + 1;` 的 `b` 类型和值分别是什么？为什么？
2. 写出把 `double` 与 `0` 比较、以及把两个计算结果比较的两种正确策略，并说明各自适用条件。
3. 你要设计一个二进制协议头，包含一个版本号（0–255）与一个长度（最大 1 MB）。写出字段定义，并说明为什么不能直接用 `struct { uint8_t v; uint32_t len; }` 发送。

> [!note]- 参考答案（第 1 题）
> `auto` 推导为 `int`，值为 256；显式声明为 `std::uint8_t` 时发生窄化，值为 0。差别来自"先提升为 int 再赋值"。

> [!note]- 参考答案（第 2 题）
> 与 0 比较可用 `x == 0.0`（若语义是精确零）；两个计算结果比较用相对误差（大数量级）或 ULP（需要精度保证），极小数叠加绝对误差。

> [!note]- 参考答案（第 3 题）
> 版本 1 字节、长度 4 字节网络序、`len ≤ 1<<20`；不能直发结构体是因为 padding、端序与 ABI 差异都会让对端读错，必须逐字段编码并声明版本。

## 参考资料

- ISO C++ working draft：`[basic.fundamental]`、`[conv]`、`[expr.shift]`、`[bit.cast]`
- IEEE 754-2019（binary32/binary64 的编码与特殊值）
- The Unicode Standard（编码形式与标量值定义，版本随发布更新）
- 实测环境：g++ 15.3.0、Linux 6.18.57、x86-64；输出数值仅在该环境验证

### 原文依据与学习路径

- [C++ working draft: fundamental types](https://eel.is/c++draft/basic.fundamental)
- [C++ working draft: shift operators](https://eel.is/c++draft/expr.shift)
- [The Unicode Standard — latest version](https://www.unicode.org/versions/latest/)
- [Unicode 18.0 Core Specification: Conformance and Unicode Encoding Forms](https://unicode.org/versions/Unicode18.0.0/core-spec/chapter-3/)
