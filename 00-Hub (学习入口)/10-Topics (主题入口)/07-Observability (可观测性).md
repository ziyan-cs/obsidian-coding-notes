---
study_stage: reference
review_due:
tags:
  - topic/observability
  - topic/learning
---

> [!abstract] 主题入口：可观测性
> 导航页，不解释机制。`observability` 出现在 8 个模块、9 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 可观测性在各模块的位置

## 02 工程基础

- [05-Observability Logs Metrics and Tracing (可观测性、日志、指标与追踪)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/05-Observability Logs Metrics and Tracing (可观测性、日志、指标与追踪).md>) — 能答：一次请求失败，日志、指标和追踪各能回答什么？
- [06-Security Detection and Incident Evidence (安全检测与事件证据)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/06-Security Detection and Incident Evidence (安全检测与事件证据).md>) — 能答：一条安全告警命中后，怎样证明是攻击而非误报？

## 03 C++ 后端

- [04-Testing and Observability (测试与可观测性)](<../../03-C++ Backend (C++ 后端)/06-Engineering Practice (工程实践)/04-Testing and Observability (测试与可观测性).md>) — 能答：单元测试全绿但线上请求失败，下一步应如何收集证据？

## 04 Python 工程

- [02-Type Hints Logging and Linting (类型日志与静态检查)](<../../04-Python Engineering (Python 工程)/02-Quality and Automation (质量与自动化)/02-Type Hints Logging and Linting (类型日志与静态检查).md>) — 能答：类型检查通过后，外部 JSON 是否可直接作为内部对象使用？

## 05 Go 后端

- [05-Observability and Operations (可观测性与运行)](<../../05-Go Backend (Go 后端)/03-Web Services (Web 服务)/05-Observability and Operations (可观测性与运行).md>) — 能答：请求偶发超时，Go 服务最少应记录哪些可关联信号？

## 08 云原生与可靠性

- [01-SLO Error Budgets and Alerting (SLO、错误预算与告警)](<../../08-Cloud Native and Reliability (云原生与可靠性)/03-Reliability Engineering (可靠性工程)/01-SLO Error Budgets and Alerting (SLO、错误预算与告警).md>) — 能答：CPU 使用率高是否应该直接触发用户可用性告警？

## 09 安全工程

- [02-Security Logging and Detection (安全日志与检测)](<../../09-Security Engineering (安全工程)/03-Isolation Detection and Response (隔离、检测与响应)/02-Security Logging and Detection (安全日志与检测).md>) — 能答：记录所有请求体是否能提高安全检测能力？

## 10 AI 系统工程

- [03-AI Observability Cost and Security (AI 可观测性、成本与安全)](<../../10-AI Systems Engineering (AI 系统工程)/03-AI Infrastructure (AI 基础设施)/03-AI Observability Cost and Security (AI 可观测性、成本与安全).md>) — 能答：AI 请求成功返回，为何仍可能是产品失败？

## 11 项目实践

- [05-Observability and Performance (可观测性与性能)](<../../11-Projects (项目实践)/03-Engineering Decision Records (工程决策记录)/05-Observability and Performance (可观测性与性能).md>) — 能答：服务平均延迟下降，为什么仍需检查 p99 和错误率？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：observability -->
