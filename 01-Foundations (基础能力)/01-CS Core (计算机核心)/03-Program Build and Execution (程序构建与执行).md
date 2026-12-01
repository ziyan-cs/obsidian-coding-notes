---
study_stage: backlog
review_due:
tags: [topic/build, topic/systems]
---

# 程序构建与执行

`g++ main.cpp -o app` 一条命令背后是四个工具和五类错误边界。**分清错误发生在哪一段，比记住编译选项更有用**：`undefined reference` 不是语法错误，`cannot open shared object` 也不是链接错误。

## 先看它接在哪

- 前置：[计算机系统总览](<./01-Computer System Overview (计算机系统总览).md>)（可执行文件与进程的分层）、[数据表示](<./02-Data Representation (数据表示).md>)（符号与地址的表示）。
- 后续：[虚拟内存、分页与分配](<./08-Virtual Memory Paging and Allocation (虚拟内存、分页与分配).md>)（装载后地址空间如何建立）。

## 一条线：从源文件到 main

```mermaid
flowchart TD
    A[源文件 + 头文件] -->|预处理| B[翻译单元]
    B -->|编译 + 优化| C[汇编]
    C -->|汇编| D[可重定位目标 .o]
    D -->|链接| E[可执行文件 ELF]
    E -->|execve| F[内核装载 + 动态链接器]
    F --> G[_start → main]
```

五个阶段对应五类错误，看到报错先定位阶段：

| 阶段 | 典型错误 | 关键词 |
| --- | --- | --- |
| 预处理 | 头文件找不到、宏展开异常 | `file not found` |
| 编译 | 类型、语法、模板实例化 | `no matching function` |
| 链接 | 缺少定义、重复定义、库顺序 | `undefined reference`、`multiple definition` |
| 装载 | 找不到共享库、ABI 不匹配 | `cannot open shared object`、`Exec format error` |
| 运行 | 越界、UB、数据竞争 | signal、sanitizer、崩溃栈 |

## 翻译单元与头文件

一个 `.cpp` 经过 `#include` 文本展开与条件编译，形成一个**翻译单元**。头文件不是"单独编译后粘进来"，这解释了 include guard、`#pragma once`、ODR 与编译时间问题。

```bash
g++ -std=c++20 -E main.cpp -o main.ii   # 只预处理
g++ -std=c++20 -S main.cpp -o main.s    # 生成汇编
g++ -std=c++20 -c main.cpp -o main.o    # 生成可重定位目标
g++ main.o util.o -o app                # 链接
```

## `.o` 还不是可运行程序

目标文件里有机器指令，但外部符号的地址尚未确定，链接器靠 **relocation** 修正。查看方式：

```bash
readelf -h -S -r main.o      # 头、节表、重定位
objdump -drC main.o          # 反汇编 + 重定位；-C 解 mangling
nm -C main.o                 # 符号表（U 表示未定义）
```

### Section 与 Segment 不是一回事

- **Section** 服务编译与链接：`.text`、`.rodata`、`.data`、`.bss`、符号表、重定位节。
- **Segment** 服务加载：program header 描述哪些文件区域被映射成可读/可写/可执行的内存。

`.bss` 常见以 `SHT_NOBITS` 表示——文件里不保存成片的零字节，但运行时占地址空间。

## 静态链接、动态链接与 ABI

- `.a` 是目标文件归档；链接器只抽取当前未解析符号需要的成员，因此 **库在命令行中的顺序**可能影响 GNU ld 的解析结果（被依赖者放后面）。
- 动态可执行文件记录 `DT_NEEDED` 与解释器路径，运行时由动态链接器解析符号。
- 共享库更新必须保持 **ABI 兼容**（符号名、调用约定、结构布局、行为），文件名相同不代表可以安全替换。

```bash
ldd app                 # 运行时依赖（会加载，慎用在陌生二进制上）
readelf -dW app         # dynamic section：NEEDED / RPATH / RUNPATH
readelf -lW app         # program headers：INTERP
```

### PIC、GOT、PLT 与可复现构建

PIC 是位置无关代码，常用于共享库（如 `-fPIC`）；PIE 是可重定位的可执行文件（通常编译 `-fPIE`、链接 `-pie`），为 ASLR 提供条件，ASLR 是否启用由运行环境决定。以常见 ELF ABI 为例，代码可用 PC 相对寻址；外部数据地址可经 GOT 间接获得，外部函数调用可经 PLT 跳转并由动态链接器解析 GOT 项。是否使用 PLT、何时绑定由架构、编译选项及链接器决定，不能把具体序列当成 C++ 保证。

```bash
g++ -fPIC -shared util.cpp -o libutil.so
readelf -rW libutil.so
objdump -dC libutil.so
```

同一源码的构建结果还受工具链版本、目标架构、选项、依赖、构建路径、时间戳和随机输入影响。可复现构建应固定工具链与依赖、隔离目录、消除或规范化非确定输入（例如支持时使用 `SOURCE_DATE_EPOCH` 和路径映射），在两个独立目录构建并逐字节比较；保存源码版本、构建参数、build ID 与调试符号供排障。固定这些输入也不自动证明所有工具均确定性。

## 装载与进入 main

`execve` 之后，内核建立地址空间、映射可执行文件与解释器，把控制权交给动态链接器；动态链接器完成重定位后调用入口 `_start`，由运行库初始化并调用 `main`。`main` 的返回值经运行库交给 `exit`，最终由内核回收。

所以"程序从 `main` 开始"只是**源码视角**；运行时真正的入口在 `_start`。

## 入口参数、弱符号与地址随机化

- `main(int argc, char **argv, char **envp)` 的三个参数由运行库在 `_start` 之后准备好，不是内核直接传给 `main`。
- 弱符号与 COMDAT：`inline` 函数、模板实例、`inline` 变量在多个翻译单元里都会生成一份，链接器按 COMDAT 规则保留一份；显式弱符号（`__attribute__((weak))`）的解析依 ELF ABI 与工具链；未定义弱符号可能解析为零，调用前必须检查，绝不是自动提供空实现。这解释了"头文件里定义函数却不报重复定义"。
- PIE 与 ASLR：现代发行版默认生成位置无关可执行文件，装载基址随机化由内核与 `personality` 决定；这与链接期无关，属运行时行为。

## 动手验证（g++ 15.3.0 / Linux 6.18.57）

```cpp
// util.cpp
int util(int x) { return x * 2; }
```

```cpp
// main.cpp
#include <cstdio>
int util(int);           // 声明：告诉编译器"有人在别处定义"
int main() { std::printf("%d\n", util(21)); }
```

```bash
g++ -std=c++20 -c util.cpp -o util.o
g++ -std=c++20 -c main.cpp -o main.o
g++ main.o -o app                        # 故意不链接 util.o
```

实测：前两步退出码 0；第三步失败，报 `undefined reference to 'util(int)'`。
补上 `g++ main.o util.o -o app` 后成功，运行输出 `42`。

再观察装载阶段的错误：

```bash
ldd app                                  # 列出 libc 等依赖
```

## 必须记住的结论（含适用条件）

1. **五个阶段五类错误**；报错关键词决定先查哪一步。
2. **头文件是文本包含**；因此 ODR、include guard、编译时间都与它相关。
3. **`.o` 仍有未解析符号**，靠链接器重定位；`undefined reference` 属链接期。
4. **section 服务链接、segment 服务加载**，不能口语混用。
5. **同名共享库不等于 ABI 兼容**；升级要核对符号与布局。

## 常见误区

> [!warning] 常见误区
> - 认为 `undefined reference` 是编译错误，于是去改语法。
> - 认为 `inline` 只是"请求内联优化"，忽略它对 ODR 与链接的影响。
> - 认为静态链接的程序"完全不共享代码页"；同一可执行文件的多个进程仍可共享只读映射。
> - 认为程序从 `main` 开始执行；运行时入口是 `_start`。

## 练习

1. 制造一次 `undefined reference`，记录报错阶段与关键词；再说出两种修复方式。
2. 用 `nm` 与 `readelf -r` 观察同一个 `.o`：哪些符号是未定义的，重定位节指向哪些位置？
3. 线上程序编译通过但启动报 `cannot open shared object file`。写出两条确认命令，并说明各自排除了什么。

> [!note]- 参考答案（第 1 题）
> 链接阶段，关键词 `undefined reference`；修复：把含定义的 `.o`/库加入链接命令，或把定义放进同一翻译单元（如头文件中的 `inline`）。

> [!note]- 参考答案（第 2 题）
> `nm -C` 中 `U` 标出未定义符号；`readelf -r` 列出重定位项，指向调用点或数据引用的偏移，链接时由定义地址填充。

> [!note]- 参考答案（第 3 题）
> `ldd ./app` 看依赖能否解析；`readelf -d ./app` 看 `NEEDED` 与 `RPATH/RUNPATH`。前者排除"库缺失"，后者排除"找错路径/版本"。

## 参考资料

- ELF 规范（System V ABI）与 `man 5 elf`
- GNU ld 文档（归档成员抽取与库顺序）
- `man 1 ld.so`、`man 8 ld.so`（动态链接器与 `LD_LIBRARY_PATH`/`RPATH` 行为）
- 实测环境：g++ 15.3.0、GNU ld、Linux 6.18.57；报错文本随工具链版本略有差异

### 原文依据与学习路径

- [GCC documentation](https://gcc.gnu.org/onlinedocs/gcc/)
- [GNU Binutils documentation](https://sourceware.org/binutils/docs/)
- [GNU ld linker scripts](https://sourceware.org/binutils/docs/ld/Scripts.html)
- [Linux execve(2)](https://man7.org/linux/man-pages/man2/execve.2.html)
下一步：[Memory Hierarchy and IO (存储层级与输入输出)](<./04-Memory Hierarchy and IO (存储层级与输入输出).md>)
