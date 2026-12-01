---
study_stage: reference
review_due:
tags:
  - topic/ai
  - topic/learning
---

> [!abstract] 主题入口：AI 系统
> 导航页，不解释机制。`ai` 出现在 3 个模块、13 篇笔记里；条目提示摘自对应笔记；题目和交付说明以原文为准。

# AI 系统在各模块的位置

## 01 基础能力

- [03-Linear Algebra and Numerical Intuition (线性代数与数值直觉)](<../../01-Foundations (基础能力)/03-Mathematics and Reasoning (数学与推理)/03-Linear Algebra and Numerical Intuition (线性代数与数值直觉).md>) — 能答：向量余弦相似度高是否必然代表语义正确？

## 10 AI 系统工程

- [00-AI Systems Engineering Standard (AI 系统工程标准与自测)](<../../10-AI Systems Engineering (AI 系统工程)/00-AI Systems Engineering Standard (AI 系统工程标准与自测).md>) — 原文：完成本专题后，建议交付一个小型、只读的带引用问答服务：有可版本化的文档索引、租户/权限过滤、无答案拒答、12 条入门验证样本与更大规模的后续评估集；同时记录检索候选、引用、模型/索引版本、TTFT、总延迟和单位成功任务成本。再接入一个无副作用工具，用故障注入验证 schema、授权、超时和重试；真正的写操作须另外经过幂等与审批设计。
- [01-Tokens Embeddings and Model Behavior (Token、向量与模型行为)](<../../10-AI Systems Engineering (AI 系统工程)/01-AI Foundations (AI 基础)/01-Tokens Embeddings and Model Behavior (Token、向量与模型行为).md>) — 能答：Embedding 相似度高的文档，为什么仍可能给出错误答案？
- [02-Training Inference and Model Lifecycle (训练、推理与模型生命周期)](<../../10-AI Systems Engineering (AI 系统工程)/01-AI Foundations (AI 基础)/02-Training Inference and Model Lifecycle (训练、推理与模型生命周期).md>) — 能答：模型版本更新后输出变化，如何判断是训练、推理配置还是数据问题？
- [03-Model APIs and Structured Outputs (模型 API 与结构化输出)](<../../10-AI Systems Engineering (AI 系统工程)/01-AI Foundations (AI 基础)/03-Model APIs and Structured Outputs (模型 API 与结构化输出).md>) — 能答：模型返回合法 JSON，是否就能直接执行其中的操作？
- [04-Evaluation Data and Experiment Design (评估数据与实验设计)](<../../10-AI Systems Engineering (AI 系统工程)/01-AI Foundations (AI 基础)/04-Evaluation Data and Experiment Design (评估数据与实验设计).md>) — 能答：两个提示词在十个样本上胜负各半，能否断定效果相同？
- [01-Prompt Context and Tool Calling (提示、上下文与工具调用)](<../../10-AI Systems Engineering (AI 系统工程)/02-LLM Applications and Agents (大模型应用与智能体)/01-Prompt Context and Tool Calling (提示、上下文与工具调用).md>) — 能答：工具 schema 已限制参数类型，为什么还要做运行时授权？
- [02-RAG and Vector Retrieval (RAG 与向量检索)](<../../10-AI Systems Engineering (AI 系统工程)/02-LLM Applications and Agents (大模型应用与智能体)/02-RAG and Vector Retrieval (RAG 与向量检索).md>) — 能答：RAG 回答错误时，如何区分检索失败与生成失败？
- [03-Agent Workflow Evaluation and Safety (Agent 工作流、评估与安全)](<../../10-AI Systems Engineering (AI 系统工程)/02-LLM Applications and Agents (大模型应用与智能体)/03-Agent Workflow Evaluation and Safety (Agent 工作流、评估与安全).md>) — 能答：工具调用通过 schema 校验，却试图访问其他租户的工单，在哪一层拦截？
- [01-Inference Serving Batching and Caching (推理服务、批处理与缓存)](<../../10-AI Systems Engineering (AI 系统工程)/03-AI Infrastructure (AI 基础设施)/01-Inference Serving Batching and Caching (推理服务、批处理与缓存).md>) — 能答：批处理提高吞吐，为何可能让单请求尾延迟变差？
- [02-GPU Scheduling Containers and Multi Tenancy (GPU 调度、容器与多租户)](<../../10-AI Systems Engineering (AI 系统工程)/03-AI Infrastructure (AI 基础设施)/02-GPU Scheduling Containers and Multi Tenancy (GPU 调度、容器与多租户).md>) — 能答：显存看似够用，多个模型仍会 OOM，可能漏算了什么？
- [03-AI Observability Cost and Security (AI 可观测性、成本与安全)](<../../10-AI Systems Engineering (AI 系统工程)/03-AI Infrastructure (AI 基础设施)/03-AI Observability Cost and Security (AI 可观测性、成本与安全).md>) — 能答：AI 请求成功返回，为何仍可能是产品失败？

## 11 项目实践

- [05-Secure AI Agent Platform (安全 AI Agent 平台)](<../../11-Projects (项目实践)/02-Backend Projects (后端项目)/05-Secure AI Agent Platform (安全 AI Agent 平台).md>) — 能答：Agent 工具返回“成功”但审计记录缺失，平台还能证明操作合规吗？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：ai -->
