---
study_stage: backlog
review_due:
tags: [language/python, topic/data-processing, topic/resource-management]
---

> [!abstract] 本篇要点
> Python 很适合离线分析、清洗、报告与自动化；线上高并发核心路径应基于性能、延迟、团队和已有系统选择语言，而非“Python 写得快”。

> [!note] 先测量，再迁移
> 数据量大或运行慢不自动意味着要换语言。先确认瓶颈是网络、数据库、算法、I/O 还是 Python 代码本身；很多任务用流式处理、索引或查询下推就能解决。

# 数据契约与可复现性

先写输入契约：字段名、类型、单位、时区、空值、唯一键、编码和允许范围。CSV 的空字符串、缺失列和字符串 `"NULL"` 不是同一概念；JSON number 也不能自动代表业务金额。解析边界将原始值转换成明确类型，非法记录进入错误报告而不是静默填零。

每次分析保存输入文件哈希或数据版本、程序版本、参数、开始时间和输出 schema。输出使用稳定排序，浮点格式和时区明确，使同一输入可以比较。随机抽样固定 seed，但同时说明 seed 只保证工具与算法稳定时的可复现性。

# 聚合、分位数与内存

平均值容易被极端值影响；延迟分析通常同时报告样本数、错误率和 p50/p95/p99。必须说明 percentile 算法和窗口，因为不同工具的近似算法可能不同。样本太少时，p99 没有稳定解释价值。

精确排序全部值需要 O(n) 内存和 O(n log n) 时间。大数据可使用流式计数、分桶、近似分位数或把聚合下推到数据库。先估算输入规模与聚合状态，不要等进程 OOM 才决定架构。

# 小型持久化与 SQLite

数据超过单文件脚本的查询能力，但又不需要独立数据库服务时，SQLite 是有用边界：支持事务、索引和 SQL，文件也便于携带。它不是高并发网络数据库；多个 writer、长事务和共享网络文件系统需要专门评估。

写入使用事务，批量参数化执行，不用字符串拼 SQL。为重复导入设计唯一键或 upsert，并记录源版本，避免脚本重跑制造重复数据。

# 验证结果

为统计结果准备可人工核对的小样本，手算期望值；再用真实规模测试时间和内存。检查记录总数守恒、唯一键覆盖、金额/计数范围和错误记录数量。报告不仅给结果，还要说明排除了什么数据以及为什么。

# 一个可检查的 CSV 聚合

下面的程序只保存按 endpoint 聚合的状态，不把整份输入读入内存；它仍可能因为 endpoint 种类无限增加而耗尽内存，因此设置维度上限。

```python
import csv
from collections import Counter
from pathlib import Path

def count_statuses(path: Path, max_endpoints: int = 10_000) -> dict[str, tuple[int, int]]:
    if max_endpoints < 1:
        raise ValueError("max_endpoints must be positive")
    total: Counter[str] = Counter()
    failed: Counter[str] = Counter()
    with path.open(newline="", encoding="utf-8") as stream:
        reader = csv.DictReader(stream)
        if not {"endpoint", "status"} <= set(reader.fieldnames or ()):
            raise ValueError("CSV needs endpoint and status columns")
        for line_no, row in enumerate(reader, start=2):
            endpoint = row["endpoint"]
            if not endpoint:
                raise ValueError(f"line {line_no}: empty endpoint")
            try:
                status = int(row["status"])
            except (TypeError, ValueError) as exc:
                raise ValueError(f"line {line_no}: invalid status") from exc
            if not 100 <= status <= 599:
                raise ValueError(f"line {line_no}: status out of range")
            if endpoint not in total and len(total) >= max_endpoints:
                raise ValueError("too many distinct endpoints")
            total[endpoint] += 1
            failed[endpoint] += status >= 500
    return {key: (total[key], failed[key]) for key in sorted(total)}
```

这段代码的“失败”定义为 5xx；是否把 4xx、timeout 或业务错误计入失败，必须先写入报告契约。小样本先手算总数、失败数和错误率；分位数另需明确算法与窗口，不能从上述两个计数反推出 p95。

# 动手验证

动手验证：准备十行压测 CSV，覆盖缺列、空 endpoint、非法 status 与超过维度上限；手算每个 endpoint 的总数、5xx 数和错误率，再运行对照。随后用百万行输入测量峰值内存。若要报告 p50/p95/p99，还需保存延迟样本或引入明确的精确/近似分位数算法；若聚合状态超限，再比较 SQLite、外部排序或近似算法，而不是直接删除边界。


# 用微型样本验证结果

把下面代码接在 `count_statuses` 定义之后运行：临时文件自动清理，三行记录先手算 `/a` 为 2 次、1 次 5xx，`/b` 为 1 次、0 次；然后让状态码非法，验证不会静默计数。

```python
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / 'sample.csv'
    path.write_text('endpoint,status\n/a,200\n/a,503\n/b,404\n', encoding='utf-8')
    assert count_statuses(path) == {'/a': (2, 1), '/b': (1, 0)}
    path.write_text('endpoint,status\n/a,broken\n', encoding='utf-8')
    try:
        count_statuses(path)
    except ValueError as exc:
        assert 'invalid status' in str(exc)
    else:
        raise AssertionError('invalid status must be rejected')
    print('CSV contract OK')
```

`enumerate` 的行号是从表头之后开始的**记录序号**，不是包含引号内换行时的物理文件行号；此简化例子不限制字段大小、重复列名或多行字段，也不收集多条坏记录。真实错误报告应采用 `reader.line_num` 说明记录结束时的物理行，按契约处理重复列、超长字段、空白值和额外列，避免将此例直接当作完整清洗器。


# 考察题目

## 1. 动手题

处理百万行日志：按 endpoint 统计失败数，遇坏行报错并记录行号；测峰值内存。

> [!note]- 验收要点
> 逐行读可限制输入缓冲，但聚合字典随唯一 endpoint 数增长；错误不能静默丢弃。

## 2. 机制追问

数据文件突然变大十倍，原脚本为何可能失效？

> [!note]- 参考答案
> 一次性加载会放大内存和延迟；先定义输入大小、编码、坏行和时间边界，按需流式处理或分块，并用真实规模样本验证。

## 3. 结果自测

上面 `/a` 的 5xx 比例是多少？可以从这两个计数求 p95 吗？

> [!note]- 参考答案
> 1/2，即 50%；不可以。延迟分位数需要延迟数据或具有明确误差的分位数摘要，状态码计数不含这些信息。
