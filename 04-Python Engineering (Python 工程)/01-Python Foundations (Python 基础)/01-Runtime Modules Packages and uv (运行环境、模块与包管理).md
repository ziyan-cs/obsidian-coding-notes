---
study_stage: backlog
review_due:
tags: [language/python, topic/build]
---

> [!abstract] 本篇要点
> 项目依赖必须隔离、可复现、可声明；不要把“电脑上能跑”误当成项目环境正确。

# 最小工作流

1. 每个项目使用独立虚拟环境（virtual environment）。
2. 在项目元数据中声明直接依赖与 Python 版本约束。
3. 用 lockfile 锁定可复现的完整依赖集合。
4. 在干净环境中安装并运行测试，确认没有隐式全局依赖。

`uv` 是一个用于创建环境、解析依赖和运行命令的现代 Python 工具；具体命令随版本演进，以官方文档为准。理解的重点是“声明、锁定、同步”三件事，而不是背命令。

# 可复现的 uv 最小命令

```bash
uv init my-service
cd my-service
uv add httpx
uv add --dev pytest
uv run --locked pytest
uv lock --check
uv sync --locked
```

`uv add` 更新项目元数据与 lockfile；`uv run` 会在默认配置下确保项目环境已锁定、同步后再运行命令。新建项目默认可能没有测试：`pytest` 收集到 0 项时退出码为 5，须先在项目根目录创建 `test_smoke.py`（以下是完整文件）再运行该命令：

```python
def test_smoke():
    assert 2 + 2 == 4
```

CI 中用 `uv lock --check` 或命令的 `--locked` 选项拒绝过期 lockfile，避免构建时悄悄重新解析版本。`uv sync` 默认做 exact sync，未列在 lockfile 的额外包可能被移除；不要把它当成无副作用的“安装一下”。

# 解释器与模块边界

先确认“正在运行哪个 Python”。虚拟环境改变命令解析和导入路径，IDE、终端与 CI 可能选择不同解释器。

```python
import sys
print(sys.executable)
print(sys.version)
print(sys.path)
```

`sys.executable` 用于核对解释器位置；`sys.path` 是模块查找路径，不应通过在代码里临时 append 机器绝对路径来修复包结构。

一个 `.py` 文件是 module；含多个 module 的可导入目录是 package。导入会执行模块顶层代码并缓存到 `sys.modules`，因此顶层只放常量、定义和轻量初始化，不在 import 时发网络请求或启动任务。

```text
src/example_app/
├─ __init__.py
├─ cli.py
└─ service.py
```

配置并安装 `src/` 包后，从项目根目录运行 `python -m example_app.cli`，让解释器按模块语义定位入口。直接运行包内部文件会改变 import 上下文，容易出现“脚本能跑，安装后不能跑”的问题。模块间优先使用明确的绝对导入；循环导入通常说明职责或共享类型放错层。

# 依赖声明与解析

`pyproject.toml` 中只声明项目直接依赖和兼容范围；解析器会计算传递依赖，lockfile 再记录本次完整解析结果。不要手工把 `pip freeze` 的所有包都当成直接依赖，否则无法区分项目意图与偶然环境状态。

运行依赖是用户执行软件所需；开发依赖包括测试、类型检查和构建工具。可选依赖用于真正可选的功能，不应用来掩盖环境组合没有经过测试。

升级依赖时阅读 release notes，并在锁文件变化后运行测试和构建。安全更新仍可能改变行为；“最新”不是跳过验证的理由。

# 从空目录到可复现项目

1. 创建项目与独立环境，打印 `sys.executable`，确认运行的是项目解释器。
2. 将运行依赖与开发依赖分别声明，检查 `pyproject.toml` 和 `uv.lock` 的变化。
3. 配置可安装的 `src/` 包，再用 `python -m package.module` 运行；仅有目录结构而未安装包时，不能假设模块可导入。
4. 删除虚拟环境，在干净环境运行 `uv sync --locked`、测试和 CLI；若还需手工安装隐藏依赖，说明项目尚不可复现。

`uv sync` 默认精确同步，可能移除 lockfile 之外的包；`uv run` 默认保持必要依赖同步，但不是同一种清理模式。检查锁文件是否过期用 `uv lock --check`。不要提交 `.venv`，它应能由仓库文件重建。

官方资料：[uv 项目布局](https://docs.astral.sh/uv/concepts/projects/layout/) · [锁定与同步](https://docs.astral.sh/uv/concepts/projects/sync/)

**参考资料：** 下一步：[02-Objects Names Mutability and Copying (对象、名称、可变性与复制)](<./02-Objects Names Mutability and Copying (对象、名称、可变性与复制).md>)

# 从导入到入口：可验证的最小包

解释器先依据导入路径查找模块；首次导入执行顶层代码并缓存，之后同进程通常复用缓存。`__name__ == "__main__"` 将命令行入口和可导入的定义分开。普通包通常有 `__init__.py`；命名空间包也可以没有它。下面在**空临时目录**运行，不需要网络或安装第三方包：

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import subprocess
import sys

with TemporaryDirectory() as tmp:
    root = Path(tmp)
    package = root / "app"
    package.mkdir()
    (package / "__init__.py").write_text("", encoding="utf-8")
    (package / "cli.py").write_text(
        'def main():\n    print("ready")\n\nif __name__ == "__main__":\n    main()\n',
        encoding="utf-8",
    )
    run = subprocess.run([sys.executable, "-m", "app.cli"], cwd=root,
                         text=True, capture_output=True, check=True)
    assert run.stdout.strip() == "ready"
    # 隔离模式移除当前目录等不安全搜索路径，未安装时无法导入。
    bad = subprocess.run([sys.executable, "-I", "-m", "app.cli"], cwd=root,
                         text=True, capture_output=True)
    assert bad.returncode != 0 and "ModuleNotFoundError" in bad.stderr
```

该实验只证明当前目录搜索与隔离模式的差异，不等于已安装项目。要在任意目录运行，需把包安装到所选环境，并使用该环境解释器；激活环境只是方便 shell 查找命令，不是创建环境的必要条件。锁文件也不能单独保证跨平台构建完全一致：Python 版本、平台、索引和构建依赖仍会影响结果。

# 考察题目

## 1. 动手题

建立包 `app`，让 `python -m app.cli` 可运行；分别从项目根目录和另一目录执行，记录解释器与导入路径。

> [!note]- 验收要点
> 入口不依赖偶然的当前目录；依赖写入项目声明，干净环境可复现。

## 2. 机制追问

脚本直接运行正常，作为模块运行却导入失败，先检查什么？

> [!note]- 参考答案
> 检查当前解释器、工作目录、包结构和 sys.path；优先用明确的项目环境与 `python -m` 模块入口，依赖应在项目声明中而非偶然来自全局环境。
