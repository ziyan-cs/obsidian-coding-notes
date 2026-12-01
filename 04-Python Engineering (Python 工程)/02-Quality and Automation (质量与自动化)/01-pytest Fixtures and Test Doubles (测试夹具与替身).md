---
study_stage: backlog
review_due:
tags: [language/python, topic/testing]
---

> [!abstract] 本篇要点
> pytest 测试行为而不是打印结果；对文件、时间、网络等外部依赖，用临时目录或 test double 控制输入。

# 命令与规则

```text
python -m pytest
python -m pytest -q
```

- 测试命名 `test_*.py`；每个 test 只验证一个可读行为。
- 使用 `tmp_path`，不要把真实 Vault、下载目录或用户文件当测试夹具。
- HTTP 层使用 mock/fake 或本地测试 server，避免单元测试依赖互联网。
- 失败断言要包含实际值和期望值，便于定位。

# Fixture 只负责准备条件

```python
import json
from pathlib import Path

import pytest

def load_config(path: Path) -> dict[str, object]:
    try:
        value = json.loads(path.read_text(encoding="utf-8"))
    except json.JSONDecodeError as exc:
        raise ValueError("invalid JSON") from exc
    if not isinstance(value, dict):
        raise ValueError("config root must be an object")
    return value

def test_loader_rejects_bad_json(tmp_path: Path) -> None:
    config = tmp_path / "config.json"
    config.write_text("{bad", encoding="utf-8")
    with pytest.raises(ValueError, match="invalid JSON"):
        load_config(config)
```

`tmp_path` 为每个测试提供独立临时目录，不会污染真实文件。fixture 应只建立可复用前置条件；断言仍写在 test 内，使读者一眼能看出该案例的行为契约。mock 用在不可控边界（HTTP、时钟、支付）而不是为了检查函数内部调用了几次。

# Arrange、Act、Assert

测试先准备最小前提（Arrange），执行一个行为（Act），再断言可观察结果（Assert）。测试名描述场景与结果，例如 `test_loader_rejects_array_root`，失败时不用阅读实现也能知道契约。

参数化适合相同规则的输入表；不要把互不相关的行为塞进一个巨大参数表。测试正常值、边界值和越界值，而不是只复制文档示例。

```python
import pytest

def parse_port(text: str) -> int:
    value = int(text)
    if not 1 <= value <= 65535:
        raise ValueError("port out of range")
    return value

@pytest.mark.parametrize(
    ("text", "expected"),
    [("1", 1), ("65535", 65535)],
)
def test_parse_port_accepts_valid_range(text: str, expected: int) -> None:
    assert parse_port(text) == expected
```

# Fixture 生命周期

fixture 表达测试依赖及清理。默认 function scope 隔离最好；扩大到 module/session 会提高速度，也会增加共享状态和顺序依赖。数据库、临时进程等资源使用 `yield` fixture，在 yield 后清理。

fixture 不应隐藏断言或创建与当前测试无关的大量对象。若读者必须跳转多层 fixture 才能知道输入，测试已经失去文档价值。

# Dummy、Stub、Fake、Mock

- dummy 只填参数，不参与行为；
- stub 返回预设响应；
- fake 有可工作的简化实现，如内存 repository；
- mock/spy 记录交互，用于确实属于契约的调用。

优先断言最终状态或返回值。只有“是否向支付网关发送一次带幂等键的请求”这种交互本身就是契约时，才断言调用。过度 mock 内部函数会让重构在行为没变时仍打碎测试。

`monkeypatch` 可替换环境变量、属性和函数，但补丁应作用于被测模块查找名称的位置。更清晰的设计是把时钟、HTTP client、文件系统边界作为依赖传入。

# 可重复与可诊断

测试不能依赖互联网、真实用户目录、执行顺序或当前时间。随机测试记录 seed，时间使用 fake clock，文件使用 `tmp_path`。失败时保留最小输入、预期、实际和关键上下文，避免只断言 `result is True`。

练习：为批量文件转换器写参数化字段校验、临时目录集成测试、写入失败 fake 和“重复运行不产生重复副作用”的测试。
# 失败案例优先

先列出空输入、非法格式、外部超时与重复执行，再写正常路径。自动化脚本最危险的往往不是报错，而是无声地生成错误结果；因此测试也要验证错误信息、输出文件和副作用是否符合预期。

> [!question]- 自测：先回答再展开
> 给 JSON config loader 写：正确对象、顶层数组、缺失文件、非法 JSON 四个测试。

**参考资料：** [pytest 入门文档](https://docs.pytest.org/en/stable/getting-started.html) · [pytest fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html)

> [!info]- 关联笔记
> 测试分层与证据标准见 [Testing Strategy and Evidence (测试策略与证据)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/01-Testing Strategy and Evidence (测试策略与证据).md>)；本篇聚焦 pytest fixture、参数化与 Python 测试替身。

# 考察题目

## 1. 动手题

给 HTTP 客户端写 fixture 隔离临时文件和假响应；再用本地测试服务补一个真实协议测试。

> [!note]- 验收要点
> fixture 每例独立并清理；替身测试故障分支，真实服务验证序列化、状态码与超时契约。

## 2. 机制追问

测试通过但生产依赖行为不同，fixture 和替身可能掩盖了什么？

> [!note]- 参考答案
> 替身只模拟设定契约，可能漏掉序列化、事务、超时和错误形态；fixture 应隔离资源并清理，关键边界仍需真实依赖集成测试。

# 跟做：四种 JSON 路径与异常契约

将本节代码接在上面的 `load_config` 示例后，保存为 `test_config.py`，运行 `python -m pytest -q test_config.py`。前者定义被测函数和已有测试；下面补齐题目要求。缺失文件保留 `FileNotFoundError`，因为它不是 JSON 格式错误。

```python
def test_loader_accepts_object(tmp_path):
    path = tmp_path / "config.json"
    path.write_text('{"port": 80}', encoding="utf-8")
    assert load_config(path) == {"port": 80}

def test_loader_rejects_array_root(tmp_path):
    path = tmp_path / "config.json"
    path.write_text('[]', encoding="utf-8")
    with pytest.raises(ValueError, match="config root must be an object"):
        load_config(path)

def test_loader_missing_file(tmp_path):
    with pytest.raises(FileNotFoundError):
        load_config(tmp_path / "missing.json")
```

已有 `test_loader_rejects_bad_json` 是第四例。它检查公共异常而非依赖解析器细节；仍可通过 `__cause__` 获取原始错误。端口例子的缺口：`0`、`65536` 应抛 `ValueError`；非数字也会由 `int` 抛出 `ValueError`，但错误信息不一定是 out of range。

> [!question]- 自测与答案
> 为什么替身测试通过不能证明真实 HTTP 协议兼容？
>
> 替身只实现测试作者假设的契约；真实服务可能有不同编码、状态码或超时。需用本地真实服务或隔离的契约环境补验。`yield` fixture 若在 yield 之前失败，yield 后的清理不会执行；已成功建立的其他 fixture 仍会清理，因此分步骤管理资源。
