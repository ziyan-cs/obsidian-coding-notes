---
study_stage: backlog
review_due:
tags: [topic/ai, topic/testing]
---

> [!abstract] 本篇要点
> 把“感觉模型变好了”变成可复现的评估：定义任务、样本、评分器、基线、切片和发布阈值，同时识别数据泄漏、评分偏差和线上分布漂移。

# 从产品目标到评估任务

先写清输入、允许输出、成功条件和失败代价。例如“客服回答准确”过于含糊，应拆成：答案是否被给定证据支持、是否完整回答问题、引用是否指向正确片段、无权限内容是否拒答、延迟和成本是否在预算内。

```text
business outcome
  -> task definition
  -> representative dataset + risk slices
  -> scorer and human rubric
  -> baseline and release threshold
  -> online monitoring and feedback loop
```

端到端成功率最接近用户价值，但难以定位根因；组件指标用于诊断：

- Retrieval：recall@k、MRR/nDCG、命中证据、权限过滤正确率。
- Generation：事实支持、完整性、格式遵循、拒答与引用正确率。
- Tool use：工具选择、参数、调用顺序、任务完成与副作用。
- System：P50/P95/P99、token、费用、缓存命中、超时与降级。
- Safety：提示注入抵抗、敏感信息泄漏、越权动作和不安全输出。

# 构建可信数据集

样本来源包括真实任务脱敏、专家编写、历史故障、合成边界和对抗样本。随机抽样只能表示平均流量，还需按语言、租户、文档类型、问题难度、长上下文、冷门实体和高风险动作建立 slice。

划分训练、开发和测试集时防止同一文档、模板或近重复问题跨集合泄漏。每条样本保存来源、版本、授权、预期行为、评分规则和敏感级别；生产数据进入评估集前需要用途授权、最小化和保留策略。

测试集不是一次性资产。线上新失败经人工确认后进入回归集，但要避免只收集“被用户投诉的失败”造成选择偏差。模型、prompt、索引、文档和工具 schema 变化都应能追溯到对应评估版本。

# 评分器与不确定性

精确匹配适合 JSON、分类和确定答案；规则评分适合 schema、引用和权限；专家标注适合开放任务。LLM-as-judge 可扩大覆盖，但可能受提示、位置、长度、模型偏好和同源偏差影响。

使用自动评分器时：

1. 定义清晰 rubric 和可观察证据。
2. 用人工双标样本校准一致性。
3. 随机交换候选顺序，避免位置偏差。
4. 保存评分理由但不把理由当成真值。
5. 对接近阈值和高风险失败进行人工复核。

比较两个方案时报告样本量、各 slice 结果和置信区间，不只比较总平均。多次采样可估计非确定性，但生产参数固定后仍需按真实调用方式评估。

一个简单的发布规则可以是：总体任务完成率不得显著退化；跨租户泄漏与越权工具调用样本必须 **0 次通过**；P95 延迟和单任务费用不超过已定义预算。这里的“0 次”只表示当前测试集上未发现，不能宣称真实风险为零，因此还需要线上监控、灰度与定期扩充对抗样本。

# 离线结果到线上发布

离线通过不代表线上安全。发布流程应固定模型与依赖版本，先 replay 或 shadow，再小流量 canary；同时观察任务质量、错误、延迟、成本、安全事件和下游业务影响。出现回归时要能回退模型、prompt、检索索引或工具配置。

线上 A/B 实验要预先定义主指标、护栏指标、分流单位和停止条件。用户点击、采纳或重试受 UI、曝光和人群影响，不等价于答案事实正确。严重安全问题不应等待统计显著性才停止实验。

# 最小评估项目

为一个带引用的 RAG API 建立不少于 50 条的小型黄金集，包含正常问题、无答案、过期文档、跨权限、提示注入和长文档。保存检索结果、最终回答、引用、token、延迟和版本；先以简单关键词或单模型方案作基线，再证明新方案在哪些 slice 改善、在哪些 slice 退化。

# 参考资料

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST AI Resource Center](https://airc.nist.gov/)
- [OWASP Top 10 for LLM and GenAI](https://genai.owasp.org/initiative/owasp-top-10-for-llm-and-genai/)

# 一个可复算的配对评估

示意数据中四条问题由同一评分规则人工判定：1 为通过，0 为失败；对同一条输入配对比较。总体通过率可能相同，但新方案可以在一个切片改善、另一个切片退化。

```python
rows = [
    ("normal", 1, 1),
    ("normal", 0, 1),
    ("permission", 1, 0),
    ("permission", 1, 1),
]
def rate(pairs, col):
    return sum(row[col] for row in pairs) / len(pairs)
assert rate(rows, 1) == rate(rows, 2) == 0.75
for name in ("normal", "permission"):
    subset = [r for r in rows if r[0] == name]
    print(name, f"old={rate(subset, 1):.2f}", f"new={rate(subset, 2):.2f}")
assert rate([r for r in rows if r[0] == "permission"], 2) < 1
print("release: blocked by permission gate")
```

预期：`normal old=0.50 new=1.00`、`permission old=1.00 new=0.50`、`release: blocked by permission gate`。这里只是合成的评分演示，并非实测模型；每个切片仅两例，不能估计真实发生率或宣称统计显著。实际比较应先定义样本抽样方式和风险门槛，以独立抽样单位做配对置信区间，必要时按用户或文档聚类；高风险例数不足时明确标记证据不足。

训练集用于拟合参数，开发集用于反复选模型或改 prompt，测试集留作独立最终检查；反复按测试结果调参也会对测试集过拟合。按文档/用户等相关单位分组去重，必要时另留时间外样本以估计未来表现。[Google 数据集划分指南](https://developers.google.com/machine-learning/crash-course/overfitting/dividing-datasets)（核验 2026-11-30）说明了独立测试和测试集反复使用的限制。上线回归集可公开给开发人员，但不能冒充从未参与选择的最终测试集。

# 考察题目

## 1. 动手题

建立 20 条包含正常、边界和拒答场景的评估集；比较两个提示配置并输出逐类错误。

> [!note]- 验收要点
> 样本有预期和评分规则，避免泄漏到调参数据；报告不确定性而非只给总准确率。

## 2. 机制追问

两个提示词在十个样本上胜负各半，能否断定效果相同？

> [!note]- 参考答案
> 不能。样本量与覆盖可能不足；固定任务定义、分层样本和评分规则，分析误差类型与置信区间，并避免评估集泄漏。
