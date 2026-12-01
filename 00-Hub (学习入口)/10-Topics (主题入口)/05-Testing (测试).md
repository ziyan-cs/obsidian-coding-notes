---
study_stage: reference
review_due:
tags:
  - topic/testing
  - topic/learning
---

> [!abstract] 主题入口：测试
> 导航页，不解释机制。`testing` 出现在 8 个模块、22 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 测试在各模块的位置

## 01 基础能力

- [02-Testing and Verification (测试与验证)](<../../01-Foundations (基础能力)/04-Foundation Practice (基础实践)/02-Testing and Verification (测试与验证).md>) — 能答：一个函数只测正常输入为何不够？怎样从契约设计最小测试集？

## 02 工程基础

- [00-Engineering Fundamentals Standard (工程基础标准与自测)](<../../02-Engineering Fundamentals (工程基础)/00-Engineering Fundamentals Standard (工程基础标准与自测).md>) — 能答：一个修改在本机通过、CI 链接失败，你会如何区分环境、依赖、ABI 和构建图问题？
- [03-CI CD (持续集成与交付)](<../../02-Engineering Fundamentals (工程基础)/01-Git and Delivery (Git 与交付)/03-CI CD (持续集成与交付).md>) — 能答：CI 通过是否等于可以安全发布？流水线还需验证什么？
- [01-Testing Strategy and Evidence (测试策略与证据)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/01-Testing Strategy and Evidence (测试策略与证据).md>) — 能答：接口测试中何时使用替身，何时必须访问真实依赖？
- [02-Debugging and Failure Localization (调试与故障定位)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/02-Debugging and Failure Localization (调试与故障定位).md>) — 能答：请求超时能否直接归因于数据库？怎样建立定位链？
- [04-Performance Benchmarking and Profiling (性能基准与剖析)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/04-Performance Benchmarking and Profiling (性能基准与剖析).md>) — 能答：优化后 QPS 增加 20%，如何判断确实由改动造成？
- [07-Release Verification and Quality Gates (发布验证与质量门禁)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/07-Release Verification and Quality Gates (发布验证与质量门禁).md>) — 能答：上线门禁为什么不能只看单元测试通过？

## 03 C++ 后端

- [04-Testing and Observability (测试与可观测性)](<../../03-C++ Backend (C++ 后端)/06-Engineering Practice (工程实践)/04-Testing and Observability (测试与可观测性).md>) — 能答：单元测试全绿但线上请求失败，下一步应如何收集证据？

## 04 Python 工程

- [00-Python Engineering Standard (Python 工程标准与自测)](<../../04-Python Engineering (Python 工程)/00-Python Engineering Standard (Python 工程标准与自测).md>) — 能答：可变默认参数为什么危险，默认参数在什么时候求值？
- [01-pytest Fixtures and Test Doubles (测试夹具与替身)](<../../04-Python Engineering (Python 工程)/02-Quality and Automation (质量与自动化)/01-pytest Fixtures and Test Doubles (测试夹具与替身).md>) — 能答：测试通过但生产依赖行为不同，fixture 和替身可能掩盖了什么？
- [02-Type Hints Logging and Linting (类型日志与静态检查)](<../../04-Python Engineering (Python 工程)/02-Quality and Automation (质量与自动化)/02-Type Hints Logging and Linting (类型日志与静态检查).md>) — 能答：类型检查通过后，外部 JSON 是否可直接作为内部对象使用？
- [03-Project Quality Baseline (项目质量基线)](<../../04-Python Engineering (Python 工程)/02-Quality and Automation (质量与自动化)/03-Project Quality Baseline (项目质量基线).md>) — 能答：一个 Python 脚本何时算可交付的小项目？
- [04-Property Fuzz and Integration Testing (性质、模糊与集成测试)](<../../04-Python Engineering (Python 工程)/02-Quality and Automation (质量与自动化)/04-Property Fuzz and Integration Testing (性质、模糊与集成测试).md>) — 能答：为解析器写模糊测试时，怎样判断随机输入暴露的是真错误？
- [01-HTTP Automation and API Checks (HTTP自动化与接口检查)](<../../04-Python Engineering (Python 工程)/03-Backend Assistance (后端辅助)/01-HTTP Automation and API Checks (HTTP自动化与接口检查).md>) — 能答：自动重试一个 POST 请求可能造成什么问题？
- [03-Testing Packaging and Delivery (测试打包与交付)](<../../04-Python Engineering (Python 工程)/04-Python Practice (Python 实践)/03-Testing Packaging and Delivery (测试打包与交付).md>) — 能答：本地 `python script.py` 能运行，为什么仍可能不是可交付包？

## 05 Go 后端

- [04-Testing and Quality (测试与质量)](<../../05-Go Backend (Go 后端)/03-Web Services (Web 服务)/04-Testing and Quality (测试与质量).md>) — 能答：Go 的 `-race` 没报错，是否证明服务没有并发问题？
- [03-First Service Delivery (首个服务交付)](<../../05-Go Backend (Go 后端)/05-Go Practice (Go 实践)/03-First Service Delivery (首个服务交付).md>) — 能答：首个服务通过本机测试后，还缺哪些最低交付证据？

## 09 安全工程

- [04-Security Requirements and Verification (安全需求与验证)](<../../09-Security Engineering (安全工程)/01-Application Security (应用安全)/04-Security Requirements and Verification (安全需求与验证).md>) — 能答：“系统要安全”为什么不能直接成为验收项？
- [03-Security Testing and Vulnerability Management (安全测试与漏洞管理)](<../../09-Security Engineering (安全工程)/02-Identity Cloud and Supply Chain (身份、云与供应链)/03-Security Testing and Vulnerability Management (安全测试与漏洞管理).md>) — 能答：扫描器发现高危依赖后，能否直接按 CVSS 排序修复？

## 10 AI 系统工程

- [04-Evaluation Data and Experiment Design (评估数据与实验设计)](<../../10-AI Systems Engineering (AI 系统工程)/01-AI Foundations (AI 基础)/04-Evaluation Data and Experiment Design (评估数据与实验设计).md>) — 能答：两个提示词在十个样本上胜负各半，能否断定效果相同？
- [03-Agent Workflow Evaluation and Safety (Agent 工作流、评估与安全)](<../../10-AI Systems Engineering (AI 系统工程)/02-LLM Applications and Agents (大模型应用与智能体)/03-Agent Workflow Evaluation and Safety (Agent 工作流、评估与安全).md>) — 能答：工具调用通过 schema 校验，却试图访问其他租户的工单，在哪一层拦截？

## 11 项目实践

- [02-Testing Benchmark and Evidence (测试压测与证据)](<../../11-Projects (项目实践)/01-Project Method (项目方法)/02-Testing Benchmark and Evidence (测试压测与证据).md>) — 能答：项目声称“压测达到一万 QPS”，最低还需提供什么证据？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：testing -->
