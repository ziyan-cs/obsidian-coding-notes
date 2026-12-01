---
study_stage: backlog
review_due:
tags: [topic/security, topic/systems]
---

> [!abstract] 本篇要点
> Linux 文件访问由路径解析、inode 元数据和用户/组/其他权限共同决定；软链接保存路径，硬链接增加同一 inode 的目录项。排查时要同时看身份、每级目录执行权限、环境变量与实际解析路径。

# Vim 使用

**本节要点：** Linux 文件系统层次结构、文件权限 rwx 与 chmod/chown、inode 与硬软链接

## 光标移动

| 操作 | 作用 |
|------|------|
| `w` / `b` | 跳到下/上一个单词开头 |
| `0` / `^` / `$` | 行首 / 首个非空字符 / 行尾 |
| `gg` / `5gg` / `Shift+G` | 文件首 / 第 5 行 / 文件尾 |
| `Ctrl+U` / `Ctrl+D` | 上/下翻半页 |

## 内容操作

| 操作 | 作用 |
|------|------|
| `dd` / `5dd` | 剪切当前行 / 后 5 行 |
| `d$` / `d0` | 剪切光标到行尾 / 行首 |
| `yy` / `5yy` | 复制当前行 / 后 5 行 |
| `p` / `P` | 粘贴到光标后 / 前 |
| `u` / `Ctrl+R` | 撤销 / 恢复撤销 |

⚠️ 编辑模式下 `Ctrl+S` 会卡住终端，用 `Ctrl+Q` 恢复。

## 查找与替换

```vim
/keyword        " 向下搜索（n 下一个，N 上一个）
?keyword        " 向上搜索

:%s/old/new/g   " 全局替换
:s/old/new/g    " 替换当前行
:%s/old/new/gc  " 逐个确认替换
```

## 行号

```vim
:set nu         " 显示行号
:set nonu       " 取消行号
:5              " 跳到第 5 行
```

## 文件操作

```vim
:w              " 保存
:wq / ZZ        " 保存并退出
:q!             " 强制退出不保存
:w newfile      " 另存为新文件
:e otherfile    " 打开另一个文件
```

## 多文件与分屏

```vim
vim file1 file2
:n              " 下一个文件
:N              " 上一个文件
:ls             " 列出所有打开的文件
:b filename     " 切换到指定文件

vim -o f1 f2    " 水平分屏（或 :sp）
vim -O f1 f2    " 垂直分屏（或 :vsp）
Ctrl+W → h/j/k/l   " 切换窗口
:q              " 关闭当前窗口
:qa             " 关闭所有窗口
```

# 环境变量

```bash
printenv         # 查看当前进程继承的环境变量；set 还会显示 shell 变量/函数
echo $PATH       # 命令搜索路径
echo $HOME       # 当前用户家目录
echo $USER       # 登录用户名
echo $PWD        # 当前目录
echo $SHELL      # 当前 Shell
echo $LANG       # 系统语言
echo $HOSTNAME   # 主机名
```

## 配置环境变量

```bash
vim /etc/profile

export APP_HOME=/opt/myapp          # 定义软件根目录
export PATH=$APP_HOME/bin:$PATH     # 将命令目录加入 PATH

source /etc/profile                 # 生效
echo $APP_HOME                      # 验证
```

# Linux 文件系统层级

```
/
├── bin/     → 基本命令（ls, cp, cat...）
├── sbin/    → 管理工具的历史位置；普通用户也可能运行，部分系统已合并到 /usr
├── etc/     → 系统配置文件
├── home/    → 用户家目录
├── root/    → root 用户家目录
├── var/     → 可变数据（日志 /var/log、缓存 /var/cache）
├── tmp/     → 临时文件（清理策略因系统而异，不保证重启清空）
├── proc/    → 内核与进程信息（虚拟文件系统）
├── dev/     → 设备文件
├── lib/     → 共享库 / 内核模块
├── usr/     → 用户程序与数据（/usr/bin, /usr/lib, /usr/local）
└── boot/    → 启动引导文件（内核 vmlinuz、initrd）
```

# 权限模型

## 权限表示

```
-rwxr-xr--  1  alice  dev  4096  May 1  main.cpp
 ↑↑↑↑↑↑↑↑↑      ↑     ↑
 │││└──┘└──┘    用户   组
 │││ 组权限 其他权限
 ││└─ 用户权限（rwx）
 │└─ 文件类型（- 普通文件，d 目录，l 软链接）
 └─ 第1位
```

| 类型 | 含义 |
|------|------|
| `-` | 普通文件 |
| `d` | 目录 |
| `l` | 软链接 |
| `c` | 字符设备 |
| `b` | 块设备 |

## rwx 权限详解

| 权限 | 对文件 | 对目录 |
|------|--------|--------|
| `r` (4) | cat/less 查看内容 | ls 查看文件名 |
| `w` (2) | vim 修改内容 | 创建/删除/重命名子项 |
| `x` (1) | 执行文件 | cd 进入目录 |
| `rx` (5) | — | ls -l 查看文件详情 |

## 修改权限

```bash
chmod 755 file        # rwxr-xr-x（数字法：r=4, w=2, x=1）
chmod u+x file        # 给所有者加执行权限（符号法）
chmod go-w file       # 去掉组和其他人的写权限

chown alice:dev file  # 修改所有者和所属组
chown alice file      # 仅修改所有者
chgrp dev file        # 仅修改所属组
chown -R alice dir/   # 递归修改目录
```

## umask 默认权限

`umask` 通过**位屏蔽**去掉创建时请求的权限，不是普通十进制减法。常见 shell 新文件基准为 `0666`、目录为 `0777`；例如 `umask 0022` 时分别得到 `0644` 和 `0755`，但应用也可以主动请求更窄权限。

```bash
umask                  # 查看当前值（通常是 022）
umask 022              # 临时修改（重启失效）

echo "umask 002" >> ~/.bashrc
```

## 特殊权限位

```bash
chmod u+s file        # SetUID：以文件所有者身份执行（如 /usr/bin/passwd）
chmod g+s dir/        # SetGID：目录下新文件继承目录的组
chmod +t dir/         # sticky：限制删除/重命名；文件所有者、目录所有者或特权者可操作

chmod 4755 file       # 4 = SUID
chmod 2755 dir/       # 2 = SGID
ls -ld /tmp            # 观察 sticky bit，通常显示为末位 t；不要为练习改系统目录权限
```

# inode 与目录项

inode 号在**同一文件系统内**标识文件对象，存储权限、大小、时间戳和数据块位置等元数据，不包含文件名（文件名存在目录项中）。多个硬链接可指向同一个 inode，跨文件系统不能仅凭 inode 数字相等判断是同一对象。

```bash
ls -i file           # 查看 inode 号
stat file            # 查看完整元数据
df -i                # 查看 inode 使用情况（inode 用完无法创建新文件）
```

# 硬链接 vs 软链接

| 特性 | 硬链接 | 软链接 |
|------|--------|--------|
| 指向 | inode | 路径字符串 |
| 跨文件系统 | ❌ | ✅ |
| 移除原路径后 | 仍可访问 | 若解析目标路径不再存在则失效 |
| 目录 | 不支持 | 支持 |
| 占用空间 | 增加目录项等元数据 | 保存目标路径，实际占用依文件系统而异 |

```bash
ln -s <src> <dst>    # 创建软链接
ln <src> <dst>       # 创建硬链接
```

# 可实测：硬链接与路径

以下在 Bash 子进程的临时目录中运行，不修改现有文件；需要 GNU `stat`。结束自动清理该目录。

```bash
bash -c 'set -eu; d=$(mktemp -d); trap '"'"'rm -rf -- "$d"'"'"' EXIT
printf x > "$d/original"
ln "$d/original" "$d/hard"
ln -s original "$d/soft"
stat -c "%i %h" "$d/original" "$d/hard"
rm "$d/original"
printf "hard="; cat "$d/hard"; printf "\n"
if test -e "$d/soft"; then echo soft=exists; else echo soft=dangling; fi'
```

预期两行 inode 相同且链接计数均为 2；删除原目录项后硬链接仍读出 `x`，相对软链接变为悬空。inode 数字因文件系统变化而变化。删除文件由父目录的写和搜索权限、sticky 位、ACL 等共同决定，不由文件自身的写位单独决定。

## 自测：环境与权限

服务启动后找不到交互 shell 中定义的变量，能否通过修改文件权限解决？

> [!note]- 答案
> 不能直接推断。未 export 的 shell 变量不会继承给子进程；即使已 export，服务管理器也未必继承交互环境。核对 unit 配置、有效 UID、工作目录和路径各级权限，再用错误信息区分缺变量与 EACCES。

# 考察题目

## 1. 动手题

创建两个用户权限不同的文件，分别以交互终端与服务用户读取；记录环境变量、工作目录和权限差异。

> [!note]- 验收要点
> 失败路径有明确 errno/退出码；不要通过全局放宽权限修复。

## 2. 机制追问

程序在终端能访问文件，作为服务启动却失败，先核对什么？

> [!note]- 参考答案
> 检查服务用户、工作目录、文件权限、环境变量与配置来源；相对路径和交互式 shell 初始化不应被当成服务的隐含前提。

## 3. 预测题

由目录所有者先执行以下准备，再由另一个无特权用户执行 cat（两用户均无 ACL 或特权绕过）：

```bash
mkdir -p a/b
chmod 700 a
touch a/b/f
chmod 644 a/b/f
cat a/b/f          # 能读吗？
```

再补第二个：

```bash
umask 027
touch newfile
stat -c '%a' newfile
```

先写预测，再验证。

> [!note]- 判分锚
> 第一问：读不到——目录 `a` 没有 `x` 就无法穿过路径解析，文件自身 644 不解决问题；答“能读，因为文件是 644”记 L2。第二问：`640`（`0666 & ~027`），要说明是位屏蔽不是减法。

## 4. 迁移题

把“路径上每一级目录都要有 x”这条规则用到服务排障：

1. 进程以 `www-data` 运行，静态文件在 `/srv/app/files`，文件 644、目录 755，但访问 404/403。除了权限，还要看什么？
2. 软链接指向的路径里若有一级目录缺 `x`，报错会出现在哪一步？

> [!note]- 判分锚
> 要提到：路径各级目录的 `x`、SELinux/AppArmor 之类的 MAC、以及软链接解析出来的真实路径；第 2 问要说出在**路径解析**阶段就失败，不是“文件不存在”这种笼统说法。只答“改 chmod 777”记 L1。
