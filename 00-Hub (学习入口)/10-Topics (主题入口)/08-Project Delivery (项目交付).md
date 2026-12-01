---
study_stage: reference
review_due:
tags:
  - topic/project-delivery
  - topic/learning
---

> [!abstract] 主题入口：项目交付
> 导航页，不解释机制。`project-delivery` 出现在 7 个模块、32 篇笔记里；条目提示摘自对应笔记；题目和交付说明以原文为准。

# 项目交付在各模块的位置

## 02 工程基础

- [01-Git Model and Branches (Git 模型与分支)](<../../02-Engineering Fundamentals (工程基础)/01-Git and Delivery (Git 与交付)/01-Git Model and Branches (Git 模型与分支).md>) — 能答：本地提交、分支和远端分支各是什么？一次可审查变更应如何组织？
- [02-Conflicts and Recovery (冲突与恢复)](<../../02-Engineering Fundamentals (工程基础)/01-Git and Delivery (Git 与交付)/02-Conflicts and Recovery (冲突与恢复).md>) — 能答：合并冲突出现时，为什么不能只删冲突标记？如何确认恢复命令不会丢工作？
- [03-CI CD (持续集成与交付)](<../../02-Engineering Fundamentals (工程基础)/01-Git and Delivery (Git 与交付)/03-CI CD (持续集成与交付).md>) — 能答：CI 通过是否等于可以安全发布？流水线还需验证什么？
- [01-Testing Strategy and Evidence (测试策略与证据)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/01-Testing Strategy and Evidence (测试策略与证据).md>) — 能答：接口测试中何时使用替身，何时必须访问真实依赖？
- [07-Release Verification and Quality Gates (发布验证与质量门禁)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/07-Release Verification and Quality Gates (发布验证与质量门禁).md>) — 能答：上线门禁为什么不能只看单元测试通过？

## 03 C++ 后端

- [02-CMake and Dependencies (CMake 与依赖)](<../../03-C++ Backend (C++ 后端)/06-Engineering Practice (工程实践)/02-CMake and Dependencies (CMake 与依赖).md>) — 能答：CMake 中库能编译，使用它的程序却缺头文件或链接库，问题可能在哪？

## 04 Python 工程

- [09-CLI Configuration and Subprocesses (命令行、配置与子进程)](<../../04-Python Engineering (Python 工程)/01-Python Foundations (Python 基础)/09-CLI Configuration and Subprocesses (命令行、配置与子进程).md>) — 能答：调用外部命令时，为什么不宜拼接用户输入成 shell 字符串？
- [03-Project Quality Baseline (项目质量基线)](<../../04-Python Engineering (Python 工程)/02-Quality and Automation (质量与自动化)/03-Project Quality Baseline (项目质量基线).md>) — 能答：一个 Python 脚本何时算可交付的小项目？
- [03-C++ Go Python Collaboration (多语言协作)](<../../04-Python Engineering (Python 工程)/03-Backend Assistance (后端辅助)/03-C++ Go Python Collaboration (多语言协作).md>) — 能答：把 C++ 库直接嵌入 Go 服务与通过进程/协议调用，各有什么边界？
- [01-Python Project Practice Workflow (Python 项目实践流程)](<../../04-Python Engineering (Python 工程)/04-Python Practice (Python 实践)/01-Python Project Practice Workflow (Python 项目实践流程).md>) — 能答：从一次性脚本升级为项目，最先要明确哪些边界？
- [02-Automation Project Template (自动化项目模板)](<../../04-Python Engineering (Python 工程)/04-Python Practice (Python 实践)/02-Automation Project Template (自动化项目模板).md>) — 能答：自动化工具重复运行会不会造成重复修改，怎样设计最小可验证版本？

## 05 Go 后端

- [01-Go Service Practice Workflow (Go 服务实践流程)](<../../05-Go Backend (Go 后端)/05-Go Practice (Go 实践)/01-Go Service Practice Workflow (Go 服务实践流程).md>) — 能答：Go 服务从入口到依赖关闭，应先定义哪些契约？
- [02-C++ to Go Decision Notes (C++ 到 Go 迁移决策)](<../../05-Go Backend (Go 后端)/05-Go Practice (Go 实践)/02-C++ to Go Decision Notes (C++ 到 Go 迁移决策).md>) — 能答：性能要求高是否足以决定全部服务都写 C++？
- [03-First Service Delivery (首个服务交付)](<../../05-Go Backend (Go 后端)/05-Go Practice (Go 实践)/03-First Service Delivery (首个服务交付).md>) — 能答：首个服务通过本机测试后，还缺哪些最低交付证据？

## 08 云原生与可靠性

- [01-Infrastructure as Code and GitOps (基础设施即代码与 GitOps)](<../../08-Cloud Native and Reliability (云原生与可靠性)/02-Platform Engineering (平台工程)/01-Infrastructure as Code and GitOps (基础设施即代码与 GitOps).md>) — 能答：Git 中配置正确，线上状态却不同，如何判断是漂移还是同步失败？
- [02-Developer Platforms and Golden Paths (开发者平台与黄金路径)](<../../08-Cloud Native and Reliability (云原生与可靠性)/02-Platform Engineering (平台工程)/02-Developer Platforms and Golden Paths (开发者平台与黄金路径).md>) — 能答：服务模板为什么不能只提供一份“能跑”的脚手架？

## 11 项目实践

- [00-Project Standard (项目标准与自测)](<../../11-Projects (项目实践)/00-Project Standard (项目标准与自测).md>) — 原文：一个项目达到“可写进简历”的最低交付物是：可运行仓库、架构与数据流图、关键不变量、自动化测试、带环境说明的压测原始结果、一次故障注入记录，以及已知限制。五个候选项目不必同时做完；先把一个项目做到这些证据齐全，再扩展下一项。项目笔记描述的是设计与验收目标，只有仓库和实验能够证明你真正实现了它。
- [01-Project Design Template (项目设计模板)](<../../11-Projects (项目实践)/01-Project Method (项目方法)/01-Project Design Template (项目设计模板).md>) — 能答：项目方案只列组件清单，为什么还不足以开工？
- [02-Testing Benchmark and Evidence (测试压测与证据)](<../../11-Projects (项目实践)/01-Project Method (项目方法)/02-Testing Benchmark and Evidence (测试压测与证据).md>) — 能答：项目声称“压测达到一万 QPS”，最低还需提供什么证据？
- [03-Requirements Architecture and Milestones (需求架构与里程碑)](<../../11-Projects (项目实践)/01-Project Method (项目方法)/03-Requirements Architecture and Milestones (需求架构与里程碑).md>) — 能答：为什么项目里程碑应以可运行纵向切片划分，而非“先写完数据库层”？
- [01-URL Shortener (短链接服务)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/01-URL Shortener (短链接服务).md>) — 能答：短码碰撞时，怎样保证不会把两个长 URL 映射到同一个短码？
- [02-IM and Notification (即时通讯与通知)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/02-IM and Notification (即时通讯与通知).md>) — 能答：用户离线后重连，如何避免漏消息和重复展示？
- [03-Flash Sale Project (秒杀项目)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/03-Flash Sale Project (秒杀项目).md>) — 能答：高并发扣库存时，如何避免超卖并防止重复下单？
- [04-Config Center Project (配置中心项目)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/04-Config Center Project (配置中心项目).md>) — 能答：配置发布后部分客户端更新失败，如何保证可追踪与回滚？
- [05-Secure AI Agent Platform (安全 AI Agent 平台)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/05-Secure AI Agent Platform (安全 AI Agent 平台).md>) — 能答：Agent 工具返回“成功”但审计记录缺失，平台还能证明操作合规吗？
- [01-Resource Lifetime (资源生命周期)](<../../11-Projects (项目实践)/03-Engineering Decision Records (工程决策记录)/01-Resource Lifetime (资源生命周期).md>) — 能答：一次请求跨网络、线程和数据库时，如何画出资源所有权？
- [02-Concurrency Models (并发模型)](<../../11-Projects (项目实践)/03-Engineering Decision Records (工程决策记录)/02-Concurrency Models (并发模型).md>) — 能答：把业务计算直接放事件循环，可能出现什么？何时需要工作队列？
- [03-Error Handling (错误处理)](<../../11-Projects (项目实践)/03-Engineering Decision Records (工程决策记录)/03-Error Handling (错误处理).md>) — 能答：底层超时一路返回到 HTTP 客户端，哪些信息该保留，哪些不该暴露？
- [04-HTTP Service Design (HTTP 服务设计)](<../../11-Projects (项目实践)/03-Engineering Decision Records (工程决策记录)/04-HTTP Service Design (HTTP 服务设计).md>) — 能答：接口返回 200 但业务失败，为什么会让客户端难以可靠处理？
- [05-Observability and Performance (可观测性与性能)](<../../11-Projects (项目实践)/03-Engineering Decision Records (工程决策记录)/05-Observability and Performance (可观测性与性能).md>) — 能答：服务平均延迟下降，为什么仍需检查 p99 和错误率？

## 12 求职与成长

- [03-Project Deep Dive (项目难点表达)](<../../12-Career (求职与成长)/01-Interview Expression (面试表达)/03-Project Deep Dive (项目难点表达).md>) — 能答：项目难点介绍为什么不能只说“使用 Redis 提升性能”？
- [01-Backend Competency Evidence (后端能力证据)](<../../12-Career (求职与成长)/03-Career Execution (求职执行)/01-Backend Competency Evidence (后端能力证据).md>) — 能答：“熟悉高并发”为什么不是充分的能力证据？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：project-delivery -->
