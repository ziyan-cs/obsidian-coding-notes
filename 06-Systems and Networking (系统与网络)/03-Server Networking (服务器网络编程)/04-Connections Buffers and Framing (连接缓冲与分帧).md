---
study_stage: backlog
review_due:
tags: [topic/networking, topic/resource-management]
---

> [!abstract] 本篇要点
> TCP 只提供有序字节流，不保留应用消息边界。服务器必须在每条连接上保存未解析输入与待发送输出，并用有界缓冲、增量解析和事件循环协作处理部分读写、慢客户端与关闭。
>
> 阅读主线
> 收到字节 → 累积到输入缓冲 → 按协议解析完整帧 → 交给业务；业务响应进入输出缓冲 → 持续发送直到清空或暂时不可写。缓冲区只解决“字节暂存”，分帧器解决“消息边界”，两者不能混为一谈。

## TCP 字节流为什么需要分帧

TCP 的可靠性体现在字节有序交付，不意味着一次 `send()` 对应一次 `recv()`。一次发送的数据可能被拆成多次读取，多次发送的数据也可能在一次读取中一起到达。接收端不能根据 TCP 段、包或 `recv()` 返回次数判断应用消息边界。[RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.html)

例如发送端依次写入 `HELLO`、`WORLD`，接收端可能观察到：

```text
发送调用：  [ HELLO ] [ WORLD ]
可能读取：  [ HE ] [ LLOWWO ] [ RLD ]
也可能：    [ HELLOWORLD ]
```

常说的“粘包 / 半包”不是 TCP 把应用消息弄坏了，而是应用把字节流误当成了消息队列。正确做法是定义应用层 framing（分帧规则），并在收到足够字节前保留解析状态。

常见 framing 方案：

| 方案 | 边界规则 | 优点 | 需要防范 |
| --- | --- | --- | --- |
| 固定长度 | 每帧长度固定 | 解析简单、开销低 | 可变内容需要填充或拆成多种固定格式 |
| 分隔符 | 以换行、零字节等结束 | 文本协议直观 | 内容中的分隔符要转义；必须限制最大帧长 |
| 长度前缀 | 头部声明 payload 长度 | 支持任意二进制内容 | 校验长度字段、字节序、整数溢出和最大帧长 |
| 自描述格式 | 由格式本身解析边界 | 语义丰富 | 仍要有完整性判断、深度/大小限制和解析成本控制 |

对于长度前缀协议，假设头部为 4 字节无符号大端长度，解析顺序应是：先等齐 4 字节头部，解码长度并检查 `length <= max_frame_size`，再等齐 `4 + length` 字节，最后交付 payload。不能先按未经验证的长度分配内存。

## 每条连接的状态与缓冲区

事件驱动服务器通常为每个连接维护 `fd`、输入缓冲区、输出缓冲区、解析状态、关闭状态和所属 event loop。连接状态由所属 loop 串行修改，可避免多个线程同时移动缓冲区游标、改变 epoll 关注事件或重复关闭 fd。

```text
socket readable
      │ recv() 得到任意数量字节
      ▼
┌──────────────────────────────┐
│ Input Buffer                 │  保存尚未组成完整帧的字节
└──────────────┬───────────────┘
               │ incremental parser
               ▼
        complete frame(s) ──→ business handler
                                  │ response bytes
                                  ▼
┌──────────────────────────────┐
│ Output Buffer                │  保存尚未成功写出的字节
└──────────────┬───────────────┘
               │ send()，直到清空或 EAGAIN
               ▼
             socket
```

一种连续内存 buffer 可用两个游标表示：

```text
0                 read_pos          write_pos             capacity
| 已消费、可回收 | 未消费的有效字节 |       空闲尾部       |
                  [-----------------)
```

不变量是 `0 <= read_pos <= write_pos <= capacity`，可读数据位于 `[read_pos, write_pos)`。解析器消费完整帧后推进 `read_pos`；当所有数据都消费完，可将两个游标重置为 0。若尾部空间不足但头部已有可回收空间，可以把未消费字节向前 compact；不需要每次读事件都 compact。

实现时要明确区分三个量：已消费字节、待解析字节、缓冲区总容量。扩容前检查加法/乘法是否溢出、是否超过配置上限以及分配失败如何回滚。扩容失败时，原 buffer 必须仍然有效。

## 增量解析与非阻塞读取

分帧器应当像状态机一样工作：输入不足时返回“需要更多数据”，而不是把不完整帧当成错误；输入中有多帧时可以连续解析，但每帧都必须完整且合法。

```text
parse(input):
  while true:
    if 当前协议头不完整:
      return NEED_MORE

    frame_length = 解码并校验协议头
    if frame_length 非法或超过 max_frame_size:
      return PROTOCOL_ERROR

    if 当前完整帧尚未到齐:
      return NEED_MORE

    frame = 取出一帧
    dispatch(frame)
    consume(frame_length)
```

对非阻塞 socket，`recv()` 返回值必须逐种处理：`n > 0` 表示只收到这 `n` 个字节；`n == 0` 表示对端有序关闭发送方向；`EINTR` 可按策略重试；`EAGAIN/EWOULDBLOCK` 表示当前没有更多可读数据，应回到事件循环。一次 `recv()` 不保证填满缓冲区或一个协议帧。[Linux `recv(2)`](https://man7.org/linux/man-pages/man2/recv.2.html)

```text
on_readable(connection):
  while input_buffer 未达到上限:
    n = recv(fd, input_buffer 的可写区域)
    if n > 0: 提交这 n 个字节；继续读取
    if n == 0: 标记 peer_eof；停止等待新的输入
    if errno == EINTR: continue
    if errno == EAGAIN 或 EWOULDBLOCK: break
    否则: 通过连接所属 loop 进入错误关闭流程

  parse(input_buffer)
```

如果输入缓冲达到上限仍不能解析出完整帧，不能继续无界读取。根据协议与服务策略，可判为超大/非法帧、暂停该连接的读事件，或关闭连接。暂停读取期间要有恢复条件和超时，否则连接可能永久占用资源。

## 输出缓冲、部分写入与背压

`send()` 成功返回只表示本次有若干字节被本地内核接受，不代表整个应用响应已经写完，更不代表对端应用已处理。返回值 `n` 后，只能从输出缓冲中移除前 `n` 个字节；剩余部分必须保留供下一次可写时继续发送。[Linux `send(2)`](https://man7.org/linux/man-pages/man2/sendmsg.2.html)

```text
queue_response(bytes):
  若 pending_output + bytes 超过上限:
    按策略拒绝、暂停上游生产或关闭连接
  否则追加到 output_buffer
  try_flush()

try_flush():
  while output_buffer 非空:
    n = send(fd, 尚未发送的连续字节)
    if n > 0: 恰好消费 n 字节；继续
    if errno == EINTR: continue
    if errno == EAGAIN 或 EWOULDBLOCK:
      注册可写事件；返回
    否则:
      通过所属 loop 处理错误关闭

  移除可写事件关注
  若此前因背压暂停读取且低水位条件满足，则恢复读取
```

socket 通常很快就处于可写状态，因此不应在输出缓冲为空时一直关注 `EPOLLOUT`，否则 loop 可能反复收到无工作可做的事件。输出从空变为非空时尝试立即发送；只有遇到 `EAGAIN` 且仍有待发送字节时才关注可写事件，清空后及时取消关注。

背压（backpressure）是让数据生产速度服从下游消费能力，而不是不断堆积内存。常见做法是设置高低水位：输出超过 high-water mark 时暂停读取或限制业务继续产出；降到 low-water mark 后再恢复。还应设置每连接和全局内存上限、帧大小上限、空闲超时及慢客户端策略，防止少数连接耗尽进程资源。

## 生命周期、边界与验证

关闭不是简单地 `close(fd)`：连接可能仍有待处理输入、待发送响应或尚未完成的业务任务。应区分“停止接收新数据”“对端发送方向 EOF”“停止生成响应”“输出排空”和“最终释放连接”。如果协议允许半关闭，收到 EOF 后仍可能需要发送最后的响应；如果协议不允许，则可直接按协议错误处理。具体策略由协议定义。

在 Reactor 架构中，连接对象及其缓冲区最好由一个 event loop 独占。工作线程完成计算后，把结果投递回连接所属 loop，再由 loop 更新输出缓冲、事件关注和生命周期。这样可避免 worker 与关闭流程并发访问已释放对象或被系统复用的 fd。

最值得做的测试不是只测“正常请求成功”，而是主动打碎边界：

- 将一个帧拆成逐字节输入；把多个帧合并一次输入；验证都能得到相同帧序列。
- 长度头只到一部分、payload 只到一部分、连续多帧后剩余半帧。
- 长度字段为 0、最大允许值、超过上限、整数边界值和非法格式。
- 输出端模拟短写、`EINTR`、`EAGAIN`，确认字节不丢、不重、不乱序。
- 慢客户端持续不读、读缓冲满、写缓冲越过高水位、降到低水位后恢复。
- 对端在帧中途关闭、输出排空前关闭、本地关闭与事件回调交错。

判断实现是否可靠，可检查四个不变量：缓冲区索引始终合法；每个输入字节只被消费一次；每个输出字节只在 `send()` 确认接受后移除；任何单连接都不能让内存和处理时间无界增长。

> [!tip] 实现顺序
> 先写纯内存的 framing parser，并用碎片化输入测试；再接非阻塞读取；接着实现可恢复的部分写；然后加入水位与资源上限；最后接入 Reactor 生命周期。不要先追求零拷贝，先证明边界正确、失败可控。

## 延伸阅读

- [Socket 与事件循环](<./01-Sockets and Event Loop (Socket 与事件循环).md>)：系统调用、非阻塞语义与 socket 生命周期。
- [Reactor 架构](<./02-Reactor Architecture (Reactor 架构).md>)：就绪事件如何驱动连接状态机。
- [RFC 9293：TCP](https://www.rfc-editor.org/rfc/rfc9293.html)。

# 考察题目

## 1. 动手题

写一个慢读客户端持续接收，服务端持续发消息；记录输出缓冲增长并加入高低水位。

> [!note]- 验收要点
> 缓冲有上限，达到高水位停止生产或关闭连接，部分写不丢字节。

## 2. 机制追问

慢客户端导致输出缓冲持续增长，服务器应如何保护自己？

> [!note]- 参考答案
> 设置缓冲上限与高低水位，暂停读取、施加背压或关闭连接；增量解析必须处理半包、非法长度和部分写。

## 3. 预测题

一个慢客户端（每 100ms 只读 1KB），你的服务端每帧响应 100KB，输出缓冲没有上限。

1. 连续 1000 个请求之后，进程内存会怎样？
2. 正确的三步处置是什么？

> [!note]- 判分锚
> 输出缓冲无界增长 → 内存被吃光（可能先被 OOM killer 杀）；三步：发不完就保留剩余并关注 `EPOLLOUT`、**同时暂停继续读**（背压），发完取消 `EPOLLOUT`。只答“加个 buffer”或“加大 buffer”记 L1。

## 4. 迁移题

把“有界缓冲 + 增量解析”搬到请求体上限：

1. 为什么分帧器必须设最大帧长？
2. 客户端发一个声明 `Content-Length: 2GB` 的头，你的服务端应该在什么时候拒绝？

> [!note]- 判分锚
> 没有上限就是内存放大攻击；应在读到头部、校验长度时就拒绝，而不是先分配缓冲。答“等收完再判断”等于把攻击面打开了。只答“加超时”记 L1。

## 可实测：碎片分帧与超长拒绝

以下是完整 Python 3 小实验，保存为 `demo.py` 后运行 `python3 demo.py`。预期：碎片与多帧正确；超长拒绝。示例为解析器模型，未覆盖网络背压。

```python
import struct
buf = bytearray()
def feed(chunk):
    buf.extend(chunk); out = []
    while len(buf) >= 4:
        n = struct.unpack("!I", buf[:4])[0]
        if n > 8: raise ValueError("frame too large")
        if len(buf) < 4 + n: break
        out.append(bytes(buf[4:4+n])); del buf[:4+n]
    return out
wire = struct.pack("!I", 3) + b"abc" + struct.pack("!I", 1) + b"z"
assert feed(wire[:2]) == [] and feed(wire[2:]) == [b"abc", b"z"]
try: feed(struct.pack("!I", 9))
except ValueError: print("碎片与多帧正确；超长拒绝")
else: raise AssertionError("未拒绝超长帧")
```
