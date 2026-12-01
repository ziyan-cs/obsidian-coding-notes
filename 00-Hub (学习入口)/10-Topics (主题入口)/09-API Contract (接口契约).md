---
study_stage: reference
review_due:
tags:
  - topic/api
  - topic/learning
---

> [!abstract] 主题入口：接口契约
> 导航页，不解释机制。`api` 出现在 7 个模块、18 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 接口契约在各模块的位置

## 04 Python 工程

- [01-HTTP Automation and API Checks (HTTP自动化与接口检查)](<../../04-Python Engineering (Python 工程)/03-Backend Assistance (后端辅助)/01-HTTP Automation and API Checks (HTTP自动化与接口检查).md>) — 能答：自动重试一个 POST 请求可能造成什么问题？

## 05 Go 后端

- [00-Go Backend Standard (Go 后端标准与自测)](<../../05-Go Backend (Go 后端)/00-Go Backend Standard (Go 后端标准与自测).md>) — 能答：一个 channel 由谁关闭，为什么接收方通常不应关闭它？
- [01-HTTP JSON and Middleware (HTTP JSON与中间件)](<../../05-Go Backend (Go 后端)/03-Web Services (Web 服务)/01-HTTP JSON and Middleware (HTTP JSON与中间件).md>) — 能答：一个 Go handler 解码 JSON 后直接写数据库，最少还缺哪些边界？
- [02-Routing Validation and Errors (路由校验与错误)](<../../05-Go Backend (Go 后端)/03-Web Services (Web 服务)/02-Routing Validation and Errors (路由校验与错误).md>) — 能答：资源不存在、输入无效和内部故障为何不能都返回 500？
- [03-API Lifecycle and Graceful Shutdown (服务生命周期)](<../../05-Go Backend (Go 后端)/03-Web Services (Web 服务)/03-API Lifecycle and Graceful Shutdown (服务生命周期).md>) — 能答：收到关闭信号后，怎样避免新请求进入而旧请求被突然中断？
- [04-Testing and Quality (测试与质量)](<../../05-Go Backend (Go 后端)/03-Web Services (Web 服务)/04-Testing and Quality (测试与质量).md>) — 能答：Go 的 `-race` 没报错，是否证明服务没有并发问题？
- [06-RPC Protobuf and API Evolution (RPC、Protobuf 与接口演进)](<../../05-Go Backend (Go 后端)/03-Web Services (Web 服务)/06-RPC Protobuf and API Evolution (RPC、Protobuf 与接口演进).md>) — 能答：Protobuf 新增字段为何通常比复用旧字段号安全？
- [01-Go Service Practice Workflow (Go 服务实践流程)](<../../05-Go Backend (Go 后端)/05-Go Practice (Go 实践)/01-Go Service Practice Workflow (Go 服务实践流程).md>) — 能答：Go 服务从入口到依赖关闭，应先定义哪些契约？

## 06 系统与网络

- [06-HTTP Protocol (HTTP 协议)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/06-HTTP Protocol (HTTP 协议).md>) — 能答：客户端收到 200 后仍无法解析响应，可能违反了哪些消息契约？
- [09-gRPC and Protobuf (gRPC 与 Protobuf)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/09-gRPC and Protobuf (gRPC 与 Protobuf).md>) — 能答：RPC 超时后客户端不知道服务端是否执行，如何设计重试？
- [07-Backend Architecture Patterns (后端架构模式)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/07-Backend Architecture Patterns (后端架构模式).md>) — 能答：把所有逻辑拆成微服务是否一定更清晰？

## 09 安全工程

- [01-Threat Modeling Authentication and Sessions (威胁建模、认证与会话)](<../../09-Security Engineering (安全工程)/01-Application Security (应用安全)/01-Threat Modeling Authentication and Sessions (威胁建模、认证与会话).md>) — 能答：用户已登录，为什么仍不能访问任意订单？
- [02-Authorization and API Security (授权与 API 安全)](<../../09-Security Engineering (安全工程)/01-Application Security (应用安全)/02-Authorization and API Security (授权与 API 安全).md>) — 能答：接口只在前端隐藏“删除”按钮，为什么仍可能越权？

## 10 AI 系统工程

- [03-Model APIs and Structured Outputs (模型 API 与结构化输出)](<../../10-AI Systems Engineering (AI 系统工程)/01-AI Foundations (AI 基础)/03-Model APIs and Structured Outputs (模型 API 与结构化输出).md>) — 能答：模型返回合法 JSON，是否就能直接执行其中的操作？
- [01-Prompt Context and Tool Calling (提示、上下文与工具调用)](<../../10-AI Systems Engineering (AI 系统工程)/02-LLM Applications and Agents (大模型应用与智能体)/01-Prompt Context and Tool Calling (提示、上下文与工具调用).md>) — 能答：工具 schema 已限制参数类型，为什么还要做运行时授权？

## 11 项目实践

- [01-URL Shortener (短链接服务)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/01-URL Shortener (短链接服务).md>) — 能答：短码碰撞时，怎样保证不会把两个长 URL 映射到同一个短码？
- [04-HTTP Service Design (HTTP 服务设计)](<../../11-Projects (项目实践)/03-Engineering Decision Records (工程决策记录)/04-HTTP Service Design (HTTP 服务设计).md>) — 能答：接口返回 200 但业务失败，为什么会让客户端难以可靠处理？

## 12 求职与成长

- [05-API Gateway (API 网关)](<../../12-Career (求职与成长)/02-System Design (系统设计)/05-API Gateway (API 网关).md>) — 能答：网关鉴权通过后，下游服务还需做授权吗？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：api -->
