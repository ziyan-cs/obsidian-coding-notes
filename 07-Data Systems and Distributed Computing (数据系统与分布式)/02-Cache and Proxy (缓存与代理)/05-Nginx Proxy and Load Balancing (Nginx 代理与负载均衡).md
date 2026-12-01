---
study_stage: backlog
review_due:
tags: [topic/networking, topic/performance]
---

> [!abstract] 本篇要点
> Nginx 在客户端与上游之间完成反向代理、连接复用、负载均衡和流量治理。配置时要明确超时、缓冲、重试和真实源地址边界，错误重试不能破坏非幂等请求。

# Nginx Architecture (Nginx 架构)

**本节要点：** Nginx Master-Worker 架构、惊群处理、热加载、事件驱动模型

## Nginx 进程模型

```text
	              ┌───────────────────────────────────────┐
	              │  Master Process                       │
	              │  (root)                               │
	              │  Read config → fork Workers           │
	              │                                       │
	              │  Responsibilities:                    │
	              │  - Hot reload configuration (reload)  │
	              │  - Smooth binary upgrade (upgrade)    │
	              |  - Restart crashed workers            │
	              └──────────────────┬────────────────────┘
                                     │ fork
                 ┌───────────────────┼─────────────────────┐
                 ▼                   ▼                     ▼
    ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐
    │  Worker 1         │  │  Worker 2         │  │  Worker 3         │
    │  (nobody user)    │  │  (nobody user)    │  │  (nobody user)    │
    │  epoll event loop │  │  epoll event loop │  │  epoll event loop │
    └──────┬────────────┘  └─────────┬─────────┘  └────────┬──────────┘
           │                         │                     │
           ├─────────────────────────┼─────────────────────┤
         [ Shared Memory / Cache (shared across all workers) ]
           │                         │                     │
           │                         │                     │
    ┌──────┴─────────────────────────┴─────────────────────┴──────────┐
    │  Client requests ──→ accept competition across all workers      │
    └─────────────────────────────────────────────────────────────────┘
```

### 各进程职责

| 进程 | 职责 | 权限 |
|------|------|------|
| **Master** | 读取配置、管理 worker 生命周期、热加载 | root |
| **Worker** | 处理客户端请求、反向代理、负载均衡 | nobody |
| **Cache Loader** | 启动时加载缓存元数据到共享内存 | nobody |
| **Cache Manager** | 管理缓存过期和清理 | nobody |

## 为什么 Nginx 性能好

### 1. 事件驱动 + 非阻塞

Nginx 事件循环（与 Redis 类似），每个 worker 独立的事件循环，使用 epoll（Linux）收集就绪事件：

```c
for (;;) {
    events = epoll_wait(epfd, ready_events, max_events, timeout);
    for (i = 0; i < events; i++) {
        process_event(ready_events[i]);  // 读、解析、处理、写回
    }
}
```

### 2. Worker 进程数量

```nginx
worker_processes auto;  # 按环境检测处理器数量；结合容器配额和负载验证
```

### 3. 无阻塞调用

```
- 文件读取可能阻塞；aio/sendfile 等取决于配置、平台和文件系统
- 上游连接 → epoll 事件驱动
- 日志写入可能阻塞；缓冲并不保证异步磁盘 I/O
```

## 惊群问题（Thundering Herd）

多进程同时 accept 同一个 socket，内核唤醒所有等待的 worker，但只有一个能成功。

**Nginx 解决方案：accept_mutex 锁**

```nginx
accept_mutex on;             # 可选；现代版本默认 off，依环境选择
accept_mutex_delay 500ms;    # 拿锁失败后等待时间
```

**EPOLLEXCLUSIVE（Linux 4.5+）：** 内核提供的减少惊群机制；不应据此保证严格只唤醒一个等待者。

## 热加载（Hot Reload）

```bash
nginx -s reload
```

## 架构对比

| 特性 | Nginx | Apache |
|------|-------|--------|
| 进程模型 | Master + Worker (event-driven) | Prefork / Worker / Event |
| 并发处理 | epoll 事件驱动 | 进程/线程 per 连接 |
| 静态文件 | 高效（异步 I/O + sendfile） | 中 |
| 内存占用 | 低 | 高 |
| 配置灵活性 | 中 | 高（.htaccess） |

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | worker 数量设置 | `auto` 可作为起点，按 CPU、阻塞负载和实测调整 |
> | 惊群问题 | 受内核、监听 socket 与 `accept_mutex`/`EPOLLEXCLUSIVE`/`reuseport` 配置影响 |
> | 热加载原理 | 旧进程优雅退出，新进程逐步接管 |
> | sendfile 优化 | 文件数据不必先拷入 Nginx 用户态缓冲区；仍有内核与设备路径开销 |
> | 一个 worker 能处理多少连接 | 受 `worker_connections`、fd 限额、上游连接、内存和超时策略限制 |
>

> [!tip]- **工程要点**
> `worker_connections` 限制单 worker 可打开的连接数，反向代理通常同时占用客户端与上游连接；不能把配置值直接乘 worker 数当成可承受客户端数。还应核查进程 fd 限额、上游容量及真实负载。

>
>

# Reverse Proxy and Load Balancing (反向代理与负载均衡)

**本节要点：** 反向代理配置、负载均衡策略、location 匹配规则、动静分离、HTTPS 配置

## 反向代理配置

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://backend_server;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 60s;
        proxy_read_timeout 60s;
        proxy_send_timeout 60s;
    }
}
```

## 负载均衡策略

```nginx
upstream backend_server {
    # 1. 轮询（默认）
    server 192.168.1.1:8080;
    server 192.168.1.2:8080;

    # 2. 权重
    server 192.168.1.1:8080 weight=3;
    server 192.168.1.2:8080 weight=1;

    # 3. IP 哈希（尽力保持会话）
    ip_hash;

    # 4. 最少连接
    least_conn;
}
```

| 策略 | 说明 | 适用场景 |
|------|------|---------|
| 轮询（RR） | 默认，按顺序分发 | 无状态服务 |
| 加权轮询 | 指定权重比 | 后端性能不同 |
| IP Hash | 同一 IP 通常映射到同一后端；节点变化或故障可能改变 | 需要 session 保持 |
| Least Connections | 选连接数最少的 | 请求处理时间不均 |

## location 匹配规则

```
优先级从高到低：
1. 精确匹配（=）：location = /login
2. 前缀匹配（^~）：location ^~ /static/
3. 正则匹配（~ 大小写敏感，~* 不敏感）
4. 普通前缀匹配：location /api/
5. 默认 /：兜底

匹配规则：
- 先检查普通前缀匹配，记录最长匹配
- 如果有 ^~，直接使用该匹配
- 否则检查正则匹配（按配置顺序），第一个匹配的正则生效
- 如果没正则匹配，使用最长前缀匹配
```

## 动静分离

```nginx
server {
    # 静态资源 → Nginx 直接返回
    location ~* \.(css|js|jpg|png|gif|ico|svg)$ {
        root /var/www/static;
        expires 30d;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # 动态请求 → 代理到后端
    location /api/ {
        proxy_pass http://backend_servers;
    }

    # SPA 入口
    location / {
        root /var/www/dist;
        index index.html;
        try_files $uri $uri/ /index.html;
    }
}
```

## HTTPS 配置

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate     /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
}
server {
    listen 80;
    server_name example.com;
    return 301 https://$server_name$request_uri;
}
```

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | location 匹配顺序 | 精确 > ^~ 前缀 > 正则 > 普通前缀 > / |
> | proxy_pass 有无斜杠的区别 | 有斜杠去掉匹配路径，无斜杠全路径传递 |
> | upstream 健康检查 | 被动失败计数依 proxy_next_upstream 等配置；不是主动健康检查 |
> | 反向代理 vs 正向代理 | 正向代理代理客户端，反向代理代理服务端 |
> | X-Forwarded-For | 转发地址链；只有信任代理边界后才能识别客户端地址 |
>

> [!tip]- **工程要点**
> 动静分离可显著提升性能。HTTPS 建议 Let's Encrypt 自动续期。调试用 `nginx -T` 查看合并配置。

>
>

# Nginx and Application Server (Nginx 与应用服务器)

**本节要点：** Nginx 与自写 Web Server 的职责边界、为什么用 Nginx 做反向代理、部署架构

## 为什么用 Nginx + 自写 Server

纯自写 Web Server（Go/Java/C++）也可以处理 HTTP，但生产环境通常在前面放一层 Nginx。

### 各自职责

```
客户端 → Nginx（基础设施）→ 自写 Server（业务逻辑）
```

| 功能         | Nginx           | 自写 Server |
| ---------- | --------------- | --------- |
| TLS/SSL 终止 | ✓（OpenSSL 优化）   | 卸载到 Nginx |
| 静态文件       | ✓（sendfile 零拷贝） | 不处理       |
| 负载均衡       | ✓（多种策略）         | 不处理       |
| 限流/限速      | ✓（limit_req）    | 不处理       |
| 访问控制       | ✓（IP 黑名单）       | 不处理       |
| 业务逻辑       | ✗               | ✓         |
| 认证/鉴权      | Basic Auth、auth_request 等，取决于模块与配置 | ✓ |
| 数据库操作      | ✗               | ✓         |

## Nginx 的优势

### 高并发连接管理

```
Nginx：单一进程处理数万并发（epoll 事件驱动）
自写 Server：开销取决于事件模型、实现和负载，不能一概而论
```

### 安全隔离

```
Nginx 做限流、IP 黑名单、过滤恶意请求
→ 仍需网络隔离禁止绕过代理；代理自身过载时服务仍可能不可用
```

## 常见部署架构

### 单层
```
Nginx → App Server → Database
```

### 多层（高并发）
```
负载均衡器（LVS）
    ↓
Nginx 集群（限流 + SSL + 静态）
    ↓
App Server 集群（业务）
    ↓
Redis → MySQL
```

### 微服务
```
Nginx（路由）
 ├── /api/user → User Service
 ├── /api/order → Order Service
 └── /static → 直接返回
```

## 什么时候不需要 Nginx

- 纯内网微服务（gRPC 直连）
- 已有合适 TCP/UDP 代理或不需要代理的服务（Nginx stream 也支持 TCP/UDP）
- 简单单体服务（开发/测试环境）

> [!example]- 题型索引
> | 题型 | 要点 |
> |------|------|
> | 为什么用 Nginx 而不是全用自写 Server | Nginx 处理静态/TLS/限流/负载均衡更擅长 |
> | 自写 Server 的优势 | 完全掌控业务逻辑 |
> | 什么时候不需要 Nginx | 已有网关或不需要代理的内网服务 |
> | sendfile 路径 | 避免文件数据先经过用户态；是否采用页缓存、DMA 和额外复制依赖内核、文件系统和设备 |
> | Nginx + 自写 Server 是职责分离 | 各司其职，不互相替代 |
>

> [!tip]- **工程要点**
> 反向代理可以承担 TLS、路由、静态文件与流量治理，但不是每个 Go/C++ 服务都必须部署 Nginx。已有网关、Ingress、云负载均衡或直接暴露服务时，应比较功能、额外跳数、运维与故障域。

>


# 配置推演：路径、信任与失败

前述 upstream 块把多种互斥的均衡策略和重复 server 写在一起，**只用于列举，不能直接作为配置**；每个 upstream 只选一种策略。对于前缀 `location /api/`，`proxy_pass http://backend;` 通常保留 `/api/items`，而 `proxy_pass http://backend/;` 通常转为 `/items`；正则 location、变量和 rewrite 有不同规则。

`proxy_read_timeout` 限制相邻上游读操作之间的空闲时间，不是整个请求截止时间。被动健康检查只在请求失败时累计，不等于主动探测；单上游等情况还有特殊行为。连接失败、超时和 500 是否重试取决于 `proxy_next_upstream`、请求发送阶段及方法；非幂等写入可能已经生效，必须结合业务幂等键。

公网入口不能无条件信任客户端提交的 `X-Forwarded-For`：限定可信代理地址并配置 realip，或在最外层覆盖不可信头；上游只接受来自可信代理的连接。`limit_req` 的 key 和共享 zone 决定限流范围，不能把它当作业务配额或全局分布式限流。前文 root/nobody、worker 数和缓存共享均为示意，不是固定部署事实。

# 考察题目

## 1. 动手题

配置代理到两个上游，分别让一个上游返回 500、拒绝连接和超时，观察代理状态码与日志。

> [!note]- 验收要点
> 区分应用 500、连接失败与超时；路由、健康检查与重试策略有记录。

## 2. 机制追问

代理返回 502 与应用返回 500，排查路径有何不同？

> [!note]- 参考答案
> 502 多指上游连接或响应协议失败，查代理与上游连接日志；500 是应用明确返回的服务器错误，查应用请求日志。还需核对超时、健康检查和转发头。
