---
study_stage: reference
review_due:
tags:
  - topic/systems
  - topic/learning
---

> [!abstract] 主题入口：系统
> 导航页，不解释机制。`systems` 出现在 5 个模块、31 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 系统在各模块的位置

## 01 基础能力

- [00-Foundations Standard (基础能力标准与自测)](<../../01-Foundations (基础能力)/00-Foundations Standard (基础能力标准与自测).md>) — 能答：为什么 `0.1 + 0.2` 可能不等于精确的 `0.3`，工程上应如何比较？
- [01-Computer System Overview (计算机系统总览)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/01-Computer System Overview (计算机系统总览).md>) — 能答：一段源代码成为正在运行的进程，要经过哪些关键边界？CPU 执行指令时为何还需要操作系统？
- [02-Data Representation (数据表示)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/02-Data Representation (数据表示).md>) — 能答：同一组字节为何可能被读成负数、浮点数或文字？跨机器传输时必须约定什么？
- [03-Program Build and Execution (程序构建与执行)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/03-Program Build and Execution (程序构建与执行).md>) — 能答：程序编译通过却在启动时找不到共享库，错误落在哪个阶段？如何定位？
- [04-Memory Hierarchy and IO (存储层级与输入输出)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/04-Memory Hierarchy and IO (存储层级与输入输出).md>) — 能答：顺序扫描为何常比随机访问快？缓存命中率高是否一定意味着 I/O 快？
- [05-Operating System Overview and Boot (操作系统总览与启动)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/05-Operating System Overview and Boot (操作系统总览与启动).md>) — 能答：从开机到用户程序运行，固件、引导程序、内核分别负责什么？
- [06-Processes and Threads (进程与线程)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/06-Processes and Threads (进程与线程).md>) — 能答：两个任务需要共享内存又要隔离故障，进程和线程如何取舍？
- [07-Context Switching and Scheduling (上下文切换与调度)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/07-Context Switching and Scheduling (上下文切换与调度).md>) — 能答：服务线程频繁切换但 CPU 利用率不高，可能在等什么？怎样验证？
- [08-Virtual Memory Paging and Allocation (虚拟内存、分页与分配)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/08-Virtual Memory Paging and Allocation (虚拟内存、分页与分配).md>) — 能答：首次访问已分配内存发生缺页，是否说明程序出错？
- [09-File Systems and Storage (文件系统与存储)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/09-File Systems and Storage (文件系统与存储).md>) — 能答：写入成功后立刻断电，数据一定还在吗？哪些层次需要确认？
- [10-Synchronization Primitives (同步原语)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/10-Synchronization Primitives (同步原语).md>) — 能答：条件变量通知已经发出，等待线程为何仍可能继续等待？正确写法是什么？
- [12-Performance and System Thinking (性能与系统思维)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/12-Performance and System Thinking (性能与系统思维).md>) — 能答：吞吐量翻倍后尾延迟恶化，为什么不能只看平均耗时？

## 03 C++ 后端

- [02-Memory Layout and Allocation (内存布局与分配)](<../../03-C++ Backend (C++ 后端)/02-Object and Resource Model (对象与资源模型)/02-Memory Layout and Allocation (内存布局与分配).md>) — 能答：对象占用的存储与对象生命周期是同一回事吗？
- [02-Atomics and Memory Order (原子与内存序)](<../../03-C++ Backend (C++ 后端)/05-Concurrency and Performance (并发与性能)/02-Atomics and Memory Order (原子与内存序).md>) — 能答：线程 B 用 acquire 读取 flag，却仍可能看不到线程 A 的普通写，缺了什么条件？

## 05 Go 后端

- [03-Scheduler GC and Memory (调度 GC 与内存)](<../../05-Go Backend (Go 后端)/02-Concurrency and Runtime (并发与运行时)/03-Scheduler GC and Memory (调度 GC 与内存).md>) — 能答：服务延迟尖峰出现时，看到 GC 就能断定是 GC 导致吗？

## 06 系统与网络

- [00-Systems and Networking Standard (系统与网络标准与自测)](<../../06-Systems and Networking (系统与网络)/00-Systems and Networking Standard (系统与网络标准与自测).md>) — 能答：epoll 返回“就绪”意味着什么，为什么仍需处理短读写和 `EAGAIN`？
- [01-Shell Commands and Pipelines (Shell 命令与管道)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/01-Shell Commands and Pipelines (Shell 命令与管道).md>) — 能答：管道最后一条命令成功，前面的查找失败，脚本为什么仍可能返回成功？
- [02-Files Permissions and Environment (文件权限与环境)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/02-Files Permissions and Environment (文件权限与环境).md>) — 能答：程序在终端能访问文件，作为服务启动却失败，先核对什么？
- [03-System Administration (系统管理)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/03-System Administration (系统管理).md>) — 能答：磁盘空间够但服务仍无法写入，可能还有哪些系统限制？
- [04-Processes and IPC (进程与进程间通信)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/04-Processes and IPC (进程与进程间通信).md>) — 能答：父进程 fork 后子进程退出，却留下僵尸进程，为什么？
- [05-POSIX Thread Lifecycle (POSIX 线程生命周期)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/05-POSIX Thread Lifecycle (POSIX 线程生命周期).md>) — 能答：pthread 创建成功后不 join 也不 detach，会留下什么资源问题？
- [06-Thread Synchronization (线程同步)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/06-Thread Synchronization (线程同步).md>) — 能答：共享队列的消费者在条件变量上醒来却发现队列为空，属于错误吗？
- [07-Signals and Signal Handling (信号与处理)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/07-Signals and Signal Handling (信号与处理).md>) — 能答：信号处理函数里直接打印日志、加锁并关闭复杂对象，为什么危险？
- [08-IO Models and Multiplexing (IO 模型与多路复用)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/08-IO Models and Multiplexing (IO 模型与多路复用).md>) — 能答：非阻塞 I/O 是否等于异步 I/O？epoll 告知可读后还需做什么？
- [09-epoll API and Trigger Modes (epoll API 与触发模式)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/09-epoll API and Trigger Modes (epoll API 与触发模式).md>) — 能答：ET 模式只读一次就返回事件循环，为什么可能漏掉后续数据？
- [10-epoll Internals (epoll 内部实现)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/10-epoll Internals (epoll 内部实现).md>) — 能答：为什么不能简单说 epoll 的所有操作都是 O(1)？
- [11-Zero Copy (零拷贝)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/11-Zero Copy (零拷贝).md>) — 能答：sendfile 被称为零拷贝，是否代表完全没有任何数据复制？
- [12-System Calls and Libraries (系统调用与动态库)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/12-System Calls and Libraries (系统调用与动态库).md>) — 能答：调用 read 时从用户代码到内核经历什么？libc 函数一定是系统调用吗？
- [13-Debugging and Tracing (调试与追踪)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/13-Debugging and Tracing (调试与追踪).md>) — 能答：服务卡住时，strace、gdb 和 perf 各适合回答什么问题？
- [01-TCP and IP Fundamentals (TCP 与 IP 基础)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/01-TCP and IP Fundamentals (TCP 与 IP 基础).md>) — 能答：客户端知道域名和端口后，数据如何到达目标进程？

## 10 AI 系统工程

- [02-Training Inference and Model Lifecycle (训练、推理与模型生命周期)](<../../10-AI Systems Engineering (AI 系统工程)/01-AI Foundations (AI 基础)/02-Training Inference and Model Lifecycle (训练、推理与模型生命周期).md>) — 能答：模型版本更新后输出变化，如何判断是训练、推理配置还是数据问题？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：systems -->
