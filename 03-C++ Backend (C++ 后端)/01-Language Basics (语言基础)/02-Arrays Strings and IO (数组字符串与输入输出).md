---
study_stage: backlog
review_due:
tags: [language/cpp, topic/resource-management]
---

> [!abstract] 本篇要点
> 能根据长度、所有权和读写需求选择数组、`vector`、`string` 或视图；能正确处理一行输入及文件打开失败。

# 序列的长度、所有权与边界

C 数组 `int raw[3]{1, 2, 3};` 自带三个元素，但传给接收 `int*` 的函数时会转换为首元素指针，长度信息丢失。`std::array<T, N>` 固定大小且持有元素，`std::vector<T>` 动态扩容且持有元素；`std::span<T>`（C++20）是带长度的非拥有视图。视图不延长底层存储的生命周期。

```cpp
#include <array>
#include <vector>
#include <iostream>

int main() {
    std::array<int, 3> fixed{1, 2, 3};
    std::vector<int> dynamic{1, 2, 3};
    dynamic.reserve(8);         // 预留容量，不增加 size()
    dynamic.push_back(4);
    std::cout << fixed.at(1) << ' ' << dynamic.size() << '\n';
}
```

`operator[]` 要求索引有效；`at()` 越界抛 `std::out_of_range`。`reserve` 可能使所有指向 `vector` 元素的迭代器、指针、引用失效；`shrink_to_fit` 只是请求，不能依赖它一定缩容。函数接口应优先保留长度信息，不要把裸指针和“可能不一致”的长度拆开传。

# 字符串：文本不是字节缓冲区的同义词

C 风格字符串以 `'\0'` 终止，`strlen` 需要扫描至终止符；若目标缓冲区不足，`strcpy` 等函数可能越界。普通文本优先用 `std::string`，它管理长度和存储；但按字节计数的 `size()` 不等于 Unicode 字符数。

```cpp
#include <string>
#include <string_view>
#include <iostream>

int main() {
    std::string text{"alpha,beta"};
    const auto comma = text.find(',');
    if (comma != std::string::npos) {
        std::string_view first{text.data(), comma}; // 借用 text 的存储
        std::cout << first << '\n';
    }
}
```

`std::string_view` 不拥有数据，也不保证 `data()` 指向的片段以 NUL 结尾；不能把任意 `view.data()` 交给期待 C 字符串的接口。修改或销毁底层 `string` 后，先前保存的视图可能悬空。需要独立持有则复制成 `std::string`。调用 `c_str()` 获得的指针同样只在字符串未失效的期间有效。

# 输入输出：把失败作为正常分支

`operator>>` 读取 token，遇空白停止；`std::getline` 读取一行。先用 `>>` 再用 `getline` 时，残余换行符会让后者读取空行。下面直接按行读并解析，避免混用。

```cpp
#include <fstream>
#include <iostream>
#include <sstream>
#include <string>

int main() {
    std::ifstream in{"input.txt"};
    if (!in) {
        std::cerr << "cannot open input.txt\n";
        return 1;
    }
    std::string line;
    while (std::getline(in, line)) {
        std::istringstream fields{line};
        int id{};
        std::string name;
        if (!(fields >> id >> name)) {
            std::cerr << "invalid row: " << line << '\n';
            continue;
        }
        std::cout << id << ": " << name << '\n';
    }
    if (in.bad()) {
        std::cerr << "read error\n";
        return 1;
    }
}
```

文件流析构会关闭文件，但写入错误可能要到 `flush()` 或 `close()` 才暴露；关键输出应显式检查流状态。`std::cerr` 是与标准错误关联的流，不应宣称它在所有环境中“立即输出”或绝对不缓冲。`std::endl` 会写换行并刷新；只需换行时用 `'\n'`。

## 动手验证

1. 先 `reserve(8)` 后检查 `size()` 与 `capacity()`；再 `push_back`，说明二者差异。
2. 构造 `std::string_view{text.data(), 5}` 并输出；解释为什么不能直接传给 `strlen`。
3. 用正常行、空行、非法 ID、文件不存在四种输入运行文件示例，记录各分支行为。

**参考资料：** [01-Sequence Containers (顺序容器)](<../04-STL and Data Structures (STL 与数据结构)/01-Sequence Containers (顺序容器).md>) · 规范依据：[string_view](https://eel.is/c++draft/string.view)、[文件流](https://eel.is/c++draft/fstream)

# 按行解析：区分读到空行与读不到行

`getline` 成功读到空行时返回的流仍可用，`line` 为空；到达文件末尾且没有再读到字符时提取失败，循环结束。读取成功不等于内容合法，字段提取也要单独检查。下面约定每行恰好是一个可表示的 `int` 和一个不含空白的名字；额外字段、空行或数字溢出都判为非法。

```cpp
#include <iostream>
#include <sstream>
#include <string>

int main() {
    std::string line;
    while (std::getline(std::cin, line)) {
        std::istringstream fields{line};
        int id{};
        std::string name, extra;
        if (!(fields >> id >> name) || (fields >> extra))
            std::cout << "invalid\n";
        else
            std::cout << id << ":" << name << '\n';
    }
    return std::cin.bad() ? 1 : 0;
}
```

编译 `g++ -std=c++17 -Wall -Wextra -Wconversion rows.cpp -o rows`；输入 `12 Ada`、空行、`x Bob`、`2 Bob extra` 四行，依次输出 `12:Ada`、`invalid`、`invalid`、`invalid`。结束输入用 EOF；仅用 `bad()` 报告底层读错误，正常 EOF 不是错误。

这里 `getline` 不限制行长度，来自不可信客户端时应在读取阶段实施长度上限，而不是先无限读入再检查；若名字需要包含空格，则必须重新定义字段边界，例如明确分隔符和转义规则。UTF-8 文本的字节长度也不等于字符数。

## 边界练习：扩容与借用

一个 `vector` 保存了 `&v[0]`，随后 `push_back` 导致重新分配。此时还能解引用旧指针吗？如果未重新分配呢？

> [!note]- 参考答案
> 重新分配后旧指针失效，解引用是未定义行为；未重新分配时已有元素的指针和引用仍有效，但原来的 `end()` 迭代器失效。不能在操作前只看 `size()` 猜测是否重新分配。

# 考察题目

## 1. 动手题

实现读取含空格的一行并解析两个字段，输入空行、超长行和非法数字时返回明确错误。

> [!note]- 验收要点
> `getline` 保留整行；每一步检查流状态与范围，不能把读取失败当成合法空值。

## 2. 机制追问

读取一行含空格的文本，为什么直接用 operator>> 可能不符合需求？如何处理失败？

> [!note]- 参考答案
> 格式化提取通常以空白分隔；整行应使用 getline，并检查流状态、编码、长度和空输入，不能把读取失败当成合法空字符串。
