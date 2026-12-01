---
study_stage: reference
review_due:
tags:
  - topic/performance
  - topic/learning
---

> [!abstract] 主题入口：性能
> 导航页，不解释机制。`performance` 出现在 8 个模块、17 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 性能在各模块的位置

## 01 基础能力

- [04-Memory Hierarchy and IO (存储层级与输入输出)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/04-Memory Hierarchy and IO (存储层级与输入输出).md>) — 能答：顺序扫描为何常比随机访问快？缓存命中率高是否一定意味着 I/O 快？
- [12-Performance and System Thinking (性能与系统思维)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/12-Performance and System Thinking (性能与系统思维).md>) — 能答：吞吐量翻倍后尾延迟恶化，为什么不能只看平均耗时？
- [02-Probability Statistics and Queueing (概率、统计与排队)](<../../01-Foundations (基础能力)/03-Mathematics and Reasoning (数学与推理)/02-Probability Statistics and Queueing (概率、统计与排队).md>) — 能答：短时间压测观测到低延迟，为什么不能直接承诺高峰期也如此？

## 02 工程基础

- [04-Performance Benchmarking and Profiling (性能基准与剖析)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/04-Performance Benchmarking and Profiling (性能基准与剖析).md>) — 能答：优化后 QPS 增加 20%，如何判断确实由改动造成？

## 03 C++ 后端

- [06-RAII and Custom Allocation (RAII 与自定义分配)](<../../03-C++ Backend (C++ 后端)/02-Object and Resource Model (对象与资源模型)/06-RAII and Custom Allocation (RAII 与自定义分配).md>) — 能答：异常在资源获取后抛出，怎样保证资源恰好释放一次？
- [04-Lock Free and Performance (无锁与性能)](<../../03-C++ Backend (C++ 后端)/05-Concurrency and Performance (并发与性能)/04-Lock Free and Performance (无锁与性能).md>) — 能答：CAS 成功是否意味着无锁栈正确且更快？
- [05-Profiling and Optimization (性能分析与优化)](<../../03-C++ Backend (C++ 后端)/06-Engineering Practice (工程实践)/05-Profiling and Optimization (性能分析与优化).md>) — 能答：发现某函数占 CPU 样本最多，能否立即重写？

## 06 系统与网络

- [11-Zero Copy (零拷贝)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/11-Zero Copy (零拷贝).md>) — 能答：sendfile 被称为零拷贝，是否代表完全没有任何数据复制？
- [08-HTTP 2 (HTTP 2)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/08-HTTP 2 (HTTP 2).md>) — 能答：HTTP/2 多路复用消除了所有队头阻塞吗？
- [05-Benchmarking (压测)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/05-Benchmarking (压测).md>) — 能答：压测报告只有 QPS，为什么无法判断服务是否满足目标？

## 07 数据系统与分布式

- [09-Query Analysis and Optimization (查询分析与优化)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/09-Query Analysis and Optimization (查询分析与优化).md>) — 能答：EXPLAIN 显示用了索引，查询仍慢，下一步看什么？
- [04-Redis Runtime and Client (Redis 运行时与客户端)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/02-Cache and Proxy (缓存与代理)/04-Redis Runtime and Client (Redis 运行时与客户端).md>) — 能答：客户端请求 Redis 偶发超时，为什么不能只调大超时？
- [05-Nginx Proxy and Load Balancing (Nginx 代理与负载均衡)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/02-Cache and Proxy (缓存与代理)/05-Nginx Proxy and Load Balancing (Nginx 代理与负载均衡).md>) — 能答：代理返回 502 与应用返回 500，排查路径有何不同？

## 08 云原生与可靠性

- [02-Capacity Autoscaling and Cost (容量、自动扩缩与成本)](<../../08-Cloud Native and Reliability (云原生与可靠性)/03-Reliability Engineering (可靠性工程)/02-Capacity Autoscaling and Cost (容量、自动扩缩与成本).md>) — 能答：请求量翻倍后，副本数翻倍是否一定足够？

## 10 AI 系统工程

- [01-Inference Serving Batching and Caching (推理服务、批处理与缓存)](<../../10-AI Systems Engineering (AI 系统工程)/03-AI Infrastructure (AI 基础设施)/01-Inference Serving Batching and Caching (推理服务、批处理与缓存).md>) — 能答：批处理提高吞吐，为何可能让单请求尾延迟变差？

## 11 项目实践

- [02-Testing Benchmark and Evidence (测试压测与证据)](<../../11-Projects (项目实践)/01-Project Method (项目方法)/02-Testing Benchmark and Evidence (测试压测与证据).md>) — 能答：项目声称“压测达到一万 QPS”，最低还需提供什么证据？
- [05-Observability and Performance (可观测性与性能)](<../../11-Projects (项目实践)/03-Engineering Decision Records (工程决策记录)/05-Observability and Performance (可观测性与性能).md>) — 能答：服务平均延迟下降，为什么仍需检查 p99 和错误率？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：performance -->
