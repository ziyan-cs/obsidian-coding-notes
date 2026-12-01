---
study_stage: reference
review_due:
tags:
  - topic/reliability
  - topic/learning
---

> [!abstract] 主题入口：可靠性
> 导航页，不解释机制。`reliability` 出现在 8 个模块、22 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 可靠性在各模块的位置

## 01 基础能力

- [09-File Systems and Storage (文件系统与存储)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/09-File Systems and Storage (文件系统与存储).md>) — 能答：写入成功后立刻断电，数据一定还在吗？哪些层次需要确认？
- [11-Deadlock Analysis and Recovery (死锁分析与恢复)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/11-Deadlock Analysis and Recovery (死锁分析与恢复).md>) — 能答：两把锁发生死锁，如何证明等待环并避免再次发生？

## 05 Go 后端

- [03-API Lifecycle and Graceful Shutdown (服务生命周期)](<../../05-Go Backend (Go 后端)/03-Web Services (Web 服务)/03-API Lifecycle and Graceful Shutdown (服务生命周期).md>) — 能答：收到关闭信号后，怎样避免新请求进入而旧请求被突然中断？
- [05-Observability and Operations (可观测性与运行)](<../../05-Go Backend (Go 后端)/03-Web Services (Web 服务)/05-Observability and Operations (可观测性与运行).md>) — 能答：请求偶发超时，Go 服务最少应记录哪些可关联信号？

## 06 系统与网络

- [03-System Administration (系统管理)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/03-System Administration (系统管理).md>) — 能答：磁盘空间够但服务仍无法写入，可能还有哪些系统限制？
- [07-Signals and Signal Handling (信号与处理)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/07-Signals and Signal Handling (信号与处理).md>) — 能答：信号处理函数里直接打印日志、加锁并关闭复杂对象，为什么危险？
- [02-TCP Handshake and State Machine (TCP 握手与状态机)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/02-TCP Handshake and State Machine (TCP 握手与状态机).md>) — 能答：连接超时与连接被拒绝分别暗示什么？如何结合状态机排查？
- [03-TCP Reliability Flow and Congestion (TCP 可靠传输与拥塞控制)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/03-TCP Reliability Flow and Congestion (TCP 可靠传输与拥塞控制).md>) — 能答：接收窗口变小与网络拥塞窗口变小，分别是谁在限制发送？
- [06-Graceful Shutdown and Drain (优雅关闭与请求排空)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/06-Graceful Shutdown and Drain (优雅关闭与请求排空).md>) — 能答：优雅关闭为何要先停止接入，再等待旧请求？

## 07 数据系统与分布式

- [08-Logging and Recovery (日志与恢复)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/01-MySQL and SQL (MySQL 与 SQL)/08-Logging and Recovery (日志与恢复).md>) — 能答：redo、undo、binlog 分别支撑什么？只写其中一个能否满足全部需求？
- [02-Redis Persistence and Eviction (Redis 持久化与淘汰)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/02-Cache and Proxy (缓存与代理)/02-Redis Persistence and Eviction (Redis 持久化与淘汰).md>) — 能答：Redis 返回写入成功，断电后数据一定存在吗？
- [02-Kafka Delivery and Idempotency (Kafka 投递与幂等)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/03-Messaging and Streaming (消息与流)/02-Kafka Delivery and Idempotency (Kafka 投递与幂等).md>) — 能答：消费者处理完成后还没提交 offset 就崩溃，会怎样？
- [01-Consistency and CAP (一致性与 CAP)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/04-Distributed Fundamentals (分布式基础)/01-Consistency and CAP (一致性与 CAP).md>) — 能答：出现网络分区时，为什么不能同时承诺所有节点立即可写且读到同一最新值？

## 08 云原生与可靠性

- [00-Cloud Native and Reliability Standard (云原生与可靠性标准与自测)](<../../08-Cloud Native and Reliability (云原生与可靠性)/00-Cloud Native and Reliability Standard (云原生与可靠性标准与自测).md>) — 能答：一个 Pod 长期 Pending 时，如何区分资源、taint/affinity、拓扑和 PVC 绑定问题？
- [03-Configuration Probes and Rollouts (配置、探针与发布)](<../../08-Cloud Native and Reliability (云原生与可靠性)/01-Containers and Kubernetes (容器与 Kubernetes)/03-Configuration Probes and Rollouts (配置、探针与发布).md>) — 能答：把依赖数据库的检查写进 liveness，可能引发什么事故？
- [01-SLO Error Budgets and Alerting (SLO、错误预算与告警)](<../../08-Cloud Native and Reliability (云原生与可靠性)/03-Reliability Engineering (可靠性工程)/01-SLO Error Budgets and Alerting (SLO、错误预算与告警).md>) — 能答：CPU 使用率高是否应该直接触发用户可用性告警？
- [02-Capacity Autoscaling and Cost (容量、自动扩缩与成本)](<../../08-Cloud Native and Reliability (云原生与可靠性)/03-Reliability Engineering (可靠性工程)/02-Capacity Autoscaling and Cost (容量、自动扩缩与成本).md>) — 能答：请求量翻倍后，副本数翻倍是否一定足够？
- [03-Incident Response Chaos and Recovery (事故响应、混沌与恢复)](<../../08-Cloud Native and Reliability (云原生与可靠性)/03-Reliability Engineering (可靠性工程)/03-Incident Response Chaos and Recovery (事故响应、混沌与恢复).md>) — 能答：故障演练怎样证明恢复能力而不是只制造中断？

## 09 安全工程

- [03-Incident Response and Recovery (安全事件响应与恢复)](<../../09-Security Engineering (安全工程)/03-Isolation Detection and Response (隔离、检测与响应)/03-Incident Response and Recovery (安全事件响应与恢复).md>) — 能答：发现凭据泄露后，先修补代码还是先遏制访问？

## 11 项目实践

- [04-Config Center Project (配置中心项目)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/04-Config Center Project (配置中心项目).md>) — 能答：配置发布后部分客户端更新失败，如何保证可追踪与回滚？
- [03-Error Handling (错误处理)](<../../11-Projects (项目实践)/03-Engineering Decision Records (工程决策记录)/03-Error Handling (错误处理).md>) — 能答：底层超时一路返回到 HTTP 客户端，哪些信息该保留，哪些不该暴露？

## 12 求职与成长

- [04-Config Center System Design (配置中心系统设计)](<../../12-Career (求职与成长)/02-System Design (系统设计)/04-Config Center System Design (配置中心系统设计).md>) — 能答：配置中心如何在灰度发布时避免客户端读到不可追踪的混合版本？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：reliability -->
