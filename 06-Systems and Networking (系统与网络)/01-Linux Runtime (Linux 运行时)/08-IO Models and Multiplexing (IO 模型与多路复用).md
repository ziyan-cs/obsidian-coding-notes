---
study_stage: backlog
review_due:
tags: [topic/networking, topic/systems]
---

> [!abstract] 本篇要点
> 区分阻塞、非阻塞、同步、异步与 IO 多路复用，能沿事件循环说明状态变化。
>
> 阻塞/非阻塞描述一次系统调用是否等待；同步/异步描述完成通知与数据传递方式；I/O multiplexing 则让一个线程等待多个 fd 的就绪事件。epoll 是 Linux 的就绪通知接口，不是 mmap 零拷贝，也不替你读写业务数据。

# 事件循环边界

```text
epoll_wait 返回就绪 fd → 非阻塞 read/write 尽量推进 → 处理 EAGAIN / EOF / error
                         → 不在 I/O 线程执行长 CPU 或阻塞业务
```

## 选择与误区

- LT 更易写对；ET 要求一次读/写到 `EAGAIN`，否则可能错过后续通知。
- 一个 fd 就绪不代表完整业务报文已到达；字节流仍需 buffer 和 framing。
- epoll 的优势与活跃 fd 数相关，不能脱离工作负载宣称固定倍数。

> [!question]- 自测：先回答再展开
> 1. 为什么 ET 模式下必须循环读取到 `EAGAIN`？
> 2. select/poll/epoll 分别如何保存与遍历关注的 fd？
> 3. 哪些工作不应放在 reactor I/O 线程？

# Blocking and Nonblocking IO (阻塞与非阻塞 I O)

**本节要点：** 阻塞 IO 与非阻塞 IO 的核心区别、同步等待 vs 立即返回、系统调用行为差异

## 阻塞 IO

**行为：** 当操作暂时不能推进时，调用可能等待；返回可能是部分数据、EOF、错误或中断，并非一定完成整个业务请求。

```c
ssize_t n = read(fd, buf, sizeof(buf));
// 线程在此等待，直到有数据可读或出错
```

**典型场景：** 默认的 socket read/write、普通文件 read/write。

**问题：** 一个线程只能处理一个 IO 操作。多线程处理多连接时，线程数随连接数增长，上下文切换开销大。

## 非阻塞 IO

**行为：** 对支持非阻塞语义的操作，不会等待数据或缓冲空间就绪；无法立即推进时可返回 `EAGAIN` 或 `EWOULDBLOCK`，但执行和拷贝仍需时间。

```c
fcntl(fd, F_SETFL, fcntl(fd, F_GETFL) | O_NONBLOCK);

ssize_t n = read(fd, buf, sizeof(buf));
if (n == -1 && (errno == EAGAIN || errno == EWOULDBLOCK)) {
    // 当前无数据，稍后重试
}
```

**典型场景：** 配合 epoll 使用，单线程管理大量 fd。

## 核心对比

| 特性 | 阻塞 IO | 非阻塞 IO |
|------|--------|----------|
| 调用返回时机 | 可能等待可推进、EOF、错误或中断 | 不等待就绪，可能部分完成或 EAGAIN |
| 线程状态 | 挂起等待 | 继续执行 |
| CPU 利用率 | 等待时不占 CPU | 轮询消耗 CPU |
| 编程复杂度 | 简单 | 需处理 EAGAIN |

## 本质理解

阻塞 vs 非阻塞描述的是**数据未就绪时系统调用的行为**：
- 阻塞：未就绪时可能等待，但也可能因 EOF、错误或信号返回
- 非阻塞：不等待数据或缓冲空间就绪；可能取得部分结果，或返回 EAGAIN/EWOULDBLOCK

这里的 `read` 两者都是**同步 IO**：调用返回时给出本次结果；复制通常由内核执行，调用方等待本次调用返回。

> [!tip]- **工程要点**：非阻塞 IO 本身不提升性能，它的价值是和 IO 多路复用配合时让单个线程管理大量 fd。纯轮询非阻塞 IO（一直 read 检查 EAGAIN）反而更浪费 CPU。

# Synchronous and Asynchronous IO (同步与异步 I O)

**本节要点：** 同步 IO 与异步 IO 的本质区别、异步 IO 的实现方式、IO 模型的分类维度

## 同步 vs 异步的本质

这里讨论的是**应用看到的 I/O API 契约**，不是“CPU 复制指令由用户线程还是内核线程执行”。要区分就绪通知（现在可以尝试读写）与完成通知（此前提交的操作已有结果）；阻塞/非阻塞则描述某次调用是否可能等待。

- **同步读写**：调用者发起 `read/recv` 等操作并获得本次结果；即使用非阻塞 fd，调用仍需实际尝试传输，可能返回 `EAGAIN` 或部分字节。
- **异步完成**：提交操作后通过完成队列、回调等机制取得结果。提交与等待完成也可能阻塞，不能把“异步”理解为整个业务永不等待。

## 五种 IO 模型总览

| 模型 | 就绪阶段 | 拷贝阶段 | 归类 |
|------|---------|---------|------|
| 阻塞 IO | `read` 等待可读 | 本次调用返回数据/错误 | 同步 |
| 非阻塞 IO | 未就绪可返回 `EAGAIN` | 本次调用可能短读/短写 | 同步 |
| IO 多路复用 | `select/poll/epoll` 报就绪 | 应用再调用非阻塞读写 | 就绪通知 + 同步读写 |
| 信号驱动 IO | 信号提示状态变化 | 应用再读写 | 就绪通知 + 同步读写 |
| 异步完成 API | 提交操作 | 稍后取完成结果 | 异步完成 |

这张“五模型”表是教学简化，不代表 Linux 只有一种异步实现。真正的数据复制通常由内核路径执行；分类重点是应用何时拿到**操作结果**。`epoll_wait` 只报告就绪，不替你完成业务 `read`。

## 异步 IO（AIO）

POSIX AIO 的 `aio_read`、`aio_error`、`aio_return` 是一套接口，但具体实现可能使用用户态辅助线程，且请求控制块与缓冲区必须活到完成之后；不要把它与 Linux native AIO 或 `io_uring` 混为一谈。学习顺序：先用非阻塞 socket + `epoll` 写对短读写和退出条件，再了解完成队列模型；选择新 API 时核对目标内核、文件类型、库和安全边界。

## 工程选型

Linux 网络服务器广泛使用**非阻塞 socket + 就绪通知**；文件 I/O、数据库客户端及新内核能力可能采用不同模型。选型先看协议与库提供的语义，再用并发数、尾延迟、CPU 和故障路径验证，而不是背“所有高性能服务都只用 epoll”。

> [!tip]- **工程要点**：先问“通知的是可读/可写，还是一次操作已经完成？”再问“当前调用可能等待吗？”这两个问题比背固定的五类名称更能指导实现。

# IO Multiplexing (I O 多路复用)

**本节要点：** select/poll/epoll 多路复用技术对比、文件描述符上限、触发模式与性能差异

## select

```c
fd_set rfds;
FD_ZERO(&rfds);
FD_SET(fd, &rfds);

struct timeval tv = {5, 0};  // 5s 超时
int ret = select(fd + 1, &rfds, NULL, NULL, &tv);
if (ret > 0 && FD_ISSET(fd, &rfds)) {
    // 可读
}
```

**缺点：**
- glibc 的 `fd_set` 通常只能表示小于 `FD_SETSIZE`（常见为 1024）的 fd 编号；这不是进程可打开 fd 数的上限
- 每次调用需将 fd_set 从用户态拷贝到内核态
- 内核遍历所有 fd 检查事件，O(n)
- 修改后的 fd_set 需要重新初始化

## poll

```c
struct pollfd fds[1];
fds[0].fd = fd;
fds[0].events = POLLIN;

int ret = poll(fds, 1, 5000);  // 5s 超时
if (ret > 0 && (fds[0].revents & POLLIN)) {
    // 可读
}
```

**改进：**
- 没有 1024 上限
- 用 pollfd 数组管理，更灵活

**仍存在的问题：**
- 每次调用仍要拷贝所有 fd 到内核
- 内核仍遍历全部 fd，O(n)
- 大量 fd 时性能下降明显

# 考察题目

## 1. 动手题

写阻塞 echo 与非阻塞 echo 两版，客户端只发送半条消息后暂停；记录服务端等待状态。

> [!note]- 验收要点
> 区分 read 返回 EAGAIN、阻塞和真正异步完成；事件循环不能忙等。

## 2. 机制追问

非阻塞 I/O 是否等于异步 I/O？epoll 告知可读后还需做什么？

> [!note]- 参考答案
> 非阻塞调用不等待就绪，但执行本身仍需时间；异步通常表示完成由系统稍后通知；epoll 只报告就绪，应用仍需执行读写并处理 EAGAIN、部分数据和关闭。

# 可运行实验：就绪不等于完整消息

使用本地管道模拟字节流：先写半条，`poll` 报可读后只读到已提供的两字节；继续读得到 `EAGAIN`，写入余下部分后才拼成完整消息。这里没有启动网络服务，不能据此推断网络延迟或吞吐。

```c
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <fcntl.h>
#include <poll.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>
int main(int argc, char **argv) {
    (void)argv;
    int p[2]; char b[5] = {0};
    if (pipe(p) == -1) { perror("pipe"); return 1; }
    int flags = fcntl(p[0], F_GETFL);
    if (flags == -1 || fcntl(p[0], F_SETFL, flags | O_NONBLOCK) == -1) { perror("fcntl"); return 1; }
    if (write(p[1], "ab", 2) != 2) { perror("write"); return 1; }
    struct pollfd f = { .fd = p[0], .events = POLLIN };
    if (poll(&f, 1, 1000) != 1 || !(f.revents & POLLIN)) return 1;
    if (read(p[0], b, 2) != 2) return 1;
    if (argc > 1) { puts("readable is not a complete frame"); close(p[0]); close(p[1]); return 2; }
    char x;
    if (read(p[0], &x, 1) != -1 || (errno != EAGAIN && errno != EWOULDBLOCK)) return 1;
    puts("partial=ab; then EAGAIN");
    if (write(p[1], "cd", 2) != 2 || read(p[0], b+2, 2) != 2) return 1;
    printf("frame=%s\n", b);
    close(p[0]); close(p[1]); return strcmp(b, "abcd") != 0;
}
```

`cc -std=c11 -Wall -Wextra demo.c -o demo && ./demo` 输出 `partial=ab; then EAGAIN` 和 `frame=abcd`；`./demo bad` 输出警告并以 2 退出。生产代码仍须处理短读写、`EINTR`、EOF 和超时；例子中的两次短字符串写入仅用于可控实验。

> [!question]- 自测：select、poll、epoll 的关注集合放在哪里？
> select 每次传 fd_set 且返回时修改它；poll 每次传 pollfd 数组并写回 revents；Linux epoll 用 epoll_ctl 在内核维护 interest list，epoll_wait 取就绪事件。复杂度和性能取决于就绪比例与操作负载，不能只看一个 O 符号。
