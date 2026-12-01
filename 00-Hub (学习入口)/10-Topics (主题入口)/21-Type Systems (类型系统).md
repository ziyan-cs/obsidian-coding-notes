---
study_stage: reference
review_due:
tags:
  - topic/type-systems
  - topic/learning
---

> [!abstract] 主题入口：类型系统
> 导航页，不解释机制。`type-systems` 出现在 3 个模块、13 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 类型系统在各模块的位置

## 03 C++ 后端

- [01-Core Syntax and Functions (核心语法与函数)](<../../03-C++ Backend (C++ 后端)/01-Language Basics (语言基础)/01-Core Syntax and Functions (核心语法与函数).md>) — 能答：函数接收一个对象时，值、引用和 const 引用分别表达什么契约？
- [01-Types Pointers and References (类型指针与引用)](<../../03-C++ Backend (C++ 后端)/02-Object and Resource Model (对象与资源模型)/01-Types Pointers and References (类型指针与引用).md>) — 能答：函数返回局部变量的引用为什么危险？指针与引用分别能表达哪些状态？
- [04-Polymorphism and Inheritance (多态与继承)](<../../03-C++ Backend (C++ 后端)/02-Object and Resource Model (对象与资源模型)/04-Polymorphism and Inheritance (多态与继承).md>) — 能答：通过基类指针删除派生对象，什么时候会出错？如何判断该用继承还是组合？
- [05-Templates (模板)](<../../03-C++ Backend (C++ 后端)/02-Object and Resource Model (对象与资源模型)/05-Templates (模板).md>) — 能答：模板定义只放在 cpp 中，别的翻译单元调用时为何可能链接失败？
- [04-Perfect Forwarding and Universal References (完美转发与万能引用)](<../../03-C++ Backend (C++ 后端)/03-Modern C++ (现代 C++)/04-Perfect Forwarding and Universal References (完美转发与万能引用).md>) — 能答：模板包装函数为什么不能对所有参数都直接 std::move？
- [05-Compile Time Programming (编译期编程)](<../../03-C++ Backend (C++ 后端)/03-Modern C++ (现代 C++)/05-Compile Time Programming (编译期编程).md>) — 能答：constexpr 函数是否每次调用都在编译期执行？
- [06-Vocabulary Types and Views (词汇类型与视图)](<../../03-C++ Backend (C++ 后端)/03-Modern C++ (现代 C++)/06-Vocabulary Types and Views (词汇类型与视图).md>) — 能答：函数返回 string_view 指向局部 string 会发生什么？optional 与 variant 又解决什么问题？
- [07-Concepts and SFINAE (Concepts 与 SFINAE)](<../../03-C++ Backend (C++ 后端)/03-Modern C++ (现代 C++)/07-Concepts and SFINAE (Concepts 与 SFINAE).md>) — 能答：模板调用失败时，Concepts 比无约束模板改善了什么？

## 04 Python 工程

- [06-Classes Dataclasses and Object Model (类、数据类与对象模型)](<../../04-Python Engineering (Python 工程)/01-Python Foundations (Python 基础)/06-Classes Dataclasses and Object Model (类、数据类与对象模型).md>) — 能答：dataclass 字段持有列表时，多个实例为何可能共享或暴露内部状态？
- [08-Exceptions Context Managers and Typing (异常、上下文与类型)](<../../04-Python Engineering (Python 工程)/01-Python Foundations (Python 基础)/08-Exceptions Context Managers and Typing (异常、上下文与类型).md>) — 能答：with 块内抛异常，资源一定会释放吗？类型标注能阻止运行时错误吗？
- [02-Type Hints Logging and Linting (类型日志与静态检查)](<../../04-Python Engineering (Python 工程)/02-Quality and Automation (质量与自动化)/02-Type Hints Logging and Linting (类型日志与静态检查).md>) — 能答：类型检查通过后，外部 JSON 是否可直接作为内部对象使用？

## 05 Go 后端

- [01-Syntax Values Structs and Methods (语法、值、结构体与方法)](<../../05-Go Backend (Go 后端)/01-Go Foundations (Go 基础)/01-Syntax Values Structs and Methods (语法、值、结构体与方法).md>) — 能答：Go 方法用值接收者还是指针接收者，如何判断？
- [03-Interfaces Embedding and Generics (接口、嵌入与泛型)](<../../05-Go Backend (Go 后端)/01-Go Foundations (Go 基础)/03-Interfaces Embedding and Generics (接口、嵌入与泛型).md>) — 能答：接口变量看似非 nil 却包含 nil 指针，为什么比较结果不是 nil？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：type-systems -->
