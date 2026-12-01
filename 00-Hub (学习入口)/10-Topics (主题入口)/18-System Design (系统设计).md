---
study_stage: reference
review_due:
tags:
  - topic/system-design
  - topic/learning
---

> [!abstract] 主题入口：系统设计
> 导航页，不解释机制。`system-design` 出现在 4 个模块、10 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 系统设计在各模块的位置

## 06 系统与网络

- [07-Backend Architecture Patterns (后端架构模式)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/07-Backend Architecture Patterns (后端架构模式).md>) — 能答：把所有逻辑拆成微服务是否一定更清晰？

## 07 数据系统与分布式

- [03-RabbitMQ and Kafka Selection (RabbitMQ 与 Kafka 选型)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/03-Messaging and Streaming (消息与流)/03-RabbitMQ and Kafka Selection (RabbitMQ 与 Kafka 选型).md>) — 能答：业务需要复杂路由与单条任务确认，和需要高吞吐可回放日志，选型重点有何不同？

## 11 项目实践

- [01-Project Design Template (项目设计模板)](<../../11-Projects (项目实践)/01-Project Method (项目方法)/01-Project Design Template (项目设计模板).md>) — 能答：项目方案只列组件清单，为什么还不足以开工？
- [03-Requirements Architecture and Milestones (需求架构与里程碑)](<../../11-Projects (项目实践)/01-Project Method (项目方法)/03-Requirements Architecture and Milestones (需求架构与里程碑).md>) — 能答：为什么项目里程碑应以可运行纵向切片划分，而非“先写完数据库层”？

## 12 求职与成长

- [00-Career Standard (求职能力标准与自测)](<../../12-Career (求职与成长)/00-Career Standard (求职能力标准与自测).md>) — 能答：随机抽一篇主线笔记，你能否在 30 秒和 3 分钟两种时长内分别讲清？
- [01-URL Shortener (短链接系统)](<../../12-Career (求职与成长)/02-System Design (系统设计)/01-URL Shortener (短链接系统).md>) — 能答：短链接系统容量估算应从哪些量开始，而不是直接选数据库？
- [02-IM System (即时通信系统)](<../../12-Career (求职与成长)/02-System Design (系统设计)/02-IM System (即时通信系统).md>) — 能答：IM 系统要求“消息有序”，先要澄清什么范围？
- [03-Flash Sale System Design (秒杀系统设计)](<../../12-Career (求职与成长)/02-System Design (系统设计)/03-Flash Sale System Design (秒杀系统设计).md>) — 能答：秒杀系统为什么先做限流和库存不变量，再谈消息队列？
- [04-Config Center System Design (配置中心系统设计)](<../../12-Career (求职与成长)/02-System Design (系统设计)/04-Config Center System Design (配置中心系统设计).md>) — 能答：配置中心如何在灰度发布时避免客户端读到不可追踪的混合版本？
- [05-API Gateway (API 网关)](<../../12-Career (求职与成长)/02-System Design (系统设计)/05-API Gateway (API 网关).md>) — 能答：网关鉴权通过后，下游服务还需做授权吗？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：system-design -->
