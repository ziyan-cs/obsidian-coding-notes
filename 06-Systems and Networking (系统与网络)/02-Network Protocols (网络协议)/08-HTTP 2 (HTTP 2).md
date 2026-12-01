---
study_stage: backlog
review_due:
tags: [topic/networking, topic/performance]
---

> [!abstract] 本篇要点
> 从帧、流和连接三个层次理解 HTTP/2，并明确它解决与没有解决的问题。

# 问题与协议模型

## HTTP/1.1 的结构性问题

HTTP/1.1 常见的浏览器/服务器使用方式有这些限制：
1. **连接内的响应顺序约束**：即使使用 pipelining，前一响应也可能阻塞后一响应；实际客户端常通过多个连接取得并行性
2. **头部冗余**：每次请求重复发送相同头部（Cookie、User-Agent 等）
3. **头部表示与重复**：重复字段与文本格式会增加传输开销，具体影响取决于请求特征
4. **连接过多**：为并行请求打开多个 TCP 连接

## 二进制分帧

HTTP/2 将消息映射为二进制帧，通常在一个 TCP 连接内并发承载多个流；协议并不要求一个 origin 永远只能使用一条连接：

```
HTTP/2 帧结构 (9 字节头部 + 载荷)：
  +-----------------------------------------------+
  | Length (24 bits)     | Type (8) | Flags (8)   |
  +-----------------------------------------------+
  | Stream Identifier (31 bits)                   |
  +-----------------------------------------------+
  | Frame Payload (0+)                            |
  +-----------------------------------------------+

帧类型：DATA, HEADERS, PRIORITY, RST_STREAM, SETTINGS, PUSH_PROMISE, PING, GOAWAY, WINDOW_UPDATE
```

**关键概念：**
- **流（Stream）**：一个完整的请求-响应交互，每个流有唯一 ID
- **消息（Message）**：映射到 HTTP 请求或响应的完整帧序列
- **帧（Frame）**：通信的最小单位，包含所属流 ID

# 多路复用与流量控制

## 多路复用

HTTP/2 在**一个 TCP 连接**上交错发送多个流的帧：

```
HTTP/1.1 串行（队头阻塞）：
  | 请求1 → → | 响应1 ← ← | 请求2 → → | 响应2 ← ← |

HTTP/2 多路复用（交错）：
  发送：| 流1头部   | 流2头部   | 流1数据   | 流3头部   | 流2数据 |
  接收：| ← 流1头部 | ← 流2头部 | ← 流1数据 | ← 流3头部 | ← 流2数据 |

  流1: GET /index.html
  流2: GET /style.css
  流3: GET /app.js
  全部并发在一个 TCP 连接上传输！
```

**好处：**
- 消除 HTTP/1.1 响应顺序带来的应用层队头阻塞；TCP 丢包的连接级阻塞仍存在
- 通常可以减少为并行请求打开的连接数
- 更高效的网络利用率（少竞争）

## 优先级与流量控制

**优先级：** RFC 7540 的依赖树与权重机制已被 RFC 9113 标为弃用；下面的树仅作为历史模型，不应当成现代客户端与服务器的默认策略。RFC 9218 定义更简单的可扩展优先级信号，服务端是否采纳及如何调度仍由实现决定。

```
依赖树示例：
  :root
   ├── index.html（默认权重 16）
   ├── style.css（依赖于 index.html，权重 128）
   └── app.js（依赖于 index.html，权重 32）
```

**流量控制：** HTTP/2 对 DATA 帧同时施加**流级和连接级**接收窗口，通过 `WINDOW_UPDATE` 补充额度；它管理接收缓冲，不等同于 TCP 拥塞控制，也不能保证某个流一定获得带宽。

# 头部压缩

HTTP/2 使用 HPACK 算法压缩头部；收益取决于头部重复度、动态表状态和内容，不能预设固定压缩比例：

```
HPACK 核心机制：
  1. 静态表：预定义的常用头部（如 :method: GET、:status: 200）
  2. 动态表：连接中按编码方向分别维护、可增删的头部表
  3. Huffman 编码：对文本值压缩

实际大小随站点与请求变化，应以抓包或压测观察
```

**静态表示例：**

| Index | Header Name | Header Value |
|-------|------------|-------------|
| 2 | :method | GET |
| 3 | :method | POST |
| 4 | :path | / |
| 6 | :scheme | http |
| 7 | :scheme | https |
| 24 | cache-control | |

编码时只需传输索引号而非完整字符串。

# 协议边界与演进

## Server Push

服务器可以主动向客户端推送资源，无需客户端显式请求：

```
客户端请求 index.html：
  C: 我需要 index.html

服务器推送（无需客户端请求）：
  S: 我猜你还需要 style.css（推送）
  S: 我猜你还需要 app.js（推送）
  S: 这是你要的 index.html（正常响应）

客户端收到 PUSH_PROMISE 帧后可选择拒绝
```

**现实定位：** Server Push 是协议能力，但不能据此推荐新项目启用。Chrome/Chromium 已停止默认支持 HTTP/2 Push，收益也常被缓存命中与错误预测抵消；可评估 `103 Early Hints`、`preload` 等方式，并实测客户端支持情况。

## TCP 队头阻塞与 HTTP/3

HTTP/2 解决了**请求级别的队头阻塞**，但仍有**TCP 级别的队头阻塞**：

```
TCP 丢包时：
  流1: [数据 1] [数据 2] [数据 3]
  流2: [数据 4] [数据 5] [数据 6]
  如果数据 3 丢失，TCP 会阻塞直到 3 被重传
  流4/流5 后续数据即使到了也无法交付 → TCP HOL blocking
```

HTTP/3 使用 QUIC 的独立流交付，避免一条流的丢包把其他流的数据交付一同卡住；同一流仍需处理按序交付，链路拥塞与丢包成本仍在。

> [!tip]- **工程要点**：HTTP/2 不在协议层强制 TLS，但浏览器部署通常通过 HTTPS 使用它。多路复用、HPACK 的收益取决于资源结构与网络条件，不能承诺固定首屏提升。HTTP/3 以 QUIC 减少 TCP 级 HOL；是否双栈部署取决于客户端、CDN 与运维条件。

[RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html) · [RFC 9218: HTTP Priority](https://www.rfc-editor.org/rfc/rfc9218.html)

# 动手：帧头与流 ID

HTTP/2 的每帧都有 9 字节帧头；同连接内帧可以交错，接收方按流 ID 分派。以下用标准库构造并解析两个空 DATA 帧：流 1、流 3；第三个故意截断，必须拒绝。保存为 `h2_frame.py`，运行 `python3 h2_frame.py`。

```python
import struct

def frame(stream):
    return b'\x00\x00\x00' + b'\x00\x00' + struct.pack('!I', stream)

def parse(data):
    if len(data) < 9:
        raise ValueError('short frame header')
    length = int.from_bytes(data[:3], 'big')
    if len(data) != 9 + length:
        raise ValueError('bad length')
    return data[3], int.from_bytes(data[5:9], 'big') & 0x7fffffff

for data in (frame(1), frame(3), b'\x00\x00'):
    try:
        print('frame', *parse(data))
    except ValueError as e:
        print('error', e)
```

预期 `frame 0 1`、`frame 0 3`、`error short frame header`。这是帧结构模型，不是完整 HTTP/2 实现：没有连接前言、SETTINGS、流状态和 HPACK，也没有建立连接，因此不能用它证明实际并发或性能。真实部署须观测 ALPN、连接复用和流控，并用可控丢包实验检验 TCP HOL。

# 考察题目

## 1. 动手题

用 HTTP/1.1 与 HTTP/2 对同一服务发并发请求，记录连接数、流数和一次丢包后的延迟。

> [!note]- 验收要点
> 区分应用层多路复用与 TCP 层丢包影响；测量条件和协议协商结果必须记录。

## 2. 机制追问

HTTP/2 多路复用消除了所有队头阻塞吗？

> [!note]- 参考答案
> 消除了 HTTP/1.1 连接级请求排队的一部分问题，但在 TCP 丢包时同一连接上的流仍受传输层队头阻塞影响；还需看流控与优先级。

> 相关：[[01-HTTP JSON and Middleware (HTTP JSON与中间件)]] · [[04-HTTP Service Design (HTTP 服务设计)]]
