---
study_stage: backlog
review_due:
tags: [language/python, topic/data-processing, topic/resource-management]
---

> [!abstract] 本篇要点
> 用 `pathlib` 表达路径，用 context manager 保证关闭文件，用 `json`/`csv` 做显式的输入校验和输出格式。

> [!warning] 写文件是有副作用的操作
> 只要脚本会覆盖、移动或批量生成文件，就应让目标路径可见、先提供 `--dry-run`，并在真正替换前校验输出。不要把“能写入”误当作“写入正确”。

```python
from pathlib import Path
import json

def load_config(path: Path) -> dict:
    with path.open(encoding="utf-8") as f:
        data = json.load(f)
    if not isinstance(data, dict):
        raise ValueError("config root must be an object")
    return data
```

# 路径与文件规则

- 路径使用 `Path` 和 `/` 拼接，不手写 `\\` 或 `/`。
- `with path.open(...)` 确保异常时也关闭文件。
- 文本显式写 `encoding="utf-8"`；CSV 使用 `newline=""`。
- 不要直接覆盖重要输出：先写临时文件，验证后替换；批处理先提供 `--dry-run`。

# 路径解析与目录边界

相对路径相对于当前工作目录（CWD），而不是源码文件位置。CLI 应从参数或配置接收输入根目录；随包发布的只读资源使用 `importlib.resources`，不要依赖 `__file__` 拼出开发机目录结构。

处理用户提供的路径时，先明确允许访问的根目录。`resolve()` 后检查目标仍位于允许根下，防止 `..` 或符号链接越界。检查和使用之间仍可能发生 TOCTOU 竞争；安全敏感操作应使用操作系统提供的目录句柄、权限或隔离边界，而不是只做字符串前缀判断。

# 文本、字节与数据格式

文本是 Unicode 字符序列，文件和网络上传输的是 bytes；编码负责两者转换。打开文本文件显式指定 `encoding="utf-8"` 和合适的 `errors` 策略。遇到未知编码时应识别来源或拒绝，不能随意忽略损坏字节。

JSON 只有 object、array、string、number、boolean 和 null 等数据类型。解析成功只证明语法合法，业务仍需检查必填字段、类型、范围、枚举和未知字段。CSV 没有统一 schema，数字、时间和空值默认都是文本，需要显式转换。

日期时间应区分 naive 与 timezone-aware。跨系统存储和传输优先使用带时区的 ISO 8601 时间或 UTC 时间戳，并保留业务时区用于展示。不要把本地墙上时间直接当作全局顺序；夏令时切换会产生重复或不存在的本地时间。

# 原子写入与并发边界

重要文件不要直接覆盖。先在目标目录的临时文件写入、flush，按需要同步到磁盘，验证后使用 `Path.replace()` 替换目标。是否具备原子替换语义取决于文件系统与平台；即使原子，也不保证断电持久性，更不能协调多个 writer 的业务冲突。

```python
from pathlib import Path
from tempfile import NamedTemporaryFile

def replace_text(target: Path, content: str) -> None:
    target.parent.mkdir(parents=True, exist_ok=True)
    temporary: Path | None = None
    try:
        with NamedTemporaryFile(
            "w", encoding="utf-8", dir=target.parent, delete=False
        ) as stream:
            temporary = Path(stream.name)
            stream.write(content)
            stream.flush()  # 让写入错误尽量在替换前暴露
        temporary.replace(target)
    finally:
        if temporary is not None:
            temporary.unlink(missing_ok=True)  # 替换成功后路径已不存在
```

真实工具还要在异常时清理临时文件，并按风险决定备份、权限继承和 fsync。批量修改先生成变更计划，检测重名和越界，再执行；中途失败时报告已完成和未完成项目，使重跑保持幂等。

# 大文件与流式处理

`read_text()` 会把完整文件放入内存。大日志按行迭代，二进制大对象按块读取。流式只限制输入缓冲；若把每个唯一用户都放入 dict，聚合状态仍可能耗尽内存。此时需要限制维度、分区、外部排序或数据库。

# 动手验证

实现 `update_config.py <path>`：读取并校验 JSON 配置，`--dry-run` 展示差异；正式写入时先在目标目录创建临时文件，再替换原文件。测试非法 JSON、目标目录不存在和写入中断，确认旧文件仍可读取、临时文件被清理。若再扩展为日志汇总，应逐行处理并对聚合维度设上限。

# 实操：校验、CSV 和带时区时间

读取是“字节解码 → 解析 → 业务校验”三层：格式正确不代表端口或日期符合业务。以下在临时目录运行，不覆盖用户文件；CSV 每列默认仍是字符串，`fromisoformat` 的输入须带偏移才是 aware。

```python
import csv
from datetime import datetime, timezone
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "events.csv"
    with path.open("w", encoding="utf-8", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=["at", "count"])
        writer.writeheader()
        writer.writerow({"at": "2025-01-02T08:00:00+08:00", "count": "2"})
    with path.open(encoding="utf-8", newline="") as f:
        row = next(csv.DictReader(f))
    at = datetime.fromisoformat(row["at"])
    assert at.utcoffset() is not None
    assert at.astimezone(timezone.utc).isoformat() == "2025-01-02T00:00:00+00:00"
    assert int(row["count"]) == 2
    print("csv and time: ok")
```

路径边界的常用检查是 `candidate.resolve().is_relative_to(root.resolve())`，不要用字符串前缀（`/data2` 不是 `/data` 子目录）；它仍不能消除检查与打开之间的竞态。`replace_text` 替换的是目录项，新文件的权限和属主未必与原文件相同，不能当作保留元数据的实现；`flush` 也不等于 `fsync`。

# 考察题目

## 1. 实现：配置读取与异常链

实现 `load_port(path: Path) -> int`：读取 UTF-8 JSON，根对象必须包含整数 `port`，范围 1..65535。文件读取、文本解码和 JSON 解析失败均转换为 `ConfigError` 并保留原始异常链；字段错误也抛 `ConfigError`。测试缺字段、`port=0`、`port=True`。

> [!note]- 参考实现
> ```python
> import json
> from pathlib import Path
>
> class ConfigError(Exception):
>     pass
>
> def load_port(path: Path) -> int:
>     try:
>         data = json.loads(path.read_text(encoding="utf-8"))
>     except (OSError, UnicodeError, json.JSONDecodeError) as exc:
>         raise ConfigError("cannot load config") from exc
>     if not isinstance(data, dict):
>         raise ConfigError("config root must be an object")
>     port = data.get("port")
>     if type(port) is not int or not 1 <= port <= 65535:
>         raise ConfigError("port must be an integer in 1..65535")
>     return port
> ```
> CLI 入口决定错误展示和退出码；此函数只转换它能解释的读取与数据异常。

## 2. 机制追问

写 JSON 文件时进程中途退出，如何避免原文件变成半截？

> [!note]- 参考答案
> 先在同目录临时文件写入并按需要 flush/fsync，再原子替换；还要处理编码、时间格式和目录持久性，不能把 rename 等同于所有环境的完整持久化保证。
