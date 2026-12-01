---
study_stage: backlog
review_due:
tags: [language/python, topic/project-delivery]
---

> [!abstract] 本篇要点
> 按约束选语言；先用单语言完成闭环，只有边界、收益和维护责任清楚时才引入第二种语言。

| 任务 | 首选 | 选择依据 |
| --- | --- | --- |
| 高性能网络核心、现有底层设施 | C++ | 精细控制资源、内存布局与延迟 |
| 业务 HTTP/gRPC 服务 | Go | 并发模型、部署与标准库取得平衡 |
| API 回归、日志分析、数据生成 | Python | 表达快速、库丰富、适合自动化 |
| 竞赛算法与基础训练 | C++ | STL、性能与校招语境匹配 |

# 先选协作边界

语言之间的边界应比语言内部接口更粗，避免每次小函数调用都跨越进程或 FFI。

| 边界 | 适合场景 | 代价与风险 |
| --- | --- | --- |
| CLI + stdin/stdout | 构建工具、离线转换、一次性任务 | 启动进程有成本；要定义退出码和输出协议 |
| 文件/对象存储 | 批处理、报表、数据交换 | 延迟高；需要原子写、版本和清理策略 |
| HTTP/gRPC | 独立部署的在线服务 | 网络失败、超时、重试和兼容性都要设计 |
| 消息队列 | 异步任务与削峰 | 重复、延迟、乱序是正常输入 |
| FFI/共享库 | 确有证据的进程内热点 | ABI、内存所有权、崩溃隔离和发布最复杂 |

默认优先“独立进程 + 明确协议”。FFI 只有在调用频率、复制开销或延迟确实成为瓶颈，并且团队能承担 ABI 和内存安全责任时才考虑。

# 契约与失败语义

跨语言契约至少声明：

1. 输入输出的 schema、字段含义、单位、编码与版本。
2. timeout、取消与最大消息大小。
3. 哪些错误可重试，重试是否幂等。
4. 谁拥有资源、谁负责部署、升级、监控和回滚。
5. 兼容策略：新增可选字段通常比改变既有字段含义安全。

```text
Python regression tool
        |
        | HTTP contract: schema + deadline + request_id
        v
Go API service ---- database
        |
        +---- optional C++ component behind a coarse, measured boundary
```

一次调用可能出现“服务完成处理，但响应在网络中丢失”。调用方因此重试时，服务必须用幂等键或业务唯一约束避免重复副作用。不能把“客户端看到 timeout”直接等同于“服务端没有执行”。

# 三种语言在项目中的位置

一个合理练习是：Go 提供待办事项 API；Python 负责生成测试数据、执行回归和分析日志；C++ 只作为独立的连接池或序列化实验，不强行嵌入业务进程。每个部件都能单独测试、启动与替换，才算形成边界。

不要为了“技术栈丰富”把小项目拆成三种语言。下列情况通常不值得混用：

- 只有几十行可直接重写的逻辑。
- 没有性能测量，只凭“某语言更快”。
- 协议、部署、监控无人负责。
- 跨语言调试成本超过组件本身价值。

# 决策检查

> [!info]- 关联
> - 并发工具：[04-Async IO and Concurrency (异步 I-O 与并发)](<./04-Async IO and Concurrency (异步 I-O 与并发).md>)


# 一个可运行的进程协议

Python 既可作为调用方也可先模拟被调用方，先验证协议再替换为 Go/C++ 实现。以下是完整 Python 3.11+ 脚本：子进程每次读取一个 JSON 行，返回版本与结果；stdout 只放协议，诊断应写 stderr。运行会检查成功、缺字段和版本不支持。此示例仅用于可信的小输入，不是公网服务。

```python
import json
import subprocess
import sys

worker = r"""
import json, sys
for line in sys.stdin:
    try:
        msg = json.loads(line)
        if not isinstance(msg, dict) or type(msg.get('version')) is not int or msg['version'] != 1:
            raise ValueError('unsupported version')
        value = msg.get('value')
        if type(value) is not int or not 0 <= value <= 100:
            raise ValueError('invalid value')
        reply = {'version': 1, 'result': value * 2}
    except (ValueError, TypeError):
        reply = {'version': 1, 'error': 'invalid_request'}
    print(json.dumps(reply), flush=True)
"""

def call(message):
    completed = subprocess.run(
        [sys.executable, '-c', worker], input=json.dumps(message) + '\n',
        text=True, encoding='utf-8', capture_output=True, timeout=2, check=True,
    )
    return json.loads(completed.stdout)

assert call({'version': 1, 'value': 3}) == {'version': 1, 'result': 6}
assert call({'version': 1})['error'] == 'invalid_request'
assert call({'version': 2, 'value': 3})['error'] == 'invalid_request'
print('process contract OK')
```

`timeout` 到期表示调用方等待结束，不证明子进程此前没有副作用；`subprocess.run` 超时会终止并等待其直接子进程，但不保证清理其自行启动的后代。生产协议还需限制输入输出大小、处理非零退出与格式错误，明确最大整数、换行转义及幂等性；示例每次创建新进程，没有测量性能，也未实际运行 Go 或 C++。


# 考察题目

## 1. 动手题

定义三种语言之间的 JSON/RPC 契约，写一个成功样本和一个超时/字段缺失样本，分别从两端验证。

> [!note]- 验收要点
> 契约明确编码、版本、错误码、deadline 和所有权；跨进程边界不能传裸指针。

## 2. 机制追问

把 C++ 库直接嵌入 Go 服务与通过进程/协议调用，各有什么边界？

> [!note]- 参考答案
> 直接绑定可能引入 ABI、内存所有权和崩溃传播问题；进程/协议隔离较强但有序列化和运维成本。应先定义数据、错误、超时和版本契约。

## 3. 边界自测

把调用方换成 Go，是否可以直接传 Python 对象的内存地址？

> [!note]- 参考答案
> 不可以：进程地址空间和对象表示独立，应按双方约定编码为字节并校验；即使同进程 FFI，也必须明确 ABI 与所有权。
