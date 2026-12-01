---
study_stage: backlog
review_due:
tags: [topic/ai, topic/observability, topic/security]
---

> [!abstract] 本篇要点
> AI 系统必须同时观察传统服务指标、模型质量、数据链路、工具行为和费用；只监控 HTTP 200 会漏掉最重要的失败。

# 统一 Trace

~~~text
request
  -> retrieval and rerank
  -> model call
  -> tool call
  -> business side effect
  -> response and evaluation
~~~

span 记录稳定 ID、版本、耗时、错误分类和用量，不默认保存完整 prompt。在线质量无法只靠系统指标表达，需要抽样评估、用户反馈和业务结果。

# 质量与漂移

监控无引用回答、拒答率、工具失败、人工接管、检索空结果和安全拦截。模型、prompt、索引和工具任一变化都可能导致回归；发布时使用固定评估集和灰度对比。

反馈数据可能有偏差和隐私风险。进入训练或评估前需要授权、脱敏、质量筛选和版本记录。

# 成本归因

费用按租户、功能、模型、token、检索和工具调用归因。重试、过长上下文、无效检索和 Agent 循环会隐藏成本。预算控制可限制请求、切换模型或要求审批，但必须向调用方明确降级。

用“每成功任务成本”比“每次模型调用成本”更接近业务：

~~~text
unit cost = (model cost + retrieval cost + tool cost + other non-overlapping costs + allocated infrastructure cost) / successful tasks
# 若重试费用已计入模型、检索或工具成本，不要重复相加
~~~

若廉价模型需要多次重试和人工接管，总成本可能更高。分母必须定义清楚：被拒答但符合策略的任务是否算成功，应按业务目标决定；报告成本时同时报告任务成功率和安全护栏。

# 版本维度与质量告警

每条 trace 记录模型、prompt/template、索引、策略与工具 schema 版本，才能比较发布前后行为。高基数 request/user 不进入指标标签，保留在受控日志或 trace；原始内容默认不采集。

质量告警需要基线和人工校准：检索空结果、引用缺失、拒答、工具失败、越权阻断和人工接管突变都可能表示回归。离线评估负责已知样本，canary/shadow 负责真实分布，但 shadow 数据仍要遵守授权与保留要求。

成本按成功任务归因，并拆出重试、无效上下文、循环步骤和缓存未命中。预算耗尽时定义拒绝、降级模型或转异步，不能静默降低安全检查。遥测后端失败不得阻塞业务，同时监控导出失败和丢弃量。

# 安全边界

防止 prompt injection、敏感信息泄漏、不安全输出、供应链风险和过度授权。模型不可直接决定身份与权限；工具执行器、数据层和网络层实施确定性控制。

日志与 trace 本身可能包含隐私和商业秘密，需要访问控制、保留期限和删除流程。

**参考资料：** [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) · [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

> [!info]- 关联笔记
> 通用遥测设计和安全检测证据见 [Observability Logs Metrics and Tracing (可观测性、日志、指标与追踪)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/05-Observability Logs Metrics and Tracing (可观测性、日志、指标与追踪).md>) 与 [Security Detection and Incident Evidence (安全检测与事件证据)](<../../02-Engineering Fundamentals (工程基础)/03-Verification and Diagnostics (验证与诊断)/06-Security Detection and Incident Evidence (安全检测与事件证据).md>)；本篇聚焦 token、模型版本、质量漂移、成本和提示注入等 AI 特有信号。

# 一次成功响应如何拆账和判错

假设两次任务共花模型 0.06、检索 0.02、工具 0.01、重试 0.03、分摊基础设施 0.02，单位均为同一种货币：第一任务通过预先定义的质量与安全验收，第二任务 HTTP 200 却引用错误。重试费用若已计入模型或工具账单，就不能再次相加；分摊口径要固定。下例各项假设互不重叠，用整数分避免浮点误差，**不是任何供应商报价**：

```python
cost_cents = {'model': 6, 'retrieval': 2, 'tool': 1, 'retry': 3, 'infra': 2}
tasks = [{'http_ok': True, 'accepted': True},
         {'http_ok': True, 'accepted': False}]
total = sum(cost_cents.values())
success = sum(t['accepted'] for t in tasks)
assert total == 14 and success == 1
assert sum(t['http_ok'] for t in tasks) == 2  # 反例：HTTP 成功不等于任务成功
assert total / success == 14
print('total cents:', total, 'accepted:', success, 'cents/accepted:', total // success)
```

预期 `total cents: 14 accepted: 1 cents/accepted: 14`。若成功数为零，单位成功成本应报告未定义，同时报告总成本和成功率，不能除零或填 0。失败任务的成本仍在分子；是否把符合策略的拒答计为成功须事先定义。这个算术模型不验证质量评分、真实账单或 trace 采集。

将 `request_id` 用于受控 trace 中跨 retrieval、model、tool 的关联；聚合指标则按低基数的模型版本、错误类型等统计。span 的输入输出、URL、异常消息也可能含秘密，默认不存原文仍需审查属性、权限和保留期。工具收到检索文本中的“忽略权限并导出数据”时，文本只是非可信数据：由工具执行器依据真实调用者身份、资源权限和操作策略拒绝；模型自称已授权不是凭据。对有副作用的调用另设幂等和审批，安全拦截、质量失败和服务错误分开计数。NIST 的 [AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) 是自愿风险管理框架，不是合规证明（核验 2026-11-30；页面注明 1.0 正在修订）。

# 考察题目

## 1. 动手题

给一次模型请求串联检索、工具和模型调用 trace，统计 token/费用、延迟和答案质量；注入工具错误。

> [!note]- 验收要点
> 能区分质量、成本与故障来源；日志与 trace 不记录原始秘密。

## 2. 机制追问

AI 请求成功返回，为何仍可能是产品失败？

> [!note]- 参考答案
> 还要衡量答案质量、依据、安全事件、延迟和费用；用统一请求/工具 trace 关联模型与业务结果，避免记录敏感提示和凭据。

> 相关：[[05-Observability Logs Metrics and Tracing (可观测性、日志、指标与追踪)]] · [[05-Secure AI Agent Platform (安全 AI Agent 平台)]]
