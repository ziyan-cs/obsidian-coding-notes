---
study_stage: reference
review_due:
tags:
  - topic/error-handling
  - topic/learning
---

> [!abstract] 主题入口：错误处理
> 导航页，不解释机制。`error-handling` 出现在 5 个模块、7 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 错误处理在各模块的位置

## 03 C++ 后端

- [03-Exceptions and Debugging (异常与调试)](<../../03-C++ Backend (C++ 后端)/06-Engineering Practice (工程实践)/03-Exceptions and Debugging (异常与调试).md>) — 能答：构造函数中途抛异常，哪些对象会析构？如何定位资源泄漏？

## 04 Python 工程

- [08-Exceptions Context Managers and Typing (异常、上下文与类型)](<../../04-Python Engineering (Python 工程)/01-Python Foundations (Python 基础)/08-Exceptions Context Managers and Typing (异常、上下文与类型).md>) — 能答：with 块内抛异常，资源一定会释放吗？类型标注能阻止运行时错误吗？

## 05 Go 后端

- [05-Errors Panic Defer and Resource Safety (错误、panic、defer 与资源安全)](<../../05-Go Backend (Go 后端)/01-Go Foundations (Go 基础)/05-Errors Panic Defer and Resource Safety (错误、panic、defer 与资源安全).md>) — 能答：一次数据库调用失败后，错误该在哪里包装，defer 何时执行？
- [02-Context Cancellation and Errors (取消传播与错误)](<../../05-Go Backend (Go 后端)/02-Concurrency and Runtime (并发与运行时)/02-Context Cancellation and Errors (取消传播与错误).md>) — 能答：HTTP 请求取消后，下游查询仍继续运行，最常见的缺口是什么？
- [02-Routing Validation and Errors (路由校验与错误)](<../../05-Go Backend (Go 后端)/03-Web Services (Web 服务)/02-Routing Validation and Errors (路由校验与错误).md>) — 能答：资源不存在、输入无效和内部故障为何不能都返回 500？

## 11 项目实践

- [03-Error Handling (错误处理)](<../../11-Projects (项目实践)/03-Engineering Decision Records (工程决策记录)/03-Error Handling (错误处理).md>) — 能答：底层超时一路返回到 HTTP 客户端，哪些信息该保留，哪些不该暴露？

## 12 求职与成长

- [05-API Gateway (API 网关)](<../../12-Career (求职与成长)/02-System Design (系统设计)/05-API Gateway (API 网关).md>) — 能答：网关鉴权通过后，下游服务还需做授权吗？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：error-handling -->
