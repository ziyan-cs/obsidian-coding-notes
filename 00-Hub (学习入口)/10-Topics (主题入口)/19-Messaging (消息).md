---
study_stage: reference
review_due:
tags:
  - topic/messaging
  - topic/learning
---

> [!abstract] 主题入口：消息
> 导航页，不解释机制。`messaging` 出现在 4 个模块、6 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 消息在各模块的位置

## 05 Go 后端

- [03-Messaging and Idempotency (消息与幂等)](<../../05-Go Backend (Go 后端)/04-Data Integration (数据集成)/03-Messaging and Idempotency (消息与幂等).md>) — 能答：消息消费者处理成功后确认前崩溃，重投时怎样避免重复副作用？

## 07 数据系统与分布式

- [01-Message Queues (消息队列)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/03-Messaging and Streaming (消息与流)/01-Message Queues (消息队列).md>) — 能答：引入消息队列后，原同步调用的哪些问题没有消失？
- [02-Kafka Delivery and Idempotency (Kafka 投递与幂等)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/03-Messaging and Streaming (消息与流)/02-Kafka Delivery and Idempotency (Kafka 投递与幂等).md>) — 能答：消费者处理完成后还没提交 offset 就崩溃，会怎样？
- [03-RabbitMQ and Kafka Selection (RabbitMQ 与 Kafka 选型)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/03-Messaging and Streaming (消息与流)/03-RabbitMQ and Kafka Selection (RabbitMQ 与 Kafka 选型).md>) — 能答：业务需要复杂路由与单条任务确认，和需要高吞吐可回放日志，选型重点有何不同？

## 11 项目实践

- [02-IM and Notification (即时通讯与通知)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/02-IM and Notification (即时通讯与通知).md>) — 能答：用户离线后重连，如何避免漏消息和重复展示？

## 12 求职与成长

- [02-IM System (即时通信系统)](<../../12-Career (求职与成长)/02-System Design (系统设计)/02-IM System (即时通信系统).md>) — 能答：IM 系统要求“消息有序”，先要澄清什么范围？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：messaging -->
