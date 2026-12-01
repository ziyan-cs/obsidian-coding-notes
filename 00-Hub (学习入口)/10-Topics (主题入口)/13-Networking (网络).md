---
study_stage: reference
review_due:
tags:
  - topic/networking
  - topic/learning
---

> [!abstract] 主题入口：网络
> 导航页，不解释机制。`networking` 出现在 5 个模块、22 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 网络在各模块的位置

## 06 系统与网络

- [00-Systems and Networking Standard (系统与网络标准与自测)](<../../06-Systems and Networking (系统与网络)/00-Systems and Networking Standard (系统与网络标准与自测).md>) — 能答：epoll 返回“就绪”意味着什么，为什么仍需处理短读写和 `EAGAIN`？
- [08-IO Models and Multiplexing (IO 模型与多路复用)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/08-IO Models and Multiplexing (IO 模型与多路复用).md>) — 能答：非阻塞 I/O 是否等于异步 I/O？epoll 告知可读后还需做什么？
- [09-epoll API and Trigger Modes (epoll API 与触发模式)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/09-epoll API and Trigger Modes (epoll API 与触发模式).md>) — 能答：ET 模式只读一次就返回事件循环，为什么可能漏掉后续数据？
- [10-epoll Internals (epoll 内部实现)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/10-epoll Internals (epoll 内部实现).md>) — 能答：为什么不能简单说 epoll 的所有操作都是 O(1)？
- [01-TCP and IP Fundamentals (TCP 与 IP 基础)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/01-TCP and IP Fundamentals (TCP 与 IP 基础).md>) — 能答：客户端知道域名和端口后，数据如何到达目标进程？
- [02-TCP Handshake and State Machine (TCP 握手与状态机)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/02-TCP Handshake and State Machine (TCP 握手与状态机).md>) — 能答：连接超时与连接被拒绝分别暗示什么？如何结合状态机排查？
- [03-TCP Reliability Flow and Congestion (TCP 可靠传输与拥塞控制)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/03-TCP Reliability Flow and Congestion (TCP 可靠传输与拥塞控制).md>) — 能答：接收窗口变小与网络拥塞窗口变小，分别是谁在限制发送？
- [04-TCP Stream Framing (TCP 流式分帧)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/04-TCP Stream Framing (TCP 流式分帧).md>) — 能答：一次 recv 恰好读到一条消息，为什么仍不能依赖这一行为？
- [05-UDP (UDP)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/05-UDP (UDP).md>) — 能答：UDP 保留消息边界，是否就能保证消息不丢、不乱序？
- [06-HTTP Protocol (HTTP 协议)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/06-HTTP Protocol (HTTP 协议).md>) — 能答：客户端收到 200 后仍无法解析响应，可能违反了哪些消息契约？
- [07-TLS and HTTPS (TLS 与 HTTPS)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/07-TLS and HTTPS (TLS 与 HTTPS).md>) — 能答：HTTPS 连接加密成功，能否说明连接到的就是预期服务？
- [08-HTTP 2 (HTTP 2)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/08-HTTP 2 (HTTP 2).md>) — 能答：HTTP/2 多路复用消除了所有队头阻塞吗？
- [09-gRPC and Protobuf (gRPC 与 Protobuf)](<../../06-Systems and Networking (系统与网络)/02-Network Protocols (网络协议)/09-gRPC and Protobuf (gRPC 与 Protobuf).md>) — 能答：RPC 超时后客户端不知道服务端是否执行，如何设计重试？
- [01-Sockets and Event Loop (Socket 与事件循环)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/01-Sockets and Event Loop (Socket 与事件循环).md>) — 能答：非阻塞 socket 写入只成功一部分时，事件循环应如何处理？
- [02-Reactor Architecture (Reactor 架构)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/02-Reactor Architecture (Reactor 架构).md>) — 能答：Reactor 为什么通常把 I/O 事件分发与业务计算分开？
- [03-Timers (定时器)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/03-Timers (定时器).md>) — 能答：取消定时器后回调仍执行，可能是什么竞态？
- [04-Connections Buffers and Framing (连接缓冲与分帧)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/04-Connections Buffers and Framing (连接缓冲与分帧).md>) — 能答：慢客户端导致输出缓冲持续增长，服务器应如何保护自己？
- [05-Benchmarking (压测)](<../../06-Systems and Networking (系统与网络)/03-Server Networking (服务器网络编程)/05-Benchmarking (压测).md>) — 能答：压测报告只有 QPS，为什么无法判断服务是否满足目标？

## 07 数据系统与分布式

- [05-Nginx Proxy and Load Balancing (Nginx 代理与负载均衡)](<../../07-Data Systems and Distributed Computing (数据系统与分布式)/02-Cache and Proxy (缓存与代理)/05-Nginx Proxy and Load Balancing (Nginx 代理与负载均衡).md>) — 能答：代理返回 502 与应用返回 500，排查路径有何不同？

## 08 云原生与可靠性

- [02-Kubernetes Workloads and Networking (Kubernetes 工作负载与网络)](<../../08-Cloud Native and Reliability (云原生与可靠性)/01-Containers and Kubernetes (容器与 Kubernetes)/02-Kubernetes Workloads and Networking (Kubernetes 工作负载与网络).md>) — 能答：Pod 正常运行但 Service 无法访问，排查顺序是什么？

## 11 项目实践

- [02-IM and Notification (即时通讯与通知)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/02-IM and Notification (即时通讯与通知).md>) — 能答：用户离线后重连，如何避免漏消息和重复展示？

## 12 求职与成长

- [02-IM System (即时通信系统)](<../../12-Career (求职与成长)/02-System Design (系统设计)/02-IM System (即时通信系统).md>) — 能答：IM 系统要求“消息有序”，先要澄清什么范围？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：networking -->
