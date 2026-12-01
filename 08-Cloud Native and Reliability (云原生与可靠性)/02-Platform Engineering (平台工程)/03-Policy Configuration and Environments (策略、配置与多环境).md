---
study_stage: backlog
review_due:
tags: [topic/cloud-native, topic/security]
---

> [!abstract] 本篇要点
> 配置决定同一产物在不同环境中的行为；策略限制哪些配置允许进入生产，两者都必须可验证和可审计。

# 配置模型

配置应有类型、默认值、必填项、范围和废弃周期。服务启动时一次性校验并在错误时快速失败；不要等第一条请求才发现配置缺失。

环境变量适合简单值，但复杂层级需要配置文件或配置服务。秘密与普通配置分开管理，日志只记录来源、版本和非敏感摘要。

# 多环境交付

开发、测试和生产应尽量使用相同产物与部署机制，差异应显式且尽可能少，例如规模、端点、权限和明确功能开关；还可能有合规、拓扑等必要差异。复制整套配置会让修复无法同步。

功能开关需要负责人、过期时间和监控。长期保留的开关会形成难以测试的组合状态。

# Policy as Code

策略可检查镜像来源、资源限制、特权模式、公开端口、标签和地域要求。策略分层执行：

- 提交阶段快速反馈格式与静态规则。
- 部署阶段拒绝违反安全与治理要求的资源。
- 运行阶段发现漂移与异常行为。

策略应包含清晰错误信息、测试和例外流程。无法解释的拒绝会促使团队绕过控制。

# 配置契约和环境晋升

每项配置记录类型、单位、范围、默认值、是否敏感、动态/静态生效方式和废弃版本。启动时输出非敏感配置摘要与来源，便于判断实例实际加载了什么；动态配置则需要版本、校验、原子切换和 last-known-good。

以 `DB_POOL_MAX` 为例：类型为整数，单位为连接数，允许范围由数据库总连接预算和服务最大副本数共同决定；缺失时是否允许默认值要明确，不能随手设成 100。配置验证应同时检查单实例 `DB_POOL_MAX` 和 `max_replicas × DB_POOL_MAX`，否则自动扩容后可能把数据库连接耗尽。密码则只保存秘密引用，不把明文写进环境差异文件或启动日志。

```text
same artifact digest
 dev config -> test config -> production canary -> production
```

环境晋升的是已测试制品和声明，不是在每个环境重新构建。配置变化与代码变化一样经过 diff、评审、灰度和回滚；数据库端点、权限和资源规模等差异要显式，不通过复制整目录长期分叉。

# 策略执行层次

策略可以在 schema 校验、CI、Kubernetes admission 和运行时审计多个阶段执行。越早反馈越便宜，越靠近运行环境越能看到真实对象；关键规则通常需要两者组合。

拒绝规则应返回对象、字段、违反原因和修复建议。例外包含申请人、业务原因、补偿控制和到期时间，并进入审计；没有到期的例外会逐渐变成永久漏洞。

策略测试至少包含允许、拒绝和例外样本。策略升级先以 audit 模式观察现有对象，再逐步 enforce，避免一次更新阻断所有部署。对策略引擎不可用时是 fail-open 还是 fail-closed，需要按风险和可用性明确决定。

例如“生产 Pod 不得使用 privileged 容器”：允许样本是非特权 Pod；拒绝样本是 `securityContext.privileged: true`；例外样本还需限定 namespace、负责人和到期时间。分别在静态校验与 admission 阶段验证，记录真实 API 拒绝信息。Kubernetes `ValidatingAdmissionPolicyBinding` 的 `Audit`、`Warn`、`Deny` 是不同动作，不应把“仅审计”写成“已阻断”。[Kubernetes Admission Policy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)

# Feature flag 与秘密

功能开关应有 owner、创建/到期时间、目标规则、默认值和监控。发布完成后及时清理旧分支；权限控制开关不能只在前端判断。

秘密系统保存值，部署配置只保存引用。工作负载通过短期身份获取秘密，轮换时允许新旧凭据短暂重叠并验证消费者已切换。任何渲染、plan、错误日志和调试 bundle 都要检查是否泄密。

官方参考：[Kubernetes Validating Admission Policy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)。

# 变更安全

配置变更也需要评审、灰度、回滚和审计。兼容性涉及旧实例、新实例和共享数据；“只改 YAML”并不代表风险低。

# 一次配置和策略变更

假设生产数据库连接上限 100，其中其他应用与运维预留 20；订单服务最多 4 个实例，每实例连接池上限 15，则预算为 4 × 15 = 60，不超过剩余 80。若滚动发布允许额外 2 个实例，峰值变为 6 × 15 = 90，超出剩余预算；应降低池大小、减少峰值实例数或调整数据库容量，并考虑重试和连接泄漏。只验证单实例配置会漏掉这个失败场景。

动态配置先解析、校验并完整生成新版本，再原子替换；失败保留上次有效值并告警。启动必需配置缺失应失败，但动态配置服务故障不一定要杀掉正在服务的进程：是否使用旧值须按安全性和业务时效决定。生产秘密应经受控秘密系统传递；环境变量不是天然保密边界，可能通过进程环境、诊断或日志暴露。

以下 Python 是**教学模型，不是 Kubernetes 策略引擎**：输入副本峰值、单实例连接池上限与可用预算，断言允许和拒绝案例；不访问任何服务。实际预算还须纳入其他客户端、发布 surge、后台任务及数据库实际限制。

```python
def within_budget(peak_instances, pool_max, budget):
    if min(peak_instances, pool_max, budget) < 0:
        raise ValueError("values must be non-negative")
    return peak_instances * pool_max <= budget

assert within_budget(4, 15, 80) is True
assert within_budget(6, 15, 80) is False
assert within_budget(4, 20, 80) is True
print("allow, deny, boundary: OK")
```

Kubernetes 的 `ValidatingAdmissionPolicy` 自 v1.30 稳定；至少需要策略及对应 binding 才生效。`Deny` 与 `Warn` 不能同时配置；`Audit` 仅记录，`Warn` 返回警告。`failurePolicy` 处理表达式求值等策略失败，与表达式正常返回 false 后 binding 的 `validationActions` 不同；具体作用域、操作和版本需核实。Admission 检查匹配的请求，不会自动修复历史对象；运行时审计和既有资源扫描仍需单独配置。参见 [Kubernetes 官方说明](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)。

# 考察题目

## 1. 动手题

写规则禁止镜像使用 latest、容器以 root 运行和明文密钥；用两份配置验证通过与拒绝。

> [!note]- 验收要点
> 策略在 CI 或部署入口执行，报错能指出具体字段与修复方向。

## 2. 机制追问

多环境配置如何避免“测试通过、生产失败”？

> [!note]- 参考答案
> 把非密配置、密钥、策略和环境差异显式建模，验证变更与漂移；关键约束在 CI 和部署时执行，不能依赖人工记忆。
