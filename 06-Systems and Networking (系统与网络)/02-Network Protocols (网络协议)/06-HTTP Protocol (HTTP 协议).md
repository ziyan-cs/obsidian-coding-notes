---
study_stage: backlog
review_due:
tags: [topic/api, topic/networking]
---

> [!abstract] 本篇要点
> HTTP 定义请求与响应的语义，不负责底层连接本身；学习时要把方法、状态码、缓存、代理与连接复用放在各自层次理解。

# HTTP Request and Response (HTTP 请求与响应)

**本节要点：** HTTP 请求行/请求头/请求体结构、HTTP 响应状态行/响应头/响应体结构

## HTTP 请求结构

```
GET /index.html HTTP/1.1\r\n                    ← 请求行
Host: www.example.com\r\n                        ← 请求头
User-Agent: curl/7.68.0\r\n                     ← 请求头
Accept: */*\r\n                                 ← 请求头
\r\n                                             ← 空行（头结束标记）
body content                                     ← 请求体（可选）
```

**请求行三要素：**
- **方法**：GET/POST/PUT/DELETE 等
- **URI**：资源路径（/index.html?id=1）
- **HTTP 版本**：HTTP/1.0、HTTP/1.1、HTTP/2

**请求头关键字段：**

| 头部             | 作用                | 示例                             |
| -------------- | ----------------- | ------------------------------ |
| Host           | 目标主机（HTTP/1.1 必选） | Host: www.example.com          |
| Content-Length | 请求体长度（字节）         | Content-Length: 42             |
| Content-Type   | 请求体 MIME 类型       | Content-Type: application/json |
| Connection     | 连接管理              | Connection: keep-alive         |
| User-Agent     | 客户端标识             | User-Agent: Mozilla/5.0        |
| Cookie         | 客户端 Cookie        | Cookie: session_id=abc         |
| Authorization  | 认证信息              | Authorization: Bearer token    |
| Accept         | 接受的响应类型           | Accept: application/json       |

## HTTP 响应结构

```
HTTP/1.1 200 OK\r\n                              ← 状态行
Content-Type: text/html\r\n                       ← 响应头
Content-Length: 1234\r\n                         ← 响应头
Date: Mon, 01 Jan 2024 00:00:00 GMT\r\n          ← 响应头
\r\n                                             ← 空行
<html><body>...                                  ← 响应体
```

**状态行三要素：**
- **HTTP 版本**：HTTP/1.1
- **状态码**：200、404、500 等
- **原因短语**：OK、Not Found、Internal Server Error 等

**响应头关键字段：**

| 头部 | 作用 | 示例 |
|------|------|------|
| Content-Type | 响应体类型 | Content-Type: text/html; charset=utf-8 |
| Content-Length | 响应体长度 | Content-Length: 1234 |
| Transfer-Encoding | 传输编码 | Transfer-Encoding: chunked |
| Location | 重定向地址 | Location: /new-path |
| Set-Cookie | 设置 Cookie | Set-Cookie: session_id=xyz; Path=/ |
| Cache-Control | 缓存策略 | Cache-Control: max-age=3600 |
| Server | 服务器信息 | Server: nginx/1.20.1 |

## Content-Length vs Transfer-Encoding: chunked

**Content-Length**：响应体大小已知，直接指定字节数，接收方读完即止。

**Chunked Transfer Encoding**：响应体大小未知（如动态生成内容），分块传输：

```
HTTP/1.1 200 OK\r\n
Transfer-Encoding: chunked\r\n
\r\n
5\r\n                       ← 块大小（十六进制）
Hello\r\n                   ← 块数据
7\r\n
 World!\r\n                 ← 块数据
0\r\n                       ← 结束块（大小为 0）
\r\n                        ← 尾部空行
```

## HTTP 消息的文本协议特点

HTTP/1.1 是基于文本的协议，协议头是 ASCII 文本，用 `\r\n` 分隔行：

- **可读性强**：直接 telnet 调试
- **解析简单**：逐行读取，冒号分隔键值
- **冗余较大**：头部的重复字段每次请求都传输
- **响应顺序限制**：HTTP/1.1 pipelining 在同一连接上仍须按请求顺序返回响应；队头阻塞来自该顺序语义，而不是“文本逐行解析”本身

```
telnet www.example.com 80
GET / HTTP/1.1
Host: www.example.com

```

> [!tip]- **工程要点**：HTTP 协议的头部以 `\r\n\r\n` 结束（空行），这是解析的终止边界。对于固定长度的请求体，Content-Length 指定精确字节数；对于变长内容（如 Server-Sent Events），使用 Transfer-Encoding: chunked。理解这一行终结的解析模型，是实现高性能 HTTP 状态机解析器的基础。

# HTTP Methods and Status Codes (HTTP 方法与状态码)

**本节要点：** HTTP 方法（GET/POST/PUT/DELETE 等）语义与幂等性、状态码分类（1xx-5xx）与含义

## HTTP 请求方法

| 方法 | 语义 | 幂等 | 安全 | 请求体 | 响应体 | 典型场景 |
|------|------|------|------|--------|--------|---------|
| GET | 获取资源 | 是 | 是 | 通常不用 | 资源表示 | 页面加载、API 查询 |
| HEAD | 获取响应头 | 是 | 是 | 无 | 无 | 检查资源存在性 |
| POST | 提交/创建 | 否 | 否 | 提交数据 | 创建结果 | 表单提交、创建订单 |
| PUT | 全量更新/替换 | 是 | 否 | 完整资源 | 更新结果 | 更新用户信息 |
| PATCH | 部分更新 | 取决于补丁语义 | 否 | 增量数据 | 更新结果 | 修改单个字段 |
| DELETE | 删除资源 | 是 | 否 | 无 | 删除结果 | 删除记录 |
| OPTIONS | 查询支持的方法 | 是 | 是 | 无 | 允许方法 | CORS 预检请求 |

**幂等（Idempotent）：** 重复请求的预期资源状态与执行一次相同；响应状态码/响应体可以不同（例如重复 `DELETE` 可能返回 404）。POST 常用于非幂等创建；PATCH 是否幂等取决于补丁定义。

**安全（Safe）：** 方法语义要求客户端不请求状态改变；服务器仍可记录日志、计数等副作用。GET/HEAD/OPTIONS 属安全方法，但带副作用的业务操作不能藏在 GET URL 中；预取前也要考虑缓存与鉴权边界。

## 状态码分类

```
1xx (Informational): 请求已接收，继续处理
2xx (Success):       请求成功接收并处理
3xx (Redirection):   需要进一步操作完成请求
4xx (Client Error):  请求包含错误或无法处理
5xx (Server Error):  服务器处理请求失败
```

## 常见状态码详解

**2xx 成功：**

| 状态码 | 含义 | 场景 |
|--------|------|------|
| 200 OK | 请求成功 | 标准响应 |
| 201 Created | 资源已创建 | POST 创建资源后 |
| 204 No Content | 成功但无响应体 | DELETE 删除成功 |
| 206 Partial Content | 部分内容 | 断点续传、视频流媒体 |

**3xx 重定向：**

| 状态码 | 含义 | 场景 |
|--------|------|------|
| 301 Moved Permanently | 永久重定向 | 域名变更，搜索引擎更新链接 |
| 302 Found | 临时重定向 | 未登录跳转到登录页 |
| 304 Not Modified | 资源未变更 | 条件请求（If-Modified-Since），使用缓存 |
| 307 Temporary Redirect | 临时重定向（保证请求方法不变） | POST 临时转发 |

**4xx 客户端错误：**

| 状态码 | 含义 | 场景 |
|--------|------|------|
| 400 Bad Request | 请求格式错误 | 参数校验失败、JSON 解析失败 |
| 401 Unauthorized | 未认证 | 未提供或无效的认证凭据 |
| 403 Forbidden | 无权限 | 已认证但无权访问，常见于鉴权失败 |
| 404 Not Found | 资源不存在 | URI 路径错误 |
| 405 Method Not Allowed | 方法不允许 | GET-only 接口收到了 POST 请求 |
| 408 Request Timeout | 请求超时 | 客户端在超时时间内未发送完整请求 |
| 409 Conflict | 资源冲突 | 版本冲突、唯一键冲突 |
| 413 Payload Too Large | 请求体过大 | 上传文件超出限制 |
| 429 Too Many Requests | 请求过频 | 限流触发 |

**5xx 服务端错误：**

| 状态码 | 含义 | 场景 |
|--------|------|------|
| 500 Internal Server Error | 服务器内部错误 | 未捕获异常、空指针 |
| 502 Bad Gateway | 网关/代理收到无效响应 | Nginx 后端服务挂了 |
| 503 Service Unavailable | 服务暂时不可用 | 服务器过载、维护中 |
| 504 Gateway Timeout | 网关超时 | 上游服务响应超时 |

## RESTful API 设计中的方法使用

```
GET    /users          → 获取用户列表    200 OK
GET    /users/42       → 获取单个用户    200 OK / 404
POST   /users          → 创建用户        201 Created
PUT    /users/42       → 全量更新用户    200 OK / 204
PATCH  /users/42       → 部分更新用户    200 OK
DELETE /users/42       → 删除用户        204 No Content / 404
```

> [!tip]- **工程要点**：优先用 HTTP 状态码表达传输/资源层语义；业务错误码仍可放在结构化响应体中，便于客户端精确处理。关键是团队约定一致，而不是把所有失败都包装成 `200 OK`。例如：`{"error": {"code": "VALIDATION_ERROR", "message": "email is required"}}`。

### 安全方法与幂等方法

安全方法不应要求服务器改变目标资源状态；幂等方法则允许改变状态，但同一请求重复执行多次，其预期效果应与执行一次等价。`DELETE` 通常幂等但不安全；`POST` 通常既不安全也不幂等。具体语义取决于请求定义，不能只根据响应码判断。客户端重试还要考虑请求体是否可重放、服务端副作用以及幂等键设计。

自测：为什么不能把所有 `PATCH` 都机械标为非幂等？为什么重复 `DELETE` 返回 `404` 并不自动证明它不幂等？
>

# HTTP Connection Management (HTTP 连接管理)

**本节要点：** Keep-Alive 长连接复用、Connection 头、管道传输 Pipeline、HTTP 队头阻塞问题

## 短连接 vs 长连接

**短连接（HTTP/1.0 默认）：**
```
客户端 → 打开 TCP → 请求 → 响应 → 关闭 TCP （下一个请求重复此流程）
```
每个请求都新建 TCP 连接，三次握手 + 慢启动开销巨大。

**长连接（HTTP/1.1 默认）：**
```
客户端 → 打开 TCP → 请求 → 响应 → 请求 → 响应 → ... → 关闭
```
复用同一 TCP 连接发送多个请求，避免连接建立开销。

## Connection 头

HTTP/1.1 默认开启 Keep-Alive，通过 Connection 头控制：

```http
Connection: keep-alive
Keep-Alive: timeout=5, max=100   # 超时 5s，最大 100 个请求

Connection: close
```

**Connection: close 的行为：**
服务端发送完当前响应后关闭连接。常用于处理异常或负载过高的场景。

## Pipeline：请求管道

管道（Pipelining）允许客户端在**收到上一个响应之前**发送下一个请求：

```
非管道模式（串行）：
  C: 请求1 → → →
  S:          → 响应1 → → →
  C:                  请求2 → → →
  S:                            → 响应2

管道模式：
  C: 请求1 → 请求2 → 请求3 →
  S:          → 响应1 → 响应2 → 响应3 →
```

**Pipelining 的现实问题：**
- **队头阻塞**（HOL Blocking）：如果响应1生成慢，后面的响应都被阻塞
- **实现复杂**：响应顺序必须与请求顺序一致（否则客户端无法匹配）
- **浏览器默认关闭**：实际推广失败，绝大多数客户端不启用
- **代理兼容性差**：很多中间代理不支持 Pipelining

## 队头阻塞（Head-of-Line Blocking）

HTTP/1.1 的核心缺陷：同一连接上的请求必须有序返回。

```
请求 A（大文件 10MB）    → 阻塞
请求 B（小型 JSON）      → 等待 A 完成    ← HOL Blocking!
请求 C（小型 JSON）      → 等待 B 完成
```

**缓解方案：**

| 方案 | 原理 | 缺点 |
|------|------|------|
| 多连接 | 浏览器打开 6-8 个并行 TCP | 连接竞争、服务器压力大 |
| 域名分片 | 将资源分散到不同域名 | DNS 开销、管理复杂 |
| HTTP/2 多路复用 | 二进制分帧，请求交错 | 需要升级协议 |

## Keep-Alive 工程配置

**Nginx 配置：**
```nginx
http {
    keepalive_timeout  65;        # 空闲连接超时
    keepalive_requests 1000;      # 单个连接最大请求数
}
```

**权衡点：**
```
Keep-Alive 时间过短：
  - 连接复用率低，浪费三次握手
  - 适合短突发请求场景

Keep-Alive 时间过长：
  - 占用服务器 fd 资源（C10K 问题）
  - 客户端已消失但连接未释放
  - 适合频繁请求场景（如 API 服务）
```

> [!tip]- **工程要点**：HTTP/1.1 长连接减少建连成本，但管道化的响应有序性会导致应用层 HOL。HTTP/2 用流多路复用消除了这类请求级 HOL，却仍受 TCP 丢包的传输层 HOL 影响；是否升级应结合客户端覆盖、代理链路和实际压测决定。

# HTTP Parser State Machine (HTTP 解析状态机)

**本节要点：** HTTP 解析的有限状态机实现、状态驱动解析流程、缓冲区管理与边界处理

## 为什么用状态机解析 HTTP

HTTP 协议是基于文本的流式协议，数据可能分多次到达（TCP 流特性）。状态机能很好地处理**部分到达**的数据——解析到哪一步就停在对应状态，新数据到达后继续。

```
TCP 流可能分段到达：
  第一次: "GET /index"
  第二次: ".html HTTP/1.1\r\nHost: www"
  第三次: ".example.com\r\n\r\n"

状态机：每次处理到当前数据末尾 → 保存状态 → 等待下次数据
```

## HTTP/1.1 解析状态与结果

教学上可以把解析器压缩为“请求行 → 首部 → body → 完成/错误”四个阶段；真实实现还要保存已消费字节数，使同一个 TCP 缓冲区里的下一条请求不会被误吞。下列是状态流程，不是可直接编译或对外开放的 HTTP 解析器：

```text
feed(bytes, limit):
  while bytes remain:
    REQUEST_LINE: consume through CRLF; enforce line limit; parse method/target/version
    HEADERS: consume complete CRLF lines; enforce total bytes and field count
             reject ambiguous or invalid framing before accepting a body
    BODY_LENGTH: consume exactly Content-Length bytes, capped by body limit
    BODY_CHUNKED: parse chunk size; consume exact chunk bytes + CRLF
                  stop at zero chunk and process/limit trailers
    COMPLETE: return (message, consumed_byte_count, remaining_bytes)
    ERROR: reject request and close or follow explicit error policy
  return NEED_MORE without discarding incomplete token state
```

解析器每次必须说明已消费多少字节；只有完整验证后才把请求交给业务。对代理链路尤其要防请求走私：`Transfer-Encoding` 与 `Content-Length` 同时出现、重复且不一致的长度、非法 chunk、模糊空白和超限头部都应按 RFC 9112 的规则处理，并确保前端与后端对消息边界的解释一致。生产服务应使用经过维护与模糊测试的解析实现，而不是把这个示意状态机扩写后直接上线。

## 缓冲区管理

```c
// 环形缓冲区或线性缓冲区的管理
typedef struct {
    char *data;          // 缓冲区起始
    size_t size;         // 缓冲区总大小
    size_t read_pos;     // 已消费位置
    size_t write_pos;    // 已写入位置
    int  is_full;        // 缓冲区满标志
} buffer_t;

// 关键操作：
// 1. 从 socket 读取数据到缓冲区
// 2. 调用解析器消费数据
// 3. 调整 read_pos
// 4. 当剩余空间不足时 compact（移动未消费数据到头部）
```

**边界处理要点：**
- 解析器不应假设一次数据包含完整的 HTTP 消息
- 每次返回状态给调用方，调用方负责提供更多数据
- 缓冲区用尽时扩展或 compact
- HTTP 头部大小通常限制在 8KB 内防止恶意请求

## 完整解析流程

```
TCP 数据到达 → buffer 写入 → parse() 逐字节消费
                                    ↓
                        状态停留在部分解析处
                                    ↓
                更多数据 → buffer 继续写入 → parse() 从断点继续
                                    ↓
                            COMPLETE → 处理请求/响应
                                    ↓
                        重置解析器 → 解析下一个消息
```

> [!tip]- **工程要点**：生产中优先使用被持续维护、经过协议一致性与安全测试的 HTTP 库。解析器可能采用表驱动、状态机或其他实现；选择依据是正确的消息定界、限额、代理一致性与测试证据，而非 `goto` 和 `switch` 的表面写法。

[RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) · [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.html)

# 动手：消息边界与字节数

HTTP/1.1 跑在 TCP 字节流上，`recv` 的次数不等于请求数；头部空行只结束头部。以下实验用标准库解析响应：固定长度 `5` 成功，声明 `6` 却提前关闭会抛 `IncompleteRead`。保存为 `http_boundary.py`，运行 `python3 http_boundary.py`；不监听网络，不需要外部服务。

```python
from http.client import HTTPResponse, IncompleteRead
from io import BytesIO

class Socket:
    def __init__(self, wire): self.wire = wire
    def makefile(self, *args, **kwargs): return BytesIO(self.wire)

for length in (5, 6):
    wire = b'HTTP/1.1 200 OK\r\nContent-Length: ' + str(length).encode() + b'\r\n\r\nhello'
    response = HTTPResponse(Socket(wire))
    response.begin()
    try:
        body = response.read()
        print(length, body.decode())
    except IncompleteRead as e:
        print(length, 'incomplete', len(e.partial), 'missing', e.expected)
```

预期：`5 hello` 和 `6 incomplete 5 missing 1`。这是响应读取实验，不是对请求走私的安全测试；生产代理应拒绝歧义定界并关闭连接。HEAD、1xx、204、304 及成功 CONNECT 等有特殊定界规则，不能机械套用普通带 body 响应。

# 考察题目

## 1. 动手题

用原始 socket 手写一个合法请求和一个缺少长度边界的错误请求，观察服务端解析结果。

> [!note]- 验收要点
> 请求行、头部和消息体边界明确；客户端不能以连接分段推断 HTTP 消息边界。

## 2. 机制追问

客户端收到 200 后仍无法解析响应，可能违反了哪些消息契约？

> [!note]- 参考答案
> 检查 Content-Type、Content-Length 或分块编码、字符编码和响应体格式；HTTP 成功状态不代表业务数据满足客户端契约。

## 3. 预测题

```http
GET /a HTTP/1.1
Host: example.com

HTTP/1.1 301 Moved Permanently
Location: /b
Content-Length: 0
```

1. 客户端会不会自动跟到 `/b`？换成 `307` 呢？
2. 这个 301 响应能不能被中间代理缓存？缓存键里 `Vary` 起什么作用？

> [!note]- 判分锚
> 客户端是否自动跟随取决于配置；301 在满足缓存条件时可启发式缓存；307 语义上**保持原方法与请求体**，301/302 在历史实现里可能被改成 GET——这一点必须说出来。`Vary` 决定缓存键包含哪些请求头（如 `Accept-Encoding`），不设会让不同表示互相覆盖。

## 4. 迁移题

把“语义层 ≠ 连接层”用到长连接实现：

1. 一条 HTTP/1.1 连接上连发两个请求，服务端靠什么判断第一个响应已经结束？
2. 若响应既没有 `Content-Length` 也不是 `chunked`，接收方只能怎么处理？

> [!note]- 判分锚
> 对于允许消息体的普通响应，可按有效 `Content-Length` 或 `chunked` 结束块定界；二者均无时通常靠连接关闭定界，不能继续复用。HEAD、1xx、204、304 和成功 CONNECT 等另有特殊规则；请求缺少两者一般视为无消息体，不能套用响应规则。只答“看 \r\n\r\n”是把头结束当成消息结束，记 L1。

> 相关：[[01-HTTP JSON and Middleware (HTTP JSON与中间件)]] · [[04-HTTP Service Design (HTTP 服务设计)]]
