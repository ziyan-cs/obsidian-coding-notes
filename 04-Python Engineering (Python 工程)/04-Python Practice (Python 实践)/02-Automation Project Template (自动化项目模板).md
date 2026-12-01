---
study_stage: backlog
review_due:
tags: [language/python, topic/data-processing, topic/project-delivery]
---

> [!abstract] 本篇要点
> Python 的第一批项目应该解决真实重复劳动，并留下输入、输出、日志、测试和失败处理的工程证据。

# 开工前的问题定义

项目先写一页简短设计，而不是先选框架：

- 谁在什么场景使用，当前手工流程耗时和错误是什么？
- 输入从哪里来，最大规模、编码、schema 与敏感级别是什么？
- 输出给人还是机器消费，稳定契约和退出码是什么？
- 哪些操作有副作用，能否 dry-run、回滚或安全重跑？
- 成功怎样验收：节省时间、结果一致、错误可定位，还是延迟达标？

范围限定一个主要用户路径和三类失败，不在第一版加入 Web UI、插件系统或分布式队列。

# 分层与依赖方向

```text
CLI -> application service -> domain functions
             |                    |
             +-> adapters: file / HTTP / SQLite
```

领域函数接收普通对象并返回结果；adapter 处理文件、网络、时间和数据库；CLI 解析参数、加载配置并映射退出码。依赖从外向内，核心规则不 import argparse 或具体 HTTP SDK。

为每个外部边界定义小接口，测试传入 fake。不要为“架构感”创建只有一行转发的层；分层的判断标准是能否隔离变化与失败。

# 里程碑

1. **Walking skeleton**：一条最小输入穿过真实 CLI，产生可验证输出。
2. **规则正确**：正常、边界和非法输入有单元测试。
3. **副作用安全**：dry-run、临时文件、幂等键或事务按风险落地。
4. **外部失败**：timeout、限流、部分成功和中断有明确处置。
5. **交付**：锁定依赖、构建 wheel、从产物安装、冒烟运行。
6. **证据**：保存匿名样例、测试结果、性能条件和一次故障复盘。

每个里程碑都必须可运行；不要在数周“搭框架”后才第一次端到端执行。

# 失败设计表

| 失败 | 是否重试 | 副作用保护 | 用户看到什么 |
| --- | --- | --- | --- |
| 输入 schema 错误 | 否 | 不开始写入 | 文件、行号、字段原因 |
| HTTP timeout | 有预算地重试 | 幂等键 | 失败项与尝试次数 |
| 写入中断 | 否或安全重跑 | 临时文件/事务 | 已完成与未完成清单 |
| 权限拒绝 | 否 | 保持原文件 | 目标路径和所需权限 |

真实项目应把自身故障补入表格。仅写 `except Exception: retry` 会把永久错误放大，并可能重复副作用。

# 验收与复盘

在一个干净环境按 README 执行安装、示例、测试和构建。让另一个人只看帮助与错误信息完成一次任务；记录他在哪里需要询问，这些位置就是接口或文档缺口。

性能报告包含机器、软件版本、输入规模、并发、预热和原始结果。项目结束后回答：最大风险是什么、哪条测试真正阻止过回归、哪个设计是过度的、下一版先删什么而不是先加什么。

# 三个可做的题目

| 项目 | 最小可演示路径 | 必测失败 |
| --- | --- | --- |
| API health checker | 配置 URL → 检查协议和业务字段 → 输出报告 | 超时、非 2xx、非法 JSON |
| Log summarizer | 读日志 → 校验字段 → 按窗口聚合 → 输出表格 | 坏行、空输入、维度超限 |
| Data migration verifier | 读取两端摘要 → 比对主键与数量 → 输出差异 | 重复主键、部分读取、数据版本不一致 |

每个项目都需有至少一条正常路径、一条边界路径和一条失败路径的自动化证据；`dry-run` 只在操作可能产生副作用时要求，不必机械加给纯只读工具。项目完成标准以本模块的《Python 工程标准与自测》为准，当前进度统一由 Hub 管理。

# 最小可运行切片：先计划，再执行

下例把指定目录下的 `.txt` 文件名统一转成小写；传入的路径必须是用户明确授权的目录，工具不会递归。`plan` 只计算并拒绝冲突，`apply` 才改名；`dry_run=True` 只返回计划。对同一输入重跑时目标已满足，计划为空，这才是此工具的幂等契约。示例只在临时目录运行：

```python
from pathlib import Path
from tempfile import TemporaryDirectory


def plan(root: Path) -> list[tuple[Path, Path]]:
    moves = []
    targets = set()
    for source in sorted(root.iterdir()):
        if not source.is_file() or source.suffix.lower() != ".txt":
            continue
        target = source.with_name(source.name.lower())
        if target == source:
            continue
        if target.exists() or target in targets:
            raise FileExistsError(f"target already exists: {target.name}")
        targets.add(target)
        moves.append((source, target))
    return moves


def apply(moves: list[tuple[Path, Path]], *, dry_run: bool) -> list[str]:
    descriptions = [f"{src.name} -> {dst.name}" for src, dst in moves]
    if not dry_run:
        for src, dst in moves:
            if dst.exists():
                raise FileExistsError(f"target already exists: {dst.name}")
            src.rename(dst)
    return descriptions


with TemporaryDirectory() as directory:
    root = Path(directory)
    (root / "Report.TXT").write_text("example", encoding="utf-8")
    moves = plan(root)
    assert apply(moves, dry_run=True) == ["Report.TXT -> report.txt"]
    assert (root / "Report.TXT").exists()
    apply(moves, dry_run=False)
    assert (root / "report.txt").read_text(encoding="utf-8") == "example"
    assert plan(root) == []
    (root / "REPORT.TXT").write_text("other", encoding="utf-8")
    try:
        plan(root)
    except FileExistsError:
        pass
    else:
        raise AssertionError("conflict was accepted")
print("dry-run, execution, rerun and conflict passed")
```

计划与执行之间可能有其他进程改动目录：先检查再 `rename` 仍存在竞态，某些系统的 rename 可能覆盖目标；此示例只适用于无并发修改、区分大小写的受控临时目录，不能作为生产级防覆盖实现。执行到一半失败也不会自动回滚，生产工具需要适合平台的无覆盖原子操作、明确的中断清单与恢复方案，并评估符号链接、大小写不敏感文件系统和权限失败。dry-run 不保证随后真正执行一定成功。

# 考察题目

## 1. 动手题

写可 dry-run 的文件整理工具；同一输入连续执行两次，比较第二次是否仍产生修改。

> [!note]- 验收要点
> 第二次应无不必要变更；计划和执行分离，冲突与权限错误有可解释输出。

## 2. 机制追问

自动化工具重复运行会不会造成重复修改，怎样设计最小可验证版本？

> [!note]- 参考答案
> 先定义目标状态、幂等操作和 dry-run；里程碑先覆盖一个端到端路径，再加入配置、日志和失败恢复，保存重跑测试。
