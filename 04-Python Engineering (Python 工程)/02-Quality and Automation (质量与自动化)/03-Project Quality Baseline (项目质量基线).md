---
study_stage: backlog
review_due:
tags: [language/python, topic/project-delivery, topic/testing]
---

> [!abstract] 本篇要点
> 小脚本一旦被重复运行或交给别人使用，就应具备可安装、可测试、可检查、可观测的最小工程边界。

# 项目边界

即使项目只有几百行，也应把“业务规则”和“外部世界”分开。规则层接收普通值并返回结果；adapter 负责文件、HTTP、数据库与环境变量。这样测试失败时能分辨是规则错误、依赖不可用，还是配置错误。

```text
CLI / scheduler -> configuration -> application service -> domain logic
                                              |
                                  file / HTTP / DB adapters
```

一种常见布局如下；目录名称不是标准答案，依赖方向才是重点。

```text
project/
├─ pyproject.toml
├─ README.md
├─ src/example_app/
│  ├─ __init__.py
│  ├─ cli.py
│  ├─ service.py
│  └─ adapters.py
└─ tests/
   ├─ test_service.py
   └─ test_cli.py
```

`pyproject.toml` 集中声明构建系统、项目元数据、依赖与工具配置。可执行入口应调用一个普通函数，使 CLI 解析与业务逻辑可以分别测试。

# 质量流水线

- 格式化与静态检查：统一风格，尽早发现明显错误。
- 单元测试：覆盖纯函数、失败分支和边界数据。
- 日志：记录输入规模、关键阶段与失败上下文，避免打印敏感信息。
- 配置：环境变量或配置文件注入，不把密钥和机器路径写死。
- CI：在干净环境运行检查和测试。

本地与 CI 应调用同一组命令，避免“我机器上能跑”的隐式状态。合理顺序是：安装锁定的依赖、静态检查、单元测试、集成测试、构建产物、运行最小冒烟示例。工具可以替换，但任一步失败都应阻止错误版本继续交付。

测试按成本分层：纯函数单元测试数量最多；adapter 用临时目录、假服务或测试数据库验证；只有少量端到端测试覆盖真实入口。不要把所有测试都依赖互联网，否则失败既慢又难定位。

# 配置、错误与日志

- 缺少必要配置时在启动阶段失败，并说明缺少哪个键。
- 库代码返回或抛出带语义的错误，由 CLI 决定信息和非零退出码。
- 日志使用稳定字段，如 `task_id`、`input_count`、`duration_ms`、`error_kind`。
- 网络调用必须设置 timeout；重试要有上限、退避和幂等前提。
- 密钥、token、完整个人数据既不能写进代码，也不能进入日志。

# 可交付的完成信号

在另一台机器上，按 README 的少量步骤即可安装依赖、执行测试并运行一次示例任务。发布前逐项验证：

1. 从空环境创建虚拟环境，安装项目及开发依赖。
2. 运行格式化检查、静态检查和测试，确认命令可重复。
3. 用最小输入运行 CLI，检查成功输出、失败退出码与日志。
4. 构建 wheel 或目标产物，并从产物安装一次，而不只是从源码目录运行。
5. 检查密钥、机器绝对路径、缓存和测试数据没有进入产物。

**参考资料：** [Packaging Python Projects](https://packaging.python.org/en/latest/tutorials/packaging-projects/) · [Writing your pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)

> [!info]- 关联笔记
> 跨语言的合并与发布判定见 [Release Verification and Quality Gates (发布验证与质量门禁)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/07-Release Verification and Quality Gates (发布验证与质量门禁).md>)；本篇聚焦 Python 项目的格式、类型、测试和依赖基线。

# 考察题目

## 1. 动手题

给已有脚本加入格式化、lint、类型检查和测试命令，并在 CI 中故意制造一项失败。

> [!note]- 验收要点
> 失败能阻止交付；配置可从干净环境复现，工具各覆盖不同风险。

## 2. 机制追问

一个 Python 脚本何时算可交付的小项目？

> [!note]- 参考答案
> 入口、依赖、配置、错误处理、测试和说明可从干净环境复现；质量检查覆盖格式、lint、类型和关键行为，避免只在开发者机器上可用。

# 跟做：最小可执行质量基线

下例只用标准库，保存为 `check_positive.py`；成功退出码 0，参数缺失或非法为 2。先运行 `python check_positive.py 3`，再运行 `python check_positive.py -1`（预期失败）；调用方应检查退出码，而非只看文本。此例展示入口与规则分离，不等于完整打包项目。

```python
import argparse

def positive(value: int) -> int:
    if value <= 0:
        raise ValueError("value must be positive")
    return value

def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("value", type=int)
    args = parser.parse_args()
    try:
        print(positive(args.value))
    except ValueError as exc:
        parser.error(str(exc))
    return 0

if __name__ == "__main__":
    raise SystemExit(main())
```

给现有 Python 项目选定并固定 pytest、ruff、mypy 等开发工具版本；例如安装后运行 `python -m ruff format --check .`、`python -m ruff check .`、`python -m mypy src`、`python -m pytest`。`src` 必须是实际源码目录，规则及类型配置按项目定义；这几条命令本身既不安装项目也不生成锁文件。构建 wheel 后，应在另一个干净环境安装 wheel，并从源码目录之外调用入口，才能避免意外导入源码掩盖漏打包。

> [!question]- 自测与答案
> 为什么源码目录内冒烟通过不能证明 wheel 正确？
>
> Python 可能从当前目录导入源码而不是已安装产物；wheel 可能漏了模块或资源。切到项目外，在干净环境安装产物并运行入口才能检验该边界。
