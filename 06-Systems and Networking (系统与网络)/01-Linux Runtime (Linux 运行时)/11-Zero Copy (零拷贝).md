---
study_stage: backlog
review_due:
tags: [topic/performance, topic/systems]
---

> [!abstract] 本篇要点
> 零拷贝关注减少不必要的数据搬运，不代表绝对没有复制；选择 `mmap`、`sendfile` 或普通读写，要看数据路径、TLS、应用处理需求与实测结果。

# Zero Copy and sendfile (零拷贝与 sendfile)

**本节要点：** mmap 共享映射、sendfile 零拷贝、DMA 拷贝与 CPU 拷贝、零拷贝对性能的提升

> [!warning] “零拷贝”是相对用户态 CPU copy 的工程术语
> 实际数据路径受内核版本、文件系统、TLS、网卡卸载与硬件能力影响。不要把“0 次 CPU 拷贝”当作任何机器上的保证；应以目标环境的 profile、吞吐和尾延迟决定是否使用。

# 传统 IO 的数据拷贝

在经典“磁盘文件经用户缓冲区发送到网卡”的简化模型里，`read + write` 涉及两次用户/内核之间的 CPU 数据复制；下面的箭头只用于比较路径，**不是每次请求固定发生的物理拷贝次数**。页缓存命中、设备 DMA、TLS 与网络卸载都会改变真实路径。

```
磁盘 → 内核缓冲区（DMA 拷贝）
内核缓冲区 → 用户缓冲区（CPU 拷贝）
用户缓冲区 → socket 缓冲区（CPU 拷贝）
socket 缓冲区 → 网卡（DMA 拷贝）
```

每次 CPU 拷贝都占用 CPU 时间，且用户态/内核态切换（read/write 系统调用）也有开销。

# mmap 减少一次拷贝

```c
// 将文件映射到进程地址空间
void *addr = mmap(NULL, length, PROT_READ, MAP_PRIVATE, fd, 0);

// 直接写入 socket（无需先 read 到用户缓冲区）
ssize_t n = write(sockfd, addr, length);

munmap(addr, length);
```

**简化模型：** 映射让应用访问页缓存，省去 `read` 填充用户缓冲区的一次 CPU 复制；`write` 仍可能把数据复制到 socket 路径。
- 磁盘 → 内核缓冲区（DMA）
- 内核缓冲区 → socket 缓冲区（CPU）← 省去了一次用户缓冲区拷贝
- socket 缓冲区 → 网卡（DMA）

# sendfile 零拷贝

```c
#include <sys/sendfile.h>

// 在两个 fd 之间直接传输数据（完全在内核空间完成）
ssize_t sendfile(int out_fd, int in_fd, off_t *offset, size_t count);
```

**概念模型：** 通常可避免用户态缓冲区相关的 CPU copy；是否还能以 scatter/gather 等方式减少内核缓冲区 copy，取决于内核与设备能力。
- 磁盘 → 内核缓冲区（DMA）
- 内核缓冲区 → 网卡（DMA）

**适用场景：** 静态文件服务器、CDN、代理服务器。**不适用于**需要在传输前修改数据的场景。

# 零拷贝深入：scatter/gather

某些内核、设备与发送路径可以让 `sendfile` 通过页引用或 scatter/gather 进一步减少内核内的数据复制；这是**可能的实现优化**，不是 Linux 2.4+ 在任何文件、socket 和 TLS 配置上的统一保证：

```
磁盘 → 内核缓冲区（DMA 拷贝）
内核缓冲区 → 网卡（SG-DMA，零 CPU 拷贝）
```

# 各方案对比（概念模型）

| 方案 | 用户缓冲区 CPU copy | 主要限制 |
|------|---------------------|----------|
| `read` + `write` | 通常需要 | 可由应用解析、修改数据；必须处理短读写 |
| `mmap` + `write` | 省去文件到用户缓冲区的一次复制 | 映射生命周期、页错误与 `write` 路径仍有成本 |
| `sendfile` | 通常避免 | 输入 fd 类型有限，可能短传输，TLS/设备能力影响路径 |

# splice：管道零拷贝

```c
// splice 在两个 fd 之间移动数据，不经过用户空间
ssize_t splice(int fd_in, loff_t *off_in, int fd_out,
               loff_t *off_out, size_t len, unsigned int flags);
```

两个 fd 中至少一个必须是 pipe；可借助 pipe 在受支持的 fd 之间转移数据，但不是“任意两个 fd 直接互传”。还需处理短传输、`EAGAIN` 和文件系统不支持等失败。

> [!tip]- **工程要点**：零拷贝的核心思路是避免不必要的用户态数据搬运。`sendfile` 常适合静态文件到 socket 的直通路径；一旦需要在应用层查看或修改 body（例如内容转换），就需要不同的数据路径。TLS/协议栈配置也可能改变实际收益，先测量再选择。

> [!summary] 核心摘要
>
> `mmap` 让文件页映射进进程虚拟地址空间，应用仍可读写该映射；`sendfile` 让内核在文件与 socket 之间组织传输，通常避免用户缓冲区 copy。它们解决的是数据搬运成本，不替代缓存策略、网络瓶颈或应用层处理；“是否更快”必须针对真实文件大小、TLS 和网卡环境验证。
>
> 实施前查 [sendfile(2)](https://man7.org/linux/man-pages/man2/sendfile.2.html) 与 [splice(2)](https://man7.org/linux/man-pages/man2/splice.2.html) 的 fd 限制，并在目标环境测量。

# 考察题目

## 1. 动手题

同一静态文件分别用 read+write 与 sendfile 发送，记录 CPU、吞吐和适用条件。

> [!note]- 验收要点
> 保证内容与负载相同，说明用户态拷贝减少不等于全路径零拷贝；TLS 场景单独讨论。

## 2. 机制追问

sendfile 被称为零拷贝，是否代表完全没有任何数据复制？

> [!note]- 参考答案
> 不是，通常指减少用户态与内核态之间的拷贝；设备、协议栈和具体内核路径仍可能复制或处理数据，适用性受文件来源、TLS 等条件限制。

# 可复现实验：文件直送 socket

Linux/Python 3，socketpair 模拟本机连接；使用小文件避免同步发送时填满 socket 缓冲导致死锁，校验完整内容并检查文件偏移。非阻塞及大文件需要并发接收、短传输和 EAGAIN 状态机，此实验不测网卡、DMA、TLS 或吞吐。

```python
import os, socket, tempfile
payload = b'zero-copy-demo\n' * 20
with tempfile.TemporaryFile() as f:
    f.write(payload); f.flush(); f.seek(0)
    a, b = socket.socketpair()
    try:
        offset = 0
        while offset < len(payload):
            n = os.sendfile(a.fileno(), f.fileno(), offset, len(payload) - offset)
            if n == 0:
                raise RuntimeError('文件提前 EOF')
            offset += n
        data = b''
        while len(data) < len(payload):
            part = b.recv(len(payload) - len(data))
            if not part: raise RuntimeError('连接提前关闭')
            data += part
        assert data == payload and f.tell() == 0
        assert os.sendfile(a.fileno(), f.fileno(), len(payload), 1) == 0
        print('bytes=', len(data), 'contents=OK offset_argument_preserves_file_position=OK EOF=0')
    finally:
        a.close(); b.close()
```

自测：为什么 EOF 时返回 0 不能当成完整发送？答：请求范围可能超出文件，必须核对实际发送量；显式 offset 不改变输入文件当前偏移。
