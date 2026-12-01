---
study_stage: reference
review_due:
tags:
  - topic/debugging
  - topic/learning
---

> [!abstract] 主题入口：调试
> 导航页，不解释机制。`debugging` 出现在 6 个模块、11 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 调试在各模块的位置

## 01 基础能力

- [01-Problem Solving and Debugging (问题求解与调试)](<../../01-Foundations (基础能力)/04-Foundation Practice (基础实践)/01-Problem Solving and Debugging (问题求解与调试).md>) — 能答：线上只知道“偶尔失败”，如何从现象走到可验证的根因？

## 02 工程基础

- [02-Conflicts and Recovery (冲突与恢复)](<../../02-Engineering Fundamentals (工程基础)/01-Git and Delivery (Git 与交付)/02-Conflicts and Recovery (冲突与恢复).md>) — 能答：合并冲突出现时，为什么不能只删冲突标记？如何确认恢复命令不会丢工作？
- [02-Debugging and Failure Localization (调试与故障定位)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/02-Debugging and Failure Localization (调试与故障定位).md>) — 能答：请求超时能否直接归因于数据库？怎样建立定位链？
- [03-Memory Safety and Dynamic Analysis (内存安全与动态分析)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/03-Memory Safety and Dynamic Analysis (内存安全与动态分析).md>) — 能答：ASan 未报错能否证明代码没有数据竞争？
- [05-Observability Logs Metrics and Tracing (可观测性、日志、指标与追踪)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/05-Observability Logs Metrics and Tracing (可观测性、日志、指标与追踪).md>) — 能答：一次请求失败，日志、指标和追踪各能回答什么？

## 03 C++ 后端

- [03-Exceptions and Debugging (异常与调试)](<../../03-C++ Backend (C++ 后端)/06-Engineering Practice (工程实践)/03-Exceptions and Debugging (异常与调试).md>) — 能答：构造函数中途抛异常，哪些对象会析构？如何定位资源泄漏？
- [05-Profiling and Optimization (性能分析与优化)](<../../03-C++ Backend (C++ 后端)/06-Engineering Practice (工程实践)/05-Profiling and Optimization (性能分析与优化).md>) — 能答：发现某函数占 CPU 样本最多，能否立即重写？

## 05 Go 后端

- [05-Errors Panic Defer and Resource Safety (错误、panic、defer 与资源安全)](<../../05-Go Backend (Go 后端)/01-Go Foundations (Go 基础)/05-Errors Panic Defer and Resource Safety (错误、panic、defer 与资源安全).md>) — 能答：一次数据库调用失败后，错误该在哪里包装，defer 何时执行？

## 06 系统与网络

- [13-Debugging and Tracing (调试与追踪)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/13-Debugging and Tracing (调试与追踪).md>) — 能答：服务卡住时，strace、gdb 和 perf 各适合回答什么问题？

## 08 云原生与可靠性

- [05-Kubernetes Troubleshooting and Production Operations (Kubernetes 排障与生产运维)](<../../08-Cloud Native and Reliability (云原生与可靠性)/01-Containers and Kubernetes (容器与 Kubernetes)/05-Kubernetes Troubleshooting and Production Operations (Kubernetes 排障与生产运维).md>) — 能答：部署后请求失败，为什么先看事件、探针和配置版本而不是直接重启 Pod？
- [03-Incident Response Chaos and Recovery (事故响应、混沌与恢复)](<../../08-Cloud Native and Reliability (云原生与可靠性)/03-Reliability Engineering (可靠性工程)/03-Incident Response Chaos and Recovery (事故响应、混沌与恢复).md>) — 能答：故障演练怎样证明恢复能力而不是只制造中断？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：debugging -->
