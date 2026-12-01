---
study_stage: backlog
review_due:
tags: [language/python, topic/project-delivery]
---

> [!abstract] 本篇要点
> 本篇描述 Python 小工具从问题到可交付制品的长期工作流，不规定四周进度。当前任务由 Hub 的 Study Cycle 选择。

# 定义问题与边界

先写清使用者、输入来源、输出格式、数据规模、允许修改的资源和失败后的状态。首个项目应足够小，例如日志汇总、文件转换或 API 健康检查，避免同时引入 Web 框架、数据库和异步系统。

# 建立最小实现

用纯函数表达转换规则，把文件、时间、网络和 subprocess 放在边界层。路径使用 `pathlib`，资源用 context manager，外部调用设置 timeout；输入经过 schema、长度和类型校验，错误通过异常链与稳定退出码表达。

# 验证与失败安全

测试覆盖正常、边界、非法输入和副作用。文件写入使用临时文件加原子替换，批处理提供 dry-run 或可恢复记录；日志不泄漏 token、完整请求或个人数据。并发只有在顺序、资源上限和取消语义明确后引入。

# 工程化交付

项目使用 `pyproject.toml` 声明元数据与依赖，锁定实际版本，提供 CLI 入口、配置样例、类型检查、lint 和测试命令。从空目录仅按 README 安装并运行，才能证明没有依赖本机隐式状态。

# 完成证据

一个 Python 工具完成时，应留下源码、测试、构建制品、匿名样例、一次真实失败记录和恢复方式。进一步选题和学习进度统一进入 Study Cycle，本篇不保存周次或月末清单。

# 从需求到可检查契约：一个日志计数器

假设输入是多行 `LEVEL message`，输出各级别出现次数；空行忽略，未知级别拒绝整批，不产生部分结果。先规定这些行为，才知道测试什么；下一步再由边界层负责读文件、把结果写成 JSON 和映射退出码。下面是可独立运行的纯核心和断言，输入全部在内存中：

```python
from collections import Counter


def count_levels(text: str) -> dict[str, int]:
    counts: Counter[str] = Counter()
    for line_no, line in enumerate(text.splitlines(), 1):
        if not line.strip():
            continue
        level, sep, message = line.partition(" ")
        if level not in {"INFO", "WARN", "ERROR"} or not sep or not message.strip():
            raise ValueError(f"line {line_no}: expected LEVEL message")
        counts[level] += 1
    return dict(counts)


assert count_levels("INFO started\nERROR failed\nINFO done\n") == {"INFO": 2, "ERROR": 1}
assert count_levels("\n") == {}
try:
    count_levels("INFO ok\nDEBUG hidden")
except ValueError as exc:
    assert "line 2" in str(exc)
else:
    raise AssertionError("invalid level was accepted")
print("normal, empty and invalid cases passed")
```

这里 `partition` 仅接受空格作为级别与消息的分隔；这是一条示例契约，不是通用日志格式。内存聚合适合小文件，规模变大时应改成流式读取并限定不同级别的数量；生产版本也应为编码错误、读取失败和输出目录权限设计 CLI 错误与测试。

同目录临时文件加 `os.replace` 让支持该语义的文件系统上**单个目标文件**替换原子可见，不代表多文件事务、断电持久化或远程文件系统都安全；必要时还要 flush/fsync、恢复策略与平台验证。锁文件固定的是一组解析结果，不同平台或 Python 版本仍须分别验证；库声明的依赖版本范围也不等于应用锁文件。

# 考察题目

## 1. 动手题

把一次性脚本整理为包入口、配置、测试和 README；在空目录安装并完成一次失败场景演示。

> [!note]- 验收要点
> 用户可按说明复现；输出、错误和重跑行为有稳定契约。

## 2. 机制追问

从一次性脚本升级为项目，最先要明确哪些边界？

> [!note]- 参考答案
> 明确输入输出、失败行为、运行入口和依赖，再做最小可运行实现；验证正常、异常和重跑场景，避免先堆目录与框架。
