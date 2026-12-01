---
study_stage: backlog
review_due:
tags: [language/python, topic/resource-management]
---

> [!abstract] 本篇要点
> Python 的 `for`、推导式和许多标准库函数都建立在 iterable/iterator 协议上；生成器把“怎样逐步产生数据”封装成可暂停状态机。

# Iterable 与 Iterator

iterable 能通过 `iter(obj)` 取得 iterator；iterator 通过 `next(it)` 逐个返回值，结束时抛出 `StopIteration`。`for` 循环负责处理这套协议。

~~~python
values = [10, 20, 30]
iterator = iter(values)
assert next(iterator) == 10
assert next(iterator) == 20
~~~

list 是可重复迭代的 iterable，每次 `iter(list)` 可得到新 iterator；文件对象和许多生成器通常是一次性 iterator，消费后不能自动回到开头。API 接收 `Iterable[T]` 时，不应默认它有长度、可索引或可重复读取。

# 生成器的暂停语义

含 `yield` 的函数调用后返回 generator，不立即执行函数体。每次 `next` 或循环推进时，从上次暂停位置恢复，局部变量仍保留。

~~~python
from collections.abc import Iterator
from pathlib import Path

def non_empty_lines(path: Path) -> Iterator[str]:
    with path.open(encoding="utf-8") as stream:
        for raw in stream:
            line = raw.strip()
            if line:
                yield line
~~~

文件在生成器真正开始迭代后才打开，并在生成器正常结束、异常退出或被关闭时离开 `with`。调用方若提前停止且长期保留生成器，资源释放时机可能延后；资源生命周期要求严格时，应让调用方显式持有 context manager。

`yield from child` 把子 iterable 的值向外转发，也会转发异常和生成器协议细节。普通数据流水线中优先把它理解为“委托迭代”，不要一开始依赖复杂的 `send/throw` 协程用法。

# 惰性带来的收益与代价

惰性处理避免把全部输入放进内存，并允许流水线组合：

~~~python
lines = ["1", "-2", "3"]
numbers = (int(line) for line in lines)
positive = (value for value in numbers if value > 0)
result = sum(positive)
~~~

代价是错误可能推迟到消费阶段发生，数据只能经过一次，调试时也不能直接看到全部结果。若数据很小、需要多次遍历或随机访问，list 往往更清晰。

`itertools` 提供组合工具，但它们继承一次性消费和无限序列风险。对 `count()` 等无限 iterator 必须用 `islice`、条件或外部取消限制。

# 自定义协议与鸭子类型

Python 倾向依赖行为而非具体继承树：实现 `__iter__` 就可参与迭代，实现 `__enter__/__exit__` 就可用于 `with`。类型标注中的 `Protocol` 能描述这种结构化接口。

~~~python
from typing import Protocol

class Writer(Protocol):
    def write(self, data: str) -> int: ...

def emit(writer: Writer, message: str) -> None:
    writer.write(message + "\n")
~~~

真实文件、内存 buffer 和测试 fake 都能满足接口。协议应保持小而稳定；把几十个方法塞进一个 Protocol 会重新制造紧耦合。

# 失败路径与实践

- 不要用 `list(generator)` 调试超大或无限输入。
- generator 中的异常在消费时出现，调用栈和日志要保留数据位置。
- 对外部流进行重试时，明确已消费位置和重复处理语义。
- `tee` 让 iterator 看似可复制，但可能在内部缓存大量未同步消费的数据。
- 异步 iterator 使用 `async for`，解决的是等待型数据源，不让 CPU 工作自动并行。

练习：实现逐行读取访问日志的生成器，返回解析成功记录；非法行写入单独错误报告。用十行样例和一个大文件验证内存不会随输入线性增长。

**参考资料：** [Python Tutorial: Iterators and Generators](https://docs.python.org/3/tutorial/classes.html#iterators) · [itertools](https://docs.python.org/3/library/itertools.html)

# 按需推进与提前关闭：完整实验

`iter` 获得迭代器，`next` 推进一次；耗尽时抛 `StopIteration`，`for` 把它当正常结束。调用生成器函数时不执行函数体，首次推进后才开始执行；提前 `break` 本身不保证关闭仍被引用的生成器。用 `closing` 为有 `close()` 的生成器提供确定的退出边界：

```python
from contextlib import closing

events = []
def source():
    events.append("open")
    try:
        yield 10
        yield 20
    finally:
        events.append("close")

gen = source()
assert events == []
with closing(gen) as stream:
    assert next(stream) == 10
    assert events == ["open"]
assert events == ["open", "close"]
assert list(gen) == []

it = iter([1])
assert next(it) == 1
try:
    next(it)
except StopIteration:
    pass
else:
    raise AssertionError("耗尽后应停止")
```

这里用事件模拟资源，不表示创建生成器时已打开文件。若生成器从未开始，`close()` 不会运行尚未进入的 `finally`；本来资源也尚未在函数体内获取。`closing` 不适用于没有 `close()` 的任意 iterable。

# 考察题目

## 1. 预测输出：闭包与生成器

```python
funcs = [lambda: i for i in range(3)]
numbers = (x * 2 for x in range(3))

print([f() for f in funcs])
print(list(numbers))
print(list(numbers))
```

写出三行输出，并分别解释闭包绑定和一次性消费。

> [!note]- 参考答案
> ```text
> [2, 2, 2]
> [0, 2, 4]
> []
> ```
> Lambda 在调用时读取同一闭包变量 `i` 的最终值；生成器首次遍历后已耗尽。若要捕获当次值，可写 `lambda i=i: i`。

## 2. 实现：提前停止的文件迭代

写 `non_empty_lines(path: Path) -> Iterator[str]`，逐行产出 `strip()` 后的非空行。调用函数时文件打开了吗？只取第一行后长期保留生成器会怎样？如果必须保证提前停止时立即关闭文件，该怎样调整接口？

> [!note]- 参考实现与边界
> ```python
> from collections.abc import Iterator
> from pathlib import Path
>
> def non_empty_lines(path: Path) -> Iterator[str]:
>     with path.open(encoding="utf-8") as stream:
>         for raw in stream:
>             line = raw.strip()
>             if line:
>                 yield line
> ```
> 文件在首次 `next()` 时打开；生成器被长期持有且未耗尽时，文件可能保持打开。调用方可显式 `close()`；若需要词法作用域保证，改为上下文管理器接口，让调用方在 `with` 中迭代。

## 3. 机制追问

生成器创建时为何没有读取文件？资源应在何时关闭？

> [!note]- 参考答案
> 生成器函数体到首次迭代才执行；资源若在生成器内部打开，应保证迭代完成或关闭时释放，部分消费与异常路径需特别验证。
