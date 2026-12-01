---
study_stage: backlog
review_due:
tags: [topic/systems]
---

> [!abstract] 本篇要点
> Shell 将程序、参数、重定向和管道组合成可重复的文本处理流程；先确认命令的输入输出与退出码，再处理引号、空白、通配符和失败传播。脚本能运行不等于可靠，还要做到可重入、可观察并对异常退出。

> [!warning] 示例中的 `<file>`、`<dir>`、`<src>` 等是占位符，不是可原样执行的命令。复制前换成确认过的真实路径；尤其不要把未解析的变量直接传给删除命令。

# 命令查询与文件操作

```bash
which <cmd>          # 查找命令的 PATH 路径
type <cmd>           # 判断命令类型：builtin（Shell 内置）或 external（外部二进制）
  # builtin: cd, help, type, echo, export（Shell 自带，当前进程执行）
  # external: ls, cat, find, date（外部程序；一般在子进程中执行，也可能由 exec 直接替换 shell）

help <cmd>           # 查看内置命令帮助
<cmd> --help         # 查看外部命令帮助
man <cmd/config>     # 查看命令/配置文件手册（纯文本，快速查参数）
info <cmd/tool>      # 查看 GNU 工具详细文档（结构化，超详细）
```

## 文件与目录操作

### 路径与导航

```bash
pwd                  # 查看当前绝对路径
cd                   # 进入家目录
cd ~                 # 进入家目录
cd <dir>             # 切换至指定目录
cd -                 # 返回上一个目录
cd ..                # 回到上一级目录
```

### 列出目录内容

```bash
ls                   # 读取目录 inode，列出子项
ls -lh               # 列表显示，人类可读大小
ls -a                # 显示所有文件（含隐藏文件）
ls -t                # 按修改时间排序（最新在前）
ls -S                # 按文件大小排序（最大在前）
ls -R                # 递归子目录

tree                 # 树形结构展示目录
tree -L 2            # 指定递归深度
tree -d              # 仅显示目录
tree -I "node_modules" # 排除指定目录
```

### 创建与删除

```bash
mkdir <dir>          # 创建单级目录
mkdir -p a/b/c       # 递归创建多级目录
touch <file>         # 创建空文件 / 更新文件时间戳
```

### 复制、移动、删除

```bash
cp <src> <dst>       # 复制文件
cp -r <src> <dst>    # 递归复制目录
cp -f <src> <dst>    # 强制覆盖

mv <src> <dst>       # 移动 / 重命名文件或目录

rm <file>            # 删除文件
rm -r <dir>          # 递归删除目录
rm -f <file>         # 强制删除（不提示）
rm -rf <dir>         # 递归强制删除（危险！）
```

### 链接

```bash
ln -s <src> <dst>    # 创建软链接（快捷方式，可跨文件系统，支持目录）
ln <src> <dst>       # 创建硬链接（同一 inode 的另一目录项，不是独立备份）

rm -- <link_dst>     # 删除软链接本身；先用 ls -l 确认目标
```

## 文件内容查看

```bash
cat <file>           # 全量输出文件内容
cat -n <file>        # 显示行号

more <file>          # 分页查看（q 退出）
less <file>          # 分页查看（功能更强）
  # ↑/↓：上下滚动  PageUp/PageDown：翻页
  # g：跳到开头  Shift+G：跳到末尾
  # /keyword：向下搜索（n 下一个，N 上一个）
  # ?keyword：向上搜索
  # q：退出

head -n 20 <file>    # 显示前 20 行（默认 10 行）
tail -n 20 <file>    # 显示后 20 行（默认 10 行）
tail -f <file>       # 实时追踪文件末尾（查看日志常用）

echo "text"          # 控制台输出
echo "text" > file   # 重定向写入（覆盖）
echo "text" >> file  # 重定向追加

wc <file>            # 统计行数 + 单词数 + 字节数
wc -l <file>         # 仅行数
wc -w <file>         # 仅单词数
wc -c <file>         # 仅字节数
wc -L <file>         # 显示最长行的长度
```

# 查找与文本处理

## find — 文件查找

```bash
find <dir> -name "*.cpp"      # 按文件名查找
find <dir> -type f             # 只查文件（f），目录（d）
find <dir> -mtime -1           # 最近 1 天修改的文件
find <dir> -size +100M         # 大于 100MB 的文件
find <dir> -user alice         # 按所有者查找
find <dir> -name "*.o" -delete # 查找并删除
```

## locate — 快速数据库查找

```bash
updatedb                      # 更新文件名数据库
locate <file>                 # 基于预建数据库快速查找
```

## grep — 文本搜索

```bash
grep <pattern> <file>         # 在文件中搜索
grep -n <pattern> <file>      # 显示匹配行号
grep -i <pattern> <file>      # 忽略大小写
grep -r <pattern> <dir>       # 递归搜索目录
grep -v <pattern> <file>      # 反向匹配（显示不包含的行）
grep -c <pattern> <file>      # 仅统计匹配行数

grep "^start" <file>          # 以 start 开头
grep "end$" <file>            # 以 end 结尾
grep "." <file>               # 匹配任意单个字符
grep "a*" <file>              # 匹配 a 出现 0 次或多次
```

## sort / uniq — 排序与去重

```bash
sort <file>                   # 按行排序
sort -n <file>                # 按数字大小排序
sort -r <file>                # 倒序
sort -k 2 <file>              # 按第 2 列排序
sort -t ',' <file>            # 指定分隔符

uniq <file>                   # 合并相邻重复行；全局去重通常先排序
uniq -c <file>                # 显示重复次数
uniq -d <file>                # 只显示重复行
uniq -u <file>                # 只显示不重复行
```

## awk — 按列处理

```bash
awk '{print $1}' <file>       # 输出第 1 列（默认空格分隔）
awk -F ',' '{print $1,$3}'    # 指定逗号分隔符，输出第 1、3 列
awk '{sum+=$1} END {print sum}' # 计算第 1 列总和

  # $0：整行内容  $1~$N：第 N 列  $NF：最后一列
  # NR：当前行号  NF：当前行字段数
  # BEGIN{}：处理前执行  END{}：处理后执行
```

## sed — 流编辑器

```bash
sed 's/old/new/g' <file>      # 全局替换（不改原文件）
sed -i 's/old/new/g' <file>   # 直接修改文件（慎用）
sed '/pattern/d' <file>       # 删除匹配行
sed -n '5,10p' <file>         # 打印第 5-10 行
```

## cut / tr / xargs

```bash
cut -d ',' -f 1,3 <file>      # 按逗号分隔，提取第 1、3 列
cut -c 1-5 <file>             # 按字符位置提取

tr 'a-z' 'A-Z' < <file>       # 小写转大写
tr -d '\n' < <file>           # 删除换行符
tr -s ' ' < <file>            # 压缩连续空格

xargs -n 1 < <file>           # 默认按空白及引号解析，不保证每行一个参数
find . -name "*.tmp" -print0 | xargs -0 -r printf "%s\n"  # 先安全预览；GNU xargs
xargs -I {} cp {} /backup/    # 用 {} 作占位符
```

# 压缩与系统信息
## 压缩与解压

### tar

```bash
tar -cvf archive.tar <dir>       # 打包不压缩
tar -xvf archive.tar             # 解包

tar -zcvf archive.tar.gz <dir>   # 打包 + gzip 压缩
tar -zxvf archive.tar.gz         # 解压
tar -zxvf archive.tar.gz -C /dst # 解压到指定目录
tar -ztvf archive.tar.gz         # 查看包内文件（不解压）

tar -jcvf archive.tar.bz2 <dir>  # 打包 + bzip2 压缩
tar -jxvf archive.tar.bz2        # 解压
```

> **注意**：`-f` 的参数是压缩包名；组合短选项时将 `f` 放在最后，紧接包名。跨平台优先用 `.tar.gz` 或 `.zip`。

### gzip / bzip2 / zip

```bash
gzip <file>                    # 压缩单个文件（默认删除原文件）
gzip -k <file>                 # 压缩并保留原文件
gunzip <file>.gz               # 解压

zip -r archive.zip <dir>       # 递归压缩
unzip archive.zip              # 解压到当前目录
unzip archive.zip -d /dst      # 解压到指定目录
unzip -l archive.zip           # 只查看压缩包内容
```

## 系统信息

```bash
date                           # 当前完整时间
date "+%Y-%m-%d %H:%M:%S"      # 自定义格式
sudo date -s "2026-06-03 12:00:00"  # 设置时间
hwclock -w                     # 系统时间写入硬件

uptime                         # 系统运行时长 + 用户数 + 平均负载

ifconfig                       # 查看网卡信息（旧）
ip addr                        # 查看网卡信息（新，推荐）
ip link                        # 查看网卡启用状态

history                        # 命令历史
history 10                     # 最近 10 条
history -c                     # 清空历史 ⚠️
!!                             # 重复上一条命令
!5                             # 执行编号 5 的命令
```

### 常用快捷键

| 快捷键 | 作用 |
|--------|------|
| `Tab` | 命令/文件名补全 |
| `Ctrl + C` | 终止当前进程 |
| `Ctrl + Z` | 后台挂起当前进程 |
| `Ctrl + D` | 退出当前 Shell |
| `Ctrl + L` | 清屏 |
| `Ctrl + A` / `Ctrl + E` | 跳到行首 / 行尾 |
| `Ctrl + U` / `Ctrl + K` | 删除光标前 / 后所有字符 |
| `Ctrl + R` | 搜索历史命令 |
| `Ctrl + S` | ⚠️ 会卡住终端（用 `Ctrl + Q` 恢复） |

# 重定向与管道

```bash
cmd > file           # 标准输出重定向（覆盖）
cmd >> file          # 标准输出重定向（追加）
cmd 2> err.log       # 标准错误重定向
cmd > out.log 2>&1   # 标准输出和错误合并重定向
cmd > /dev/null      # 丢弃标准输出；标准错误仍保留

cmd1 | cmd2          # 管道：cmd1 的输出作为 cmd2 的输入
cmd | tee file       # 同时输出到终端和文件
```

# Shell 脚本基础

## 脚本结构与执行

```bash
#!/bin/bash                    # shebang，必须第一行
#!/usr/bin/env bash            # 更通用的写法

set -euo pipefail              # 严格模式：出错即停、未定义变量报错、管道失败报错
```

## 变量

```bash
name="world"
readonly year="2026"           # 只读变量
local tmp=$1                   # 局部变量（函数内使用）

echo "Hello, ${name}!"         # 推荐加 {} 避免歧义
echo $name                     # 简单引用可省略 {}

dt=$(date)                     # 推荐
dt2=`date`                     # 旧写法，不推荐
```

## 特殊变量

```bash
$0       # 脚本自身文件名
$1 ~ $9  # 位置参数（${10} 获取第 10 个参数）
$#       # 参数个数
$@       # 用 "$@" 时，每个位置参数保持为独立参数
$*       # 用 "$*" 时，以 IFS 首字符连接成一个参数
$?       # 上一条命令退出码（0=成功，非0=失败）
$$       # 当前脚本 PID
$!       # 上一个后台进程 PID
```

## 条件判断

```bash
[[ "$str" == "hello" ]]        # 相等
[[ -z "$str" ]]                # 为空
[[ -n "$str" ]]                # 非空

(( a > 1 ))                    # >, >=, <, <=, ==, !=
(( a > b && a > c ))           # 支持 && 和 ||

[[ "$a" -eq "$b" ]]            # -eq, -ne, -gt, -lt, -ge, -le

[[ -e "$path" ]]               # 存在（文件或目录）
[[ -f "$path" ]]               # 是普通文件
[[ -d "$path" ]]               # 是目录
[[ -x "$file" ]]               # 可执行
[[ -r "$file" ]]               # 可读
```

## 控制流程

```bash
if (( $# < 2 )); then
    echo "Usage: $0 <arg1> <arg2>"
    exit 1
fi

for i in "$@"; do
    echo "$i"
done

for (( i=0; i<=100; i++ )); do
    ((sum += i))
done

while (( cnt <= 5 )); do
    echo "Count: $cnt"
    ((cnt++))
done

case $1 in
    "start") echo "Starting...";;
    "stop")  echo "Stopping...";;
    *)       echo "Unknown: $1";;
esac
```

## 函数

```bash
function greet() {
    local name=$1              # local 限制变量作用域
    echo "Hello, $name"
}

add() {
    local a=$1 b=$2
    echo $((a + b))            # 通过 echo 返回结果
}

result=$(add 3 5)
greet "Alice"
```

## 数值运算

```bash
result=$(((2 + 3) * 4))

result=$(expr 2 + 3)

let "result = (2 + 3) * 4"
```

## 输入输出

```bash
read -p "Enter name: " name           # 带提示符
read -t 10 -p "Enter number: " num    # 10 秒超时

```

> [!tip]- **工程要点**：
> - 可将 `set -euo pipefail` 作为防护网，但关键步骤仍需显式检查与错误信息
> - 变量引用始终加双引号 `"$var"` 防止分词问题
> - `[[ ]]` 是 Bash 条件语法，支持模式匹配与正则；需要 POSIX `sh` 时使用 `[ ]`
> - `$(( ))` 是最推荐的整数运算方式

## 先建立 Shell 执行模型

Shell 的难点不是记住命令，而是理解一行文本如何变成进程、参数和数据流。可以按以下顺序阅读一条命令：

```text
source text
   -> parsing / expansion / quoting
   -> argv + redirections
   -> processes connected by pipes
   -> exit status observed by the parent shell
```

- **引用（quoting）**决定空格、通配符和 `$` 是否仍具有特殊含义。
- **展开（expansion）**可能把一个词变成零个、一个或多个参数。
- 管道 `a | b` 传递的是字节流；它不会自动传递结构化对象，也不会让 `b` 知道 `a` 的记录边界。
- 退出状态是自动化的控制接口：通常 `0` 表示成功，非 `0` 表示某类失败，但具体含义应查命令文档。

```bash
name='report 2026.txt'
printf '%s\n' "$name"       # 一个参数
printf '%s\n' $name         # 被词拆分为两个参数；通常不是想要的行为
```

## 安全地组合命令

### 文件名不是普通文本行

文件名可以包含空格、换行和前导 `-`。因此不要用 `for f in $(find ...)` 处理未知文件集合。优先使用工具原生的 `-exec`，或 NUL 分隔协议：

```bash
find . -type f -name '*.log' -print0 |
while IFS= read -r -d '' file; do
    printf '%s\n' "$file"
done
```

将用户输入作为参数传递，不要拼接后交给 `eval`；删除、覆盖和批量移动前先输出将要操作的目标，并使用测试目录做演练。

### `set -euo pipefail` 不是错误处理器

它适合许多非交互脚本作为防护网，但不能替代显式处理：`set -e` 在条件测试、逻辑连接、子 Shell 与不同 Shell 实现中有上下文规则；`pipefail` 会改变管道整体状态；`-u` 也会影响可选变量。关键步骤应主动检查并给出可诊断信息：

```bash
if ! output=$(important_command 2>&1); then
    printf 'important_command failed: %s\n' "$output" >&2
    exit 1
fi
```

跨机器脚本先确定解释器与兼容范围：需要 Bash 特性就写 `#!/usr/bin/env bash`，不要声称是 POSIX `sh`。

## 调试与质量检查

- `bash -n script.sh`：只做语法检查。
- `bash -x script.sh`：打印展开后的执行轨迹；注意输出可能含密钥。
- `shellcheck script.sh`：发现未引用变量、不可移植写法和常见陷阱。
- `command -v tool`：验证依赖命令是否存在。
- `trap`：清理临时文件或在退出时记录上下文，但信号处理函数应保持简单。

```bash
tmp_dir=$(mktemp -d)
cleanup() { rm -rf -- "$tmp_dir"; }
trap cleanup EXIT
```

## 学完后应能完成

给定一个会批量读取日志、筛选字段并生成报告的脚本，你应能说明每一步的输入输出、正确处理带空格文件名、保留失败退出码，并用 `shellcheck` 与小型样例验证。命令速查只解决“工具叫什么”，执行模型才能解决“为什么脚本在边界条件下出错”。

## 参考资料

- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [ShellCheck Wiki](https://www.shellcheck.net/wiki/)
- [POSIX Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html)

# 可实测：管道状态与引用

在 Bash 中运行，不创建文件；第一组展示默认管道只报告末段，第二组开启 `pipefail`。后者取最右侧非零状态，而不是永远取第一段。

```bash
bash -c 'false | true; printf "default=%s\n" "$?"'
bash -o pipefail -c 'false | true; printf "pipefail=%s\n" "$?"'
name='a b'; printf '<%s>\n' "$name"
```

预期依次为 `default=0`、`pipefail=1`、`<a b>`。反例 `printf '<%s>\n' $name` 会在默认 IFS 下变成两个参数；若内容含通配符还可能发生路径名展开。`grep` 无匹配返回 1，并不总是故障，须按业务区分。

## 自测：管道错误传播

`false | true` 在默认 Bash 下为什么成功？开启 pipefail 后呢？

> [!note]- 答案
> 默认返回末段 true 的 0；pipefail 返回最右非零状态，这里是 false 的 1。保存 `$?` 要紧接命令，否则下一条命令会覆盖它。

# 考察题目

## 1. 动手题

写脚本查找最近修改的日志并统计错误行；让查找命令失败，确认脚本返回非零状态。

> [!note]- 验收要点
> 正确引用路径，处理空结果与空格；`pipefail` 或逐段状态检查捕获前段失败。

## 2. 机制追问

管道最后一条命令成功，前面的查找失败，脚本为什么仍可能返回成功？

> [!note]- 参考答案
> shell 默认可能只返回管道最后一段状态；需要明确 pipefail 或逐段检查，并正确引用文件名与变量，避免空格和特殊字符破坏命令。

## 3. 预测题

```bash
printf 'b\na\nb\n' > f
uniq f | wc -l
sort f | uniq | wc -l
false | true
echo $?
```

先写下四个输出，再在终端验证。

> [!note]- 判分锚
> `uniq` 只合并**相邻**重复行，所以第一条是 3，第二条是 2；`false | true` 的 `$?` 是 0——管道退出码默认取最后一个命令的。答“uniq 会全局去重”或“`$?` 是 1”都记 L2。

## 4. 迁移题

CI 里写了 `npm test | tee build.log`，测试失败但流水线是绿的。

1. 失败为什么没传出去？
2. 两种修法分别改哪里（一种改 shell 选项，一种改取值方式）？

> [!note]- 判分锚
> `tee` 成为管道最后一个命令，退出码来自 `tee`；修法是 `set -o pipefail` 或用 `${PIPESTATUS[0]}` 取值。只答“加 `set -e`”不算——`set -e` 不看管道中间，除非同时开 `pipefail`。
