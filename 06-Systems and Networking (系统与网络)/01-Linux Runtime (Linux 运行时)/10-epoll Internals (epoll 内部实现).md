---
study_stage: backlog
review_due:
tags: [topic/networking, topic/systems]
---

> [!abstract] 本篇要点
> 理解兴趣集合、就绪列表与事件返回成本，避免 mmap 零拷贝等错误表述。

# select 的局限性

**本节要点：** 区分 epoll 的 API 语义与 Linux 当前实现；`epoll_wait` 返回 ready list 中至多 `maxevents` 个事件，其成本与返回事件数和内核实现有关，不能简化为 O(1)。

select 是最早的 IO 多路复用接口，核心缺陷源于其数据结构：

```
select 的 fd_set 是位图（bitmap）；glibc 的 FD_SETSIZE 通常为 1024，不能对超出范围的 fd 使用 FD_SET
每次调用需从用户态拷贝全部 fd_set 到内核态
内核线性扫描所有 fd 检查就绪状态
返回时内核改写 fd_set，用户态需重新遍历所有 fd
```

**select 的 O(n) 三要素：**
- 每次调用 O(n) 拷贝 fd_set 到内核
- 内核 O(n) 扫描 fd 状态
- 返回后用户 O(n) 遍历 fd_set 检查就绪位

```c
// select 典型模式 — 每次调用重建 fd_set
FD_ZERO(&readfds);
FD_SET(fd1, &readfds);
FD_SET(fd2, &readfds);
// ...每次 select 调用都做一次 O(n) 拷贝

int ret = select(max_fd + 1, &readfds, NULL, NULL, NULL);
// 仅成功返回时检查集合；ret == -1 时检查 errno
for (int i = 0; ret > 0 && i <= max_fd; i++) {
    if (FD_ISSET(i, &readfds)) {
        // 处理 fd i
    }
}
```

# epoll 的数据结构优势

epoll 把关注集合保留在内核，并维护 ready list，避免每次等待都重新传入并线性扫描完整 `fd_set`。下图描述 Linux 内核中的典型实现，不属于跨版本稳定的用户态 API 契约：

```text
epoll Instance (struct eventpoll):

┌─────────────────────────────────────────────────────────────┐
│  ┌──────────────────────────┐  ┌──────────────────────────┐ │
│  │  Red-Black Tree (rbr)    │  │  Ready List (rdllist)    │ │
│  │  stores all registered   │  │  stores fds with pending │ │
│  │  fd → epitem             │  │  events                  │ │
│  │                          │  │                          │ │
│  │  Node: fd + event type   │  │  Kernel driver (NIC      │ │
│  │                          │  │  interrupt) callback     │ │
│  │  Insert   O(log n)       │  │  → ep_poll_callback      │ │
│  │  Delete   O(log n)       │  │       ↓                  │ │
│  │  Modify   O(log n)       │  │  Enqueue ready epitem    │ │
│  │                          │  │  into rdllist            │ │
│  │                          │  │  epoll_wait directly     │ │
│  │                          │  │  retrieves from list     │ │
│  │                          │  │  → 返回至多 maxevents 项 │ │
│  └──────────────────────────┘  └──────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘

Key Advantage:
  fd_set is registered only once (epoll_ctl ADD).
  Subsequent epoll_wait calls incur no fd_set copy overhead.
```

官方语义以 [epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html) 与 [epoll_wait(2)](https://man7.org/linux/man-pages/man2/epoll_wait.2.html) 为准。

# 事件驱动 vs 轮询

| 特性 | select | poll | epoll |
|------|--------|------|-------|
| 数据结构 | 位图 (`fd_set`) | `pollfd` 数组 | API 暴露 interest list + ready list；Linux 内核通常以树结构和链表实现 |
| 最大 fd 数 | glibc `fd_set` 的 `FD_SETSIZE` 为 1024 | 无固定 `FD_SETSIZE` 限制 | 无固定 `FD_SETSIZE` 限制；仍受资源限制 |
| 注册方式 | 每次调用重新传入 | 每次调用重新传入 | epoll_ctl 一次注册 |
| 用户→内核数据传递 | 每次传入集合 | 每次传入数组 | 注册变更经 `epoll_ctl`；`epoll_wait` 仍需把返回事件写入用户缓冲区 |
| 等待与结果获取 | 检查指定范围 | 检查传入数组 | 从 ready list 取至多 `maxevents` 个结果，不能笼统写成 O(1) |
| 就绪获取 | 扫描指定 fd 范围 | 扫描传入数组 | 返回事件至少要处理 O(k)，内部还有检查与同步成本 |
| 触发模式 | 仅水平触发 | 仅水平触发 | LT + ET |

# 回调机制详解

从 Linux 内核实现看，受监视对象状态变化时会触发相应唤醒路径并把引用加入 ready list；“回调驱动”是帮助理解实现的说法，不是用户态可依赖的 API 保证：

```
1. epoll_ctl(EPOLL_CTL_ADD, fd) 时：
   - 内核为 fd 在其驱动上注册回调函数 ep_poll_callback
   - 回调挂在 fd 的等待队列（wait queue）上

2. 当 fd 就绪（例如网卡收到数据）：
   - 驱动中断处理 → 数据到达 socket → socket 状态变为可读
   - 触发 ep_poll_callback:
     a. 将 epitem 加入 eventpoll.rdllist（就绪链表）
     b. 如果有进程阻塞在 epoll_wait，唤醒该进程

3. epoll_wait 返回：
   - 直接将 rdllist 中的事件拷贝到用户态 events 数组
   - 返回 k 项至少要处理 O(k)；内部检查和同步另有成本
```

# 就绪事件如何返回用户态

内核维护关注集合与就绪集合；epoll_wait 将就绪事件返回到用户提供的 events 缓冲区。epoll 不以 mmap 共享用户态/内核态事件区作为其机制——就绪事件经 copy_to_user 拷入用户空间，返回 k 项至少有 O(k) 的输出工作；内部检查、锁与并发使总成本不止这一项。

# 性能模型：关注集合与本次就绪数

```
场景：注册了很多连接，本轮只有少量 fd 就绪

select/poll: 每轮传入并检查关注集合，工作量随关注数量 n 增长
epoll:       关注集合保留在内核，返回至多 maxevents 个就绪项
             用户态处理 k 个返回事件至少需要 O(k) 工作

场景：100 个连接，50 个活跃

select/poll: 每轮仍需检查传入的关注集合
epoll:       本轮至多返回 50 个事件，用户态逐项处理
```

> [!tip]- **工程要点**
> epoll 通常适合关注 fd 多、每轮就绪比例低的事件循环，但没有通用的“超过 1000 必须改用 epoll”阈值。`epoll_wait` 仍需把本轮事件写入用户缓冲区，应用也要逐项处理；注册、修改、回调与锁争用都有成本。`select` 还受 `fd_set`/`FD_SETSIZE` 使用方式限制，不能把“百万 fd 的 select”当作可直接执行的对照实验。实际选型以目标平台的负载和 profile 为准。

关联：[epoll API and Trigger Modes (epoll API 与触发模式)](<./09-epoll API and Trigger Modes (epoll API 与触发模式).md>)

[epoll(7) Linux manual](https://man7.org/linux/man-pages/man7/epoll.7.html) · [epoll_wait(2) Linux manual](https://man7.org/linux/man-pages/man2/epoll_wait.2.html)

# 考察题目

## 1. 动手题

写一页实验记录：注册 N 个 fd、仅激活 K 个，比较 poll 与 epoll 的事件处理路径和耗时。

> [!note]- 验收要点
> 说明复杂度受注册、就绪数量和回调工作影响；不同负载下不宣称 epoll 恒定 O(1)。

## 2. 机制追问

为什么不能简单说 epoll 的所有操作都是 O(1)？

> [!note]- 参考答案
> 注册、删除和就绪处理都有数据结构与活跃连接成本；回调、用户态处理和数据拷贝也未消失。应按具体操作与负载比较 select/poll/epoll。

# 可复现实验：返回容量与就绪集合

创建三个就绪 pipe，但每次最多取一个事件。检查三次取到不同 fd；这展示返回批次限制，不证明内核任何操作的渐近复杂度，也不是性能基准。

```python
import os, select
pipes = [os.pipe2(os.O_NONBLOCK | os.O_CLOEXEC) for _ in range(3)]
ep = select.epoll()
try:
    for r, w in pipes:
        ep.register(r, select.EPOLLIN)
        os.write(w, b'x')
    seen = set()
    for _ in range(3):
        events = ep.poll(0, 1)
        assert len(events) == 1
        fd, flags = events[0]
        assert flags & select.EPOLLIN
        seen.add(fd)
    assert seen == {r for r, _ in pipes}
    print('ready=3 batch_limit=1 distinct=', len(seen))
finally:
    ep.close()
    for r, w in pipes:
        os.close(r); os.close(w)
```

反例：`maxevents=1` 时一次等待不等于返回所有就绪项；LT 未读尽可能在之后再次出现。多次等待的轮转是 Linux 文档描述的避免饥饿行为，不意味着并发变化下事件顺序固定。
