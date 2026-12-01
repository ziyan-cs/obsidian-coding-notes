---
study_stage: backlog
review_due:
tags: [topic/ai, topic/security, topic/testing]
---

> [!abstract] 本篇要点
> 将 Agent 视为模型参与决策的有状态工作流，使用显式状态、受限工具、检查点和评估控制可靠性，而不是依赖无限自主循环。

# 工作流状态

任务至少记录输入、当前步骤、已执行工具、结果摘要、预算、错误和终止原因。长任务将检查点持久化，重启后从安全状态恢复，不能重复不可逆副作用。

~~~text
plan -> validate -> act -> observe -> decide
          |                         |
       reject/approve            finish/fail
~~~

状态机比自由循环更容易测试和解释。能够用普通程序确定完成的步骤，不必交给模型决定。

例如“查询订单并创建售后工单”：查询订单是可重试读操作；创建工单是副作用。状态可依次为 `validated → order_loaded → approval_received → ticket_pending → ticket_succeeded`。在 `ticket_pending` 之后超时，任务只能通过幂等键查询工单是否已经创建，不能从头重放整条工作流。模型负责提出下一步，状态转移条件由确定性代码把关。

# 可靠执行与预算

每个任务限制步骤数、墙钟时间、并发、token 和费用，并把取消信号传播到模型、工具与后台任务。工具调用使用幂等键；重试要区分模型服务失败、工具瞬态错误、业务拒绝和结果未知，不能把所有失败都从头执行。

每步记录 `pending/running/succeeded/failed/unknown`、输入摘要、工具调用 ID、结果引用和剩余预算。只有确定未执行的步骤可以直接重试；状态为 `unknown` 时先查询工具侧结果或转人工处理。检查点应在不可逆动作前后持久化。

并行只用于相互独立且结果可安全合并的步骤。转账、发信、创建工单等外部动作通常无法真正回滚，因此需要预览、确认、审批、幂等和人工接管；补偿操作不等于数据库事务回滚。

# 权限与工具边界

工具 schema 只解决结构，不证明调用被授权。运行时还要根据用户、租户、任务和具体资源检查权限，并限制目标、金额、行数、出网、时间和调用次数。模型输出始终是不可信提议，高风险参数由确定性代码重新验证。

提示、检索文档和工具结果都可能携带间接提示注入。系统指令不能被当成秘密保险箱；Secret 不进入 prompt，工具凭据使用最小权限短期身份，未经信任的数据不能自行扩大 Agent 权限。
# 评估体系

离线集覆盖正常、边界、拒答、提示注入、工具故障和多轮任务。指标分开记录任务成功、步骤效率、工具正确率、事实性、安全、延迟和费用。

线上通过采样审查、用户反馈和业务结果发现漂移，但不能直接把敏感生产对话无边界地作为训练数据。

# 安全与人工控制

高风险动作展示计划、目标对象和影响，让用户明确批准。批准令牌绑定具体参数和有效期，避免一次确认授权后续任意操作。

参考：[OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)。风险清单用于建立测试覆盖，不替代具体系统的威胁建模与权限验证。

# 从状态到可恢复行为

Agent 在这里指模型参与选择下一步的程序，不意味着模型拥有自主权限或每个步骤都要由模型决定。状态机将允许的转移写成程序规则：例如查询成功后才可进入审批，审批绑定对象、操作、参数及期限；过期或参数变化应重新审批。检查点是可持久恢复的状态快照，不自动保证外部动作只执行一次。

以下是**单进程内存模拟**，无真实工单、网络、崩溃恢复或并发。运行 `python3 agent_demo.py`，输出 `succeeded 1`、`denied`。首次创建已生效但响应丢失；用同一键查询到结果，而不是再次提交。反例跨租户被拒绝。

```python
remote = {}
orders = {"A": "t1", "B": "t2"}

def create(key, order):
    if key in remote:
        assert remote[key] == order  # 真实服务要拒绝同键不同参数
    else:
        remote[key] = order
    raise TimeoutError("response lost")

def workflow(tenant, order, key):
    if orders.get(order) != tenant:
        return "denied"
    state = "pending"  # 真实系统须在发送前持久化状态和幂等键
    try:
        create(key, order)
    except TimeoutError:
        state = "unknown"
    if state == "unknown":
        state = "succeeded" if remote.get(key) == order else "unknown"
    return state

assert workflow("t1", "A", "request-1") == "succeeded"
assert len(remote) == 1
assert workflow("t1", "B", "request-2") == "denied"
assert len(remote) == 1
print("succeeded", len(remote))
print("denied")
```

本例刻意只演示已找到结果的分支：查不到不必然证明未执行，取决于目标服务的查询一致性、保留期和协议；无法确认就保持 unknown 或转人工。实际幂等要求服务端原子去重、绑定请求参数、明确定义保留期和并发行为；本地字典及 `assert` 都不是生产实现。

评估时先固定任务集、模型/提示/工具版本和成功判据，划分开发集与独立测试集；分别统计任务完成率、未授权动作数、正确拒绝数、工具错误、延迟和成本，并按正常、注入、故障、租户分片。自动评分器要与人工标注对照，记录分歧；任务结果依赖模型采样，必要时多次运行并报告波动。上线先 shadow 或小流量 canary，明确安全护栏和回滚条件；线上反馈有选择偏差，不能当作无偏测试集。OWASP 的风险清单是威胁建模入口，不是系统安全证明（[Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)，核验 2026-11-30）。

# 考察题目

## 1. 动手题

实现两步工具工作流，第二步制造“结果未知”超时并重试；另测跨租户工具参数。

> [!note]- 验收要点
> 检查点含步骤状态与幂等键；未知结果先查证，跨租户调用在确定性授权层拒绝。

## 2. 机制追问

工具调用通过 schema 校验，却试图访问其他租户的工单，在哪一层拦截？

> [!note]- 参考答案
> 在确定性服务端按用户、租户、任务和目标资源重新授权；schema 只验证结构，模型输出与工具结果都不能扩大权限。

> 相关：[[05-Secure AI Agent Platform (安全 AI Agent 平台)]]
