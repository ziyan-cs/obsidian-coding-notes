---
study_stage: backlog
review_due:
tags: [language/python, topic/build, topic/testing]
---

> [!abstract] 本篇要点
> Python 项目只有在依赖可复现、行为可测试、入口可执行、产物可安装时，才从“本机脚本”升级为可交付工程。

# 项目最小结构

```text
project/
|-- pyproject.toml
|-- README.md
|-- src/
|   `-- app/
|       |-- __init__.py
|       `-- cli.py
`-- tests/
    `-- test_cli.py
```

`src` 布局能减少“因为当前目录恰好在导入路径里，所以测试错误地通过”的概率。

# 测试契约

测试应围绕可观察行为，而不是复制实现步骤：

- 正常输入给出什么输出。
- 边界输入和非法输入如何失败。
- 文件、网络、时间等副作用如何隔离。
- 修复过的缺陷是否有回归测试。

```python
import pytest

def parse_port(text: str) -> int:
    value = int(text)
    if not 1 <= value <= 65535:
        raise ValueError("port out of range")
    return value

def test_parse_rejects_negative_port() -> None:
    with pytest.raises(ValueError):
        parse_port("-1")
```

# 打包与入口

构建后得到 wheel 和 source distribution。wheel 更接近可直接安装的产物；源码包允许目标环境重新构建。命令行入口应调用一个可单测的函数，不要把全部逻辑堆在 `if __name__ == "__main__"` 中。

# 干净环境验收

```text
创建临时虚拟环境
  -> 从锁文件安装
  -> 运行静态检查与测试
  -> 构建 wheel
  -> 从 wheel 安装
  -> 执行 CLI 冒烟测试
```

不要发布密钥、虚拟环境、缓存、测试输出或仅适用于本机的绝对路径。

# 最小交付清单

- [ ] 新环境可以一次命令安装依赖。
- [ ] 测试不依赖执行顺序和开发机残留文件。
- [ ] CLI 的退出码、标准输出和错误输出有明确契约。
- [ ] README 包含安装、运行、测试和配置示例。
- [ ] 构建产物可在另一个干净环境安装运行。

> [!question]- 自测：先回答再展开
> 1. 为什么“在仓库根目录能 import”不能证明包配置正确？
> 2. 锁文件与版本范围分别解决什么问题？
> 3. 哪些依赖应注入或替换，才能让测试稳定？

**参考资料：** 前置：[01-Runtime Modules Packages and uv (运行环境、模块与包管理)](<../01-Python Foundations (Python 基础)/01-Runtime Modules Packages and uv (运行环境、模块与包管理).md>) · 延伸：[02-Automation Project Template (自动化项目模板)](<./02-Automation Project Template (自动化项目模板).md>)

> [!info]- 关联笔记
> 通用测试证据与发布门禁见 [Testing Strategy and Evidence (测试策略与证据)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/01-Testing Strategy and Evidence (测试策略与证据).md>) 和 [Release Verification and Quality Gates (发布验证与质量门禁)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/07-Release Verification and Quality Gates (发布验证与质量门禁).md>)；本篇聚焦 Python 包、wheel 与交付流程。

# 用可观察行为组织测试

先约定输入是十进制字符串，合法端口为 1–65535；`int` 不可解析时也抛 `ValueError`。下面独立示例用标准库直接执行，不依赖 pytest；测试通过时打印一行，失败时抛出 `AssertionError`：

```python
import unittest


def parse_port(text: str) -> int:
    value = int(text)
    if not 1 <= value <= 65535:
        raise ValueError("port out of range")
    return value


class PortTests(unittest.TestCase):
    def test_valid_boundaries(self):
        self.assertEqual(parse_port("1"), 1)
        self.assertEqual(parse_port("65535"), 65535)

    def test_invalid_inputs(self):
        for text in ("0", "65536", "abc", "-1"):
            with self.subTest(text=text), self.assertRaises(ValueError):
                parse_port(text)


if __name__ == "__main__":
    unittest.main()
```

`int` 还接受首尾空白和正负号；如协议必须只允许 ASCII 数字，应先做严格校验并为这些输入补测试。上面和前面的 pytest 片段是教学中独立的实现；真实项目应从被测包导入同一个函数，避免只测到测试文件中的副本。

## 从源码测试到制品测试

源代码测试能快速发现逻辑回归，但可能碰巧导入工作区；wheel 是安装产物，sdist 是用于重建的源码归档。应在两个隔离环境分别验证：开发环境按项目所选工具和锁文件安装测试及构建依赖并运行测试，构建 wheel/sdist；另一环境只安装目标 wheel 及其声明的运行依赖，在仓库外、清除 `PYTHONPATH` 后调用 CLI，检查成功和错误退出码以及包内资源。对需要验证 sdist 的项目还应从 sdist 构建并安装。安装测试依赖可能需要包索引或预先准备好的本地 wheelhouse，锁文件也只能约束对应工具实际读取的依赖；构建隔离环境的依赖需单独管理。

**自测答案：** 仓库根目录可能让源码被意外导入，掩盖包发现或资源缺失；版本范围声明允许的兼容集合，锁文件记录某次解析得到的具体版本；把文件、网络、时钟等不稳定边界注入或替换为可控实现，并保留少量真实集成测试。

# 考察题目

## 1. 动手题

将项目构建为可安装包，在全新虚拟环境安装后运行 CLI 和测试资源；从非源码目录执行。

> [!note]- 验收要点
> 入口、依赖和数据文件都可用，不依赖源码路径或开发环境变量。

## 2. 机制追问

本地 `python script.py` 能运行，为什么仍可能不是可交付包？

> [!note]- 参考答案
> 需验证依赖声明、包入口、安装方式和资源文件在干净环境可用；测试从安装后运行而非依赖源码目录与偶然的 PYTHONPATH。
