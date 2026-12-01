---
study_stage: reference
review_due:
tags:
  - topic/resource-management
  - topic/learning
---

> [!abstract] 主题入口：资源管理
> 导航页，不解释机制。`resource-management` 出现在 9 个模块、38 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 资源管理在各模块的位置

## 01 基础能力

- [08-Virtual Memory Paging and Allocation (虚拟内存、分页与分配)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/08-Virtual Memory Paging and Allocation (虚拟内存、分页与分配).md>) — 能答：首次访问已分配内存发生缺页，是否说明程序出错？

## 03 C++ 后端

- [00-C++ Backend Standard (C++ 后端标准与自测)](<../../03-C++ Backend (C++ 后端)/00-C++ Backend Standard (C++ 后端标准与自测).md>) — 能答：`shared_ptr` 的引用计数线程安全，为什么不代表所指对象线程安全？
- [02-Arrays Strings and IO (数组字符串与输入输出)](<../../03-C++ Backend (C++ 后端)/01-Language Basics (语言基础)/02-Arrays Strings and IO (数组字符串与输入输出).md>) — 能答：读取一行含空格的文本，为什么直接用 operator>> 可能不符合需求？如何处理失败？
- [01-Types Pointers and References (类型指针与引用)](<../../03-C++ Backend (C++ 后端)/02-Object and Resource Model (对象与资源模型)/01-Types Pointers and References (类型指针与引用).md>) — 能答：函数返回局部变量的引用为什么危险？指针与引用分别能表达哪些状态？
- [02-Memory Layout and Allocation (内存布局与分配)](<../../03-C++ Backend (C++ 后端)/02-Object and Resource Model (对象与资源模型)/02-Memory Layout and Allocation (内存布局与分配).md>) — 能答：对象占用的存储与对象生命周期是同一回事吗？
- [03-Object Lifetime and Copy Control (对象生命周期与拷贝控制)](<../../03-C++ Backend (C++ 后端)/02-Object and Resource Model (对象与资源模型)/03-Object Lifetime and Copy Control (对象生命周期与拷贝控制).md>) — 能答：资源句柄类默认复制为什么可能双重释放？应怎样定义复制或移动契约？
- [04-Polymorphism and Inheritance (多态与继承)](<../../03-C++ Backend (C++ 后端)/02-Object and Resource Model (对象与资源模型)/04-Polymorphism and Inheritance (多态与继承).md>) — 能答：通过基类指针删除派生对象，什么时候会出错？如何判断该用继承还是组合？
- [06-RAII and Custom Allocation (RAII 与自定义分配)](<../../03-C++ Backend (C++ 后端)/02-Object and Resource Model (对象与资源模型)/06-RAII and Custom Allocation (RAII 与自定义分配).md>) — 能答：异常在资源获取后抛出，怎样保证资源恰好释放一次？
- [01-Modern C++ Foundations (现代 C++ 基础)](<../../03-C++ Backend (C++ 后端)/03-Modern C++ (现代 C++)/01-Modern C++ Foundations (现代 C++ 基础).md>) — 能答：auto 和 Lambda 让代码更短，但可能隐藏什么语义？
- [02-Value Categories and Move (值类别与移动语义)](<../../03-C++ Backend (C++ 后端)/03-Modern C++ (现代 C++)/02-Value Categories and Move (值类别与移动语义).md>) — 能答：调用 std::move(x) 后是否发生了移动？x 还能用吗？
- [03-Smart Pointers (智能指针)](<../../03-C++ Backend (C++ 后端)/03-Modern C++ (现代 C++)/03-Smart Pointers (智能指针).md>) — 能答：两个 shared_ptr 相互持有时为什么不会自动释放？怎样设计观察关系？
- [06-Vocabulary Types and Views (词汇类型与视图)](<../../03-C++ Backend (C++ 后端)/03-Modern C++ (现代 C++)/06-Vocabulary Types and Views (词汇类型与视图).md>) — 能答：函数返回 string_view 指向局部 string 会发生什么？optional 与 variant 又解决什么问题？
- [08-Coroutines (协程)](<../../03-C++ Backend (C++ 后端)/03-Modern C++ (现代 C++)/08-Coroutines (协程).md>) — 能答：co_await 是否自动把计算移到另一个线程？协程对象最重要的资源是什么？
- [01-Sequence Containers (顺序容器)](<../../03-C++ Backend (C++ 后端)/04-STL and Data Structures (STL 与数据结构)/01-Sequence Containers (顺序容器).md>) — 能答：vector 扩容后，原来的元素引用和迭代器还能用吗？
- [01-Threads Locks and Coordination (线程锁与协作)](<../../03-C++ Backend (C++ 后端)/05-Concurrency and Performance (并发与性能)/01-Threads Locks and Coordination (线程锁与协作).md>) — 能答：条件变量等待偶发卡死，如何检查共享状态与通知顺序？
- [03-Thread Pool (线程池)](<../../03-C++ Backend (C++ 后端)/05-Concurrency and Performance (并发与性能)/03-Thread Pool (线程池).md>) — 能答：线程池关闭时，已提交任务和新提交任务应如何处理？
- [03-Exceptions and Debugging (异常与调试)](<../../03-C++ Backend (C++ 后端)/06-Engineering Practice (工程实践)/03-Exceptions and Debugging (异常与调试).md>) — 能答：构造函数中途抛异常，哪些对象会析构？如何定位资源泄漏？

## 04 Python 工程

- [02-Objects Names Mutability and Copying (对象、名称、可变性与复制)](<../../04-Python Engineering (Python 工程)/01-Python Foundations (Python 基础)/02-Objects Names Mutability and Copying (对象、名称、可变性与复制).md>) — 能答：函数修改列表参数后调用方也变化，复制一层列表为何仍可能互相影响？
- [05-Iteration Generators and Protocols (迭代、生成器与协议)](<../../04-Python Engineering (Python 工程)/01-Python Foundations (Python 基础)/05-Iteration Generators and Protocols (迭代、生成器与协议).md>) — 能答：生成器创建时为何没有读取文件？资源应在何时关闭？
- [06-Classes Dataclasses and Object Model (类、数据类与对象模型)](<../../04-Python Engineering (Python 工程)/01-Python Foundations (Python 基础)/06-Classes Dataclasses and Object Model (类、数据类与对象模型).md>) — 能答：dataclass 字段持有列表时，多个实例为何可能共享或暴露内部状态？
- [07-Paths Files Serialization and Time (路径、文件、序列化与时间)](<../../04-Python Engineering (Python 工程)/01-Python Foundations (Python 基础)/07-Paths Files Serialization and Time (路径、文件、序列化与时间).md>) — 能答：写 JSON 文件时进程中途退出，如何避免原文件变成半截？
- [08-Exceptions Context Managers and Typing (异常、上下文与类型)](<../../04-Python Engineering (Python 工程)/01-Python Foundations (Python 基础)/08-Exceptions Context Managers and Typing (异常、上下文与类型).md>) — 能答：with 块内抛异常，资源一定会释放吗？类型标注能阻止运行时错误吗？
- [02-Data Processing Boundaries (数据处理边界)](<../../04-Python Engineering (Python 工程)/03-Backend Assistance (后端辅助)/02-Data Processing Boundaries (数据处理边界).md>) — 能答：数据文件突然变大十倍，原脚本为何可能失效？
- [04-Async IO and Concurrency (异步 I-O 与并发)](<../../04-Python Engineering (Python 工程)/03-Backend Assistance (后端辅助)/04-Async IO and Concurrency (异步 I-O 与并发).md>) — 能答：异步请求数量不设上限，为什么单线程事件循环仍可能耗尽资源？

## 05 Go 后端

- [02-Slices Maps Strings and Memory (切片、映射、字符串与内存)](<../../05-Go Backend (Go 后端)/01-Go Foundations (Go 基础)/02-Slices Maps Strings and Memory (切片、映射、字符串与内存).md>) — 能答：把 slice 传给函数后 append，调用方为何有时看见修改、有时看不见？
- [05-Errors Panic Defer and Resource Safety (错误、panic、defer 与资源安全)](<../../05-Go Backend (Go 后端)/01-Go Foundations (Go 基础)/05-Errors Panic Defer and Resource Safety (错误、panic、defer 与资源安全).md>) — 能答：一次数据库调用失败后，错误该在哪里包装，defer 何时执行？
- [01-Goroutines Channels and sync (并发原语)](<../../05-Go Backend (Go 后端)/02-Concurrency and Runtime (并发与运行时)/01-Goroutines Channels and sync (并发原语).md>) — 能答：生产者退出后，消费者一直阻塞在 channel 上，谁应该关闭它？
- [02-Context Cancellation and Errors (取消传播与错误)](<../../05-Go Backend (Go 后端)/02-Concurrency and Runtime (并发与运行时)/02-Context Cancellation and Errors (取消传播与错误).md>) — 能答：HTTP 请求取消后，下游查询仍继续运行，最常见的缺口是什么？
- [01-SQL Access and Transactions (SQL 访问与事务)](<../../05-Go Backend (Go 后端)/04-Data Integration (数据集成)/01-SQL Access and Transactions (SQL 访问与事务).md>) — 能答：事务函数中途返回错误时，连接与事务如何处理？

## 06 系统与网络

- [03-Timers (定时器)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/03-Timers (定时器).md>) — 能答：取消定时器后回调仍执行，可能是什么竞态？
- [04-Connections Buffers and Framing (连接缓冲与分帧)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/04-Connections Buffers and Framing (连接缓冲与分帧).md>) — 能答：慢客户端导致输出缓冲持续增长，服务器应如何保护自己？
- [06-Graceful Shutdown and Drain (优雅关闭与请求排空)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/06-Graceful Shutdown and Drain (优雅关闭与请求排空).md>) — 能答：优雅关闭为何要先停止接入，再等待旧请求？

## 07 数据系统与分布式

- [10-Connection Pool (连接池)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/10-Connection Pool (连接池).md>) — 能答：连接池开得越大，吞吐就越高吗？

## 08 云原生与可靠性

- [01-Container Images and Runtime (容器镜像与运行时)](<../../08-Cloud Native and Reliability (云原生与可靠性)/01-Containers and Kubernetes (容器与 Kubernetes)/01-Container Images and Runtime (容器镜像与运行时).md>) — 能答：镜像在本机能运行，在受限容器中启动失败，先检查哪些运行契约？
- [04-Cluster Scheduling Resources and Storage (集群调度、资源与存储)](<../../08-Cloud Native and Reliability (云原生与可靠性)/01-Containers and Kubernetes (容器与 Kubernetes)/04-Cluster Scheduling Resources and Storage (集群调度、资源与存储).md>) — 能答：Pod 长期 Pending 与运行后 OOMKilled，各自先看什么？

## 09 安全工程

- [03-Secure Coding and Memory Safety (安全编码与内存安全)](<../../09-Security Engineering (安全工程)/01-Application Security (应用安全)/03-Secure Coding and Memory Safety (安全编码与内存安全).md>) — 能答：输入经过 JSON 解析，为什么仍不能直接拼入 SQL 或命令？
- [01-Sandboxing and Untrusted Execution (沙箱与不可信执行)](<../../09-Security Engineering (安全工程)/03-Isolation Detection and Response (隔离、检测与响应)/01-Sandboxing and Untrusted Execution (沙箱与不可信执行).md>) — 能答：在容器里执行不可信代码，为什么仍需要额外限制？

## 11 项目实践

- [01-Resource Lifetime (资源生命周期)](<../../11-Projects (项目实践)/03-Engineering Decision Records (工程决策记录)/01-Resource Lifetime (资源生命周期).md>) — 能答：一次请求跨网络、线程和数据库时，如何画出资源所有权？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：resource-management -->
