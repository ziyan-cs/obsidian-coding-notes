---
study_stage: reference
review_due:
tags:
  - topic/security
  - topic/learning
---

> [!abstract] 主题入口：安全
> 导航页，不解释机制。`security` 出现在 8 个模块、22 篇笔记里；条目提示摘自对应笔记；题目和交付说明以原文为准。

# 安全在各模块的位置

## 02 工程基础

- [03-Package Management and Reproducible Builds (包管理与可复现构建)](<../../02-Engineering Fundamentals (工程基础)/02-Build and Dependencies (构建与依赖)/03-Package Management and Reproducible Builds (包管理与可复现构建).md>) — 能答：锁定版本号后为何仍可能无法重现构建？
- [03-Memory Safety and Dynamic Analysis (内存安全与动态分析)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/03-Memory Safety and Dynamic Analysis (内存安全与动态分析).md>) — 能答：ASan 未报错能否证明代码没有数据竞争？
- [06-Security Detection and Incident Evidence (安全检测与事件证据)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/06-Security Detection and Incident Evidence (安全检测与事件证据).md>) — 能答：一条安全告警命中后，怎样证明是攻击而非误报？

## 05 Go 后端

- [02-Routing Validation and Errors (路由校验与错误)](<../../05-Go Backend (Go 后端)/03-Web Services (Web 服务)/02-Routing Validation and Errors (路由校验与错误).md>) — 能答：资源不存在、输入无效和内部故障为何不能都返回 500？

## 06 系统与网络

- [02-Files Permissions and Environment (文件权限与环境)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/02-Files Permissions and Environment (文件权限与环境).md>) — 能答：程序在终端能访问文件，作为服务启动却失败，先核对什么？
- [07-TLS and HTTPS (TLS 与 HTTPS)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/07-TLS and HTTPS (TLS 与 HTTPS).md>) — 能答：HTTPS 连接加密成功，能否说明连接到的就是预期服务？

## 08 云原生与可靠性

- [03-Policy Configuration and Environments (策略、配置与多环境)](<../../08-Cloud Native and Reliability (云原生与可靠性)/02-Platform Engineering (平台工程)/03-Policy Configuration and Environments (策略、配置与多环境).md>) — 能答：多环境配置如何避免“测试通过、生产失败”？

## 09 安全工程

- [00-Security Engineering Standard (安全工程标准与自测)](<../../09-Security Engineering (安全工程)/00-Security Engineering Standard (安全工程标准与自测).md>) — 原文：完成本专题后，至少留下一份可复核的工程证据包：为自己的后端项目画一页数据流与信任边界，选出三条高风险路径（例如登录、订单读取、文件/URL 处理），逐条写明资产、滥用方式、服务端控制、负向测试和日志事件。再模拟一次凭据泄漏，记录撤销、轮换、影响面查询和恢复验证的步骤。没有项目可用时，用本地虚构数据和隔离环境演练；不要对非授权系统测试。
- [01-Threat Modeling Authentication and Sessions (威胁建模、认证与会话)](<../../09-Security Engineering (安全工程)/01-Application Security (应用安全)/01-Threat Modeling Authentication and Sessions (威胁建模、认证与会话).md>) — 能答：用户已登录，为什么仍不能访问任意订单？
- [02-Authorization and API Security (授权与 API 安全)](<../../09-Security Engineering (安全工程)/01-Application Security (应用安全)/02-Authorization and API Security (授权与 API 安全).md>) — 能答：接口只在前端隐藏“删除”按钮，为什么仍可能越权？
- [03-Secure Coding and Memory Safety (安全编码与内存安全)](<../../09-Security Engineering (安全工程)/01-Application Security (应用安全)/03-Secure Coding and Memory Safety (安全编码与内存安全).md>) — 能答：输入经过 JSON 解析，为什么仍不能直接拼入 SQL 或命令？
- [04-Security Requirements and Verification (安全需求与验证)](<../../09-Security Engineering (安全工程)/01-Application Security (应用安全)/04-Security Requirements and Verification (安全需求与验证).md>) — 能答：“系统要安全”为什么不能直接成为验收项？
- [01-Secrets Cryptography and Supply Chain (密钥、密码学与供应链)](<../../09-Security Engineering (安全工程)/02-Identity Cloud and Supply Chain (身份、云与供应链)/01-Secrets Cryptography and Supply Chain (密钥、密码学与供应链).md>) — 能答：把 API key 加密后提交进仓库，是否就安全了？
- [02-Cloud Identity and Container Security (云身份与容器安全)](<../../09-Security Engineering (安全工程)/02-Identity Cloud and Supply Chain (身份、云与供应链)/02-Cloud Identity and Container Security (云身份与容器安全).md>) — 能答：容器镜像没有漏洞报告，是否就能授予管理员权限？
- [03-Security Testing and Vulnerability Management (安全测试与漏洞管理)](<../../09-Security Engineering (安全工程)/02-Identity Cloud and Supply Chain (身份、云与供应链)/03-Security Testing and Vulnerability Management (安全测试与漏洞管理).md>) — 能答：扫描器发现高危依赖后，能否直接按 CVSS 排序修复？
- [01-Sandboxing and Untrusted Execution (沙箱与不可信执行)](<../../09-Security Engineering (安全工程)/03-Isolation Detection and Response (隔离、检测与响应)/01-Sandboxing and Untrusted Execution (沙箱与不可信执行).md>) — 能答：在容器里执行不可信代码，为什么仍需要额外限制？
- [02-Security Logging and Detection (安全日志与检测)](<../../09-Security Engineering (安全工程)/03-Isolation Detection and Response (隔离、检测与响应)/02-Security Logging and Detection (安全日志与检测).md>) — 能答：记录所有请求体是否能提高安全检测能力？
- [03-Incident Response and Recovery (安全事件响应与恢复)](<../../09-Security Engineering (安全工程)/03-Isolation Detection and Response (隔离、检测与响应)/03-Incident Response and Recovery (安全事件响应与恢复).md>) — 能答：发现凭据泄露后，先修补代码还是先遏制访问？

## 10 AI 系统工程

- [03-Agent Workflow Evaluation and Safety (Agent 工作流、评估与安全)](<../../10-AI Systems Engineering (AI 系统工程)/02-LLM Applications and Agents (大模型应用与智能体)/03-Agent Workflow Evaluation and Safety (Agent 工作流、评估与安全).md>) — 能答：工具调用通过 schema 校验，却试图访问其他租户的工单，在哪一层拦截？
- [03-AI Observability Cost and Security (AI 可观测性、成本与安全)](<../../10-AI Systems Engineering (AI 系统工程)/03-AI Infrastructure (AI 基础设施)/03-AI Observability Cost and Security (AI 可观测性、成本与安全).md>) — 能答：AI 请求成功返回，为何仍可能是产品失败？

## 11 项目实践

- [05-Secure AI Agent Platform (安全 AI Agent 平台)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/05-Secure AI Agent Platform (安全 AI Agent 平台).md>) — 能答：Agent 工具返回“成功”但审计记录缺失，平台还能证明操作合规吗？

## 12 求职与成长

- [05-API Gateway (API 网关)](<../../12-Career (求职与成长)/02-System Design (系统设计)/05-API Gateway (API 网关).md>) — 能答：网关鉴权通过后，下游服务还需做授权吗？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：security -->
