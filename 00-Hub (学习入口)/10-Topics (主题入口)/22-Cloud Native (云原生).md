---
study_stage: reference
review_due:
tags:
  - topic/cloud-native
  - topic/learning
---

> [!abstract] 主题入口：云原生
> 导航页，不解释机制。`cloud-native` 出现在 3 个模块、11 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 云原生在各模块的位置

## 08 云原生与可靠性

- [00-Cloud Native and Reliability Standard (云原生与可靠性标准与自测)](<../../08-Cloud Native and Reliability (云原生与可靠性)/00-Cloud Native and Reliability Standard (云原生与可靠性标准与自测).md>) — 能答：一个 Pod 长期 Pending 时，如何区分资源、taint/affinity、拓扑和 PVC 绑定问题？
- [01-Container Images and Runtime (容器镜像与运行时)](<../../08-Cloud Native and Reliability (云原生与可靠性)/01-Containers and Kubernetes (容器与 Kubernetes)/01-Container Images and Runtime (容器镜像与运行时).md>) — 能答：镜像在本机能运行，在受限容器中启动失败，先检查哪些运行契约？
- [02-Kubernetes Workloads and Networking (Kubernetes 工作负载与网络)](<../../08-Cloud Native and Reliability (云原生与可靠性)/01-Containers and Kubernetes (容器与 Kubernetes)/02-Kubernetes Workloads and Networking (Kubernetes 工作负载与网络).md>) — 能答：Pod 正常运行但 Service 无法访问，排查顺序是什么？
- [03-Configuration Probes and Rollouts (配置、探针与发布)](<../../08-Cloud Native and Reliability (云原生与可靠性)/01-Containers and Kubernetes (容器与 Kubernetes)/03-Configuration Probes and Rollouts (配置、探针与发布).md>) — 能答：把依赖数据库的检查写进 liveness，可能引发什么事故？
- [04-Cluster Scheduling Resources and Storage (集群调度、资源与存储)](<../../08-Cloud Native and Reliability (云原生与可靠性)/01-Containers and Kubernetes (容器与 Kubernetes)/04-Cluster Scheduling Resources and Storage (集群调度、资源与存储).md>) — 能答：Pod 长期 Pending 与运行后 OOMKilled，各自先看什么？
- [05-Kubernetes Troubleshooting and Production Operations (Kubernetes 排障与生产运维)](<../../08-Cloud Native and Reliability (云原生与可靠性)/01-Containers and Kubernetes (容器与 Kubernetes)/05-Kubernetes Troubleshooting and Production Operations (Kubernetes 排障与生产运维).md>) — 能答：部署后请求失败，为什么先看事件、探针和配置版本而不是直接重启 Pod？
- [01-Infrastructure as Code and GitOps (基础设施即代码与 GitOps)](<../../08-Cloud Native and Reliability (云原生与可靠性)/02-Platform Engineering (平台工程)/01-Infrastructure as Code and GitOps (基础设施即代码与 GitOps).md>) — 能答：Git 中配置正确，线上状态却不同，如何判断是漂移还是同步失败？
- [02-Developer Platforms and Golden Paths (开发者平台与黄金路径)](<../../08-Cloud Native and Reliability (云原生与可靠性)/02-Platform Engineering (平台工程)/02-Developer Platforms and Golden Paths (开发者平台与黄金路径).md>) — 能答：服务模板为什么不能只提供一份“能跑”的脚手架？
- [03-Policy Configuration and Environments (策略、配置与多环境)](<../../08-Cloud Native and Reliability (云原生与可靠性)/02-Platform Engineering (平台工程)/03-Policy Configuration and Environments (策略、配置与多环境).md>) — 能答：多环境配置如何避免“测试通过、生产失败”？

## 09 安全工程

- [02-Cloud Identity and Container Security (云身份与容器安全)](<../../09-Security Engineering (安全工程)/02-Identity Cloud and Supply Chain (身份、云与供应链)/02-Cloud Identity and Container Security (云身份与容器安全).md>) — 能答：容器镜像没有漏洞报告，是否就能授予管理员权限？

## 10 AI 系统工程

- [02-GPU Scheduling Containers and Multi Tenancy (GPU 调度、容器与多租户)](<../../10-AI Systems Engineering (AI 系统工程)/03-AI Infrastructure (AI 基础设施)/02-GPU Scheduling Containers and Multi Tenancy (GPU 调度、容器与多租户).md>) — 能答：显存看似够用，多个模型仍会 OOM，可能漏算了什么？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：cloud-native -->
