---
study_stage: backlog
review_due:
tags: [topic/reliability, topic/systems]
---

# 文件系统与存储

> [!abstract] 本篇要点
> 沿"路径 → 目录项 → inode → 页缓存 → 块设备"这条链，分清名字与身份、内存与介质、调用成功与真正落盘。

`open` 把字符串变成可读写对象，`fsync` 把对象状态压到介质；两步之间隔着目录项缓存、inode、页缓存、块层与设备缓存。本篇逐层确认：这一层落实了什么，还没落实什么。

## 先看它接在哪

- [计算机系统总览](<./01-Computer System Overview (计算机系统总览).md>)：文件系统是存储层级里最靠应用的一层。
- [程序构建与执行](<./03-Program Build and Execution (程序构建与执行).md>)：可执行文件是被映射加载的文件。
- [存储层级与输入输出](<./04-Memory Hierarchy and IO (存储层级与输入输出).md>)：页缓存与设备队列的硬件背景。
- [虚拟内存、分页与分配](<./08-Virtual Memory Paging and Allocation (虚拟内存、分页与分配).md>)：文件页与匿名页共用页表。

## 名字、目录项与 inode 是三样东西

```text
路径 -> dentry（名字）-> inode（身份）-> page cache -> 块层 -> nvme0n1p6
```

VFS 统一 ext4、XFS、tmpfs 的接口，但四个对象生命周期不同：

| 对象 | 保存什么 | 共享关系 |
| --- | --- | --- |
| fd | 进程 fd 表里的下标 | `dup`/`fork` 后指向同一实例 |
| 打开实例 | 偏移、状态标志、引用计数 | `dup` 共享偏移 |
| dentry | 名字到 inode 的关联 | 内存缓存，可重建 |
| inode | 身份、权限、时间、数据映射 | 多个硬链接指向同一 inode |

文件名在目录项而非 inode，已打开的文件不再依赖原路径。本机实测：

```console
$ stat -c 'ino=%i nlink=%h size=%s' a.txt
ino=4640182 nlink=1 size=6
$ ln a.txt hard && ln -s a.txt soft && ls -li
4640182 -rw-rw---- 2 hermes hermes  6 a.txt
4640182 -rw-rw---- 2 hermes hermes  6 hard
4640183 lrwxrwxrwx 1 hermes hermes  5 soft -> a.txt
```

硬链接只新增目录项，inode 号不变、链接数加一，但不能跨文件系统（inode 号仅在本文件系统内唯一），也不能给目录建（会成环，且非特权用户被内核拒绝）。软链接是独立 inode，大小 5 正好是目标串长度，`blocks=0` 说明短目标内联在 inode 里，是 ext4 一类实现的选择而非 POSIX 要求；代价是多一次解析。

`unlink` 删的是目录项，空间回收要链接数为零且无任何打开引用：

```console
fstat before unlink: ino=4640182 nlink=2 size=6
fstat after unlink : ino=4640182 nlink=1 size=6
read back via fd  : b'hello\nafter-unlink\n'
```

日志轮转的经典现象由此而来：删名后进程仍能用旧 fd 写，`df` 不见空间下降，直到关闭 fd。`lsof +L1` 查这类文件；结论适用于本地 POSIX 文件系统，NFS 的 silly rename 细节不同。

## 路径解析与挂载

绝对路径从进程根、相对路径从当前工作目录、`openat(dirfd, ...)` 从指定目录开始；解析逐段：读目录项、查执行位、进下一层。

`..` 在挂载点处返回挂载点所在目录，不是被挂载文件系统的根——挂载等于把 dentry 覆盖为另一文件系统的根。符号链接展开上限 40 层（Linux），超出返回 `ELOOP`。

权限检查随遍历进行：进目录要执行位，列目录要读位，删文件要**所在目录**的写位与执行位，而非文件自身的写位。适用条件：`root` 与有 `CAP_DAC_OVERRIDE` 的进程可绕读/写/执行检查，但绕不过只读挂载和 `noexec`；sticky 目录（如 `/tmp`）只允许删自己的文件。

```console
$ mount | grep hermes
/dev/nvme0n1p6 on /var/lib/hermes type ext4 (rw,nosuid,relatime)
$ df -T /var/lib/hermes
文件系统       类型    1K的块      已用     可用 已用% 挂载点
/dev/nvme0n1p6 ext4 177151852 110723308 57356928   66% /var/lib/hermes
```

## 一次 read 与一次 write 各自停在哪

buffered I/O 走页缓存。`read` 命中就直接拷给用户空间，未命中则预读、提交 I/O、等数据进页缓存再拷出。`write` 通常只把数据拷进页缓存并标脏就返回，写盘交给后台回写（脏页比例、周期回写、内存压力）或显式 `fsync`。

刚写完 8 MiB 时 `filefrag` 报 `delalloc`，块尚未分配，数据只在内存。`mmap` 由缺页与脏页回写驱动，不提供事务性，`msync(MS_SYNC)` 才是落盘动作。

## 文件系统怎么把逻辑块映射到介质

教材的直接块加一/二/三级间接块，讲的是"用索引结构把逻辑偏移翻译成物理块"这一思想，对应 ext2/ext3，不是 ext4 布局。ext4 默认用 extent：一段连续逻辑块区间映射到一段连续物理块。

```console
$ sync && filefrag -v big.bin | head -6
 ext:     logical_offset:        physical_offset: length:   expected: flags:
   0:        0..    1023:    4896768..   4897791:   1024:
   1:     1024..    2047:    9545728..   9546751:   1024:    4897792: last,eof
big.bin: 2 extents found
```

8 MiB 落成两段各 4 MiB 区间，第二段起点跳到 9545728 而非紧接第一段：逻辑连续，物理已碎片化。extent 的价值就是以少量定长记录覆盖大段区间，不必每块存指针。

ext4 还把空间划成块组，每组自带 inode 表与两个位图，分配器倾向 inode 与数据同组。XFS 用分配组加 B+ 树，Btrfs 用写时复制树，tmpfs 没有磁盘布局——"如何定位数据"必须按实现回答。

## 崩溃一致性：日志、顺序与 fsync 的边界

一次 `rename` 牵动新数据块、inode、两个目录项和若干位图，掉电会只完成一部分。对策是日志：事务记录先顺序写入日志区，提交块是原子提交点，之后 checkpoint 回主结构；恢复只重放已提交事务。

顺序最易误解。ext4 默认的 `data=ordered` 让数据块先于元数据提交，避免崩溃后元数据指向没写过的旧块；但这是 ext4 特定挂载模式的行为，`data=writeback`、`data=journal`、XFS、Btrfs 与无日志的 ext2 保证各不相同。

`fsync(fd)` 的承诺要划边界：

- 承诺：该 inode 的数据与检索所需元数据到达设备，并发出缓存刷新。
- 不承诺：目录项。新建、`unlink`、`rename` 后要额外 `fsync` 目录 fd。
- 不承诺：设备守规矩。盘上写缓存无掉电保护、RAID 卡没开写透、虚拟磁盘忽略 flush，都能让"已 fsync"的数据消失。
- 不承诺：其他文件、挂载点、进程的写入顺序。

`rename` 在同一文件系统内提供原子替换（跨设备返回 `EXDEV`），那是命名空间的原子性，不是持久性。可靠替换四步：

```python
fd = os.open("cfg.tmp", os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o644)
os.write(fd, data)
os.fsync(fd)                       # 数据与 inode 落盘，避免换成空文件
os.close(fd)
os.rename("cfg.tmp", "cfg.conf")   # 同文件系统内原子换名
os.fsync(dirfd)                    # 目录项落盘，否则可能回到旧名字
```

本机三步都返回成功。数据库不依赖它做事务，而是自写 WAL、自定恢复点；文件系统日志只保证元数据结构自洽，不保证应用层多条写入的组合原子性。

## 从磁盘到 NVMe

机械盘瓶颈是寻道与旋转延迟，SSTF、SCAN 在单队列时代有意义。SSD 无机械寻道，但仍有擦除块、FTL、垃圾回收、写放大与尾延迟；NVMe 在此之上把协议做成多队列。

NVMe 用队列对：主机写提交队列，按 doorbell 通知控制器，控制器完成后写完成队列并中断。命令定长 64 字节，数据用 PRP 或 SGL 做 DMA，队列深度可达数万，可每 CPU 一对队列避免单锁；blk-mq 把这套结构暴露到块层。

```console
$ cat /sys/block/nvme0n1/queue/nr_requests
255
$ cat /sys/block/nvme0n1/queue/scheduler
[none] mq-deadline kyber
```

`none` 表示排序交给设备内部并行处理，NVMe 上常见；机械盘上 `mq-deadline` 仍有意义。

### 文件索引与故障实验

传统直接块及多级间接块是理解索引的模型；现代 ext4 通常用 extent 表示连续逻辑块范围，不应当作固定的三级间接块布局。可在临时目录打开文件、`unlink` 后通过已有 fd 继续读写，再关闭并观察：名称消失不等于已打开对象立即消失。崩溃一致性要在目标文件系统与设备上按故障模型测试，`rename` 的命名原子性不等于持久化。

## 必须记住的结论

1. 名字在目录项，身份在 inode；硬链接加名字，软链接存路径。
2. fd 指向打开实例，打开实例指向 inode，路径消失不影响读写；链接数归零且无引用才回收空间。
3. `write` 成功只代表进了页缓存；落盘要 `fsync` 文件，命名持久化还要 `fsync` 目录。
4. `rename` 只保证同文件系统内原子替换，不保证持久。
5. 日志保证已提交事务可重放，不等于每次 `write` 都安全。
6. 介质决定瓶颈：机械盘看寻道，NVMe 看队列与写放大。

> [!warning] 常见误区
> - "write 返回成功就是写进磁盘了。" 数据多半只在页缓存，掉电会丢。
> - "fsync 文件就够了。" 新建或改名后目录项还在内存。
> - "rename 是原子的，断电也安全。" 原子性只描述名字切换的可见性。
> - "ext4 用间接块寻址。" 那是 ext2/3 的模型，ext4 默认 extent，混用会算错元数据开销。
> - "SSD 没有寻道，顺序 I/O 无所谓。" 顺序写减少写放大，随机小写仍拖高尾延迟。

## 练习

1. 建一个文件并做硬链接、软链接：`stat` 里哪些字段相同、哪些不同？`unlink` 原文件后，两者各自还能否打开？
2. 用"写 tmp、`fsync` 文件、`rename`、`fsync` 目录"替换配置。省略第一步的 `fsync` 会怎样？省略最后一步呢？
3. NVMe 上顺序写达到 2 GB/s，改成 4K 随机写后 IOPS 远低于标称。列出至少三个要先排除的因素。

> [!note]- 参考答案（第 1 题）
> 硬链接与原文件 inode 号、权限、大小、时间全同，链接数变 2；软链接是另一 inode，大小等于目标路径长度。`unlink` 后硬链接仍可打开，软链接成悬空，`open` 返回 `ENOENT`。

> [!note]- 参考答案（第 2 题）
> 省略文件 `fsync`：`rename` 可能先于数据落盘生效，崩溃后得到零长度或旧内容的目标文件，典型故障是配置被清空。省略目录 `fsync`：数据安全但名字没落盘，崩溃后还是旧文件。前者防数据，后者防名字。

> [!note]- 参考答案（第 3 题）
> 依次排查：介质与设备（写放大、GC、限速）、队列与调度（`nr_requests`、调度器、单线程提交导致深度不足）、文件系统（`O_DIRECT` 与对齐、extent 碎片、是否每次写都 `fsync`）。标称 IOPS 多对应高队列深度与多线程。

## 参考资料

- `man 2 open`、`man 2 fsync`、`man 2 write`、`man 2 rename`（Linux man-pages 6.x）
- POSIX.1-2017：`open()`、`fsync()`、`rename()` 的原子性与持久性条款
- Linux 内核文档 `filesystems/vfs.html`、`path-lookup.html`、`filesystems/ext4/`
- Linux 内核文档 `block/` 中 blk-mq 多队列设计
- NVM Express Base Specification 2.0：队列对、提交/完成队列、PRP/SGL
- 实测环境：Linux 6.18.57，ext4，`/dev/nvme0n1p6`

### 原文依据与学习路径

- [Linux Virtual File System](https://docs.kernel.org/filesystems/vfs.html)
- [Linux pathname lookup](https://docs.kernel.org/filesystems/path-lookup.html)
- [Linux ext4 documentation](https://docs.kernel.org/filesystems/ext4/index.html)
下一步：[10-Synchronization Primitives (同步原语)](<./10-Synchronization Primitives (同步原语).md>)
