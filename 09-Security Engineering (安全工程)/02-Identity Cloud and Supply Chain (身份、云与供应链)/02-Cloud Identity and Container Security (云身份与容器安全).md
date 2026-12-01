---
study_stage: backlog
review_due:
tags: [topic/cloud-native, topic/security]
---

> [!abstract] 本篇要点
> 云环境的核心安全边界是身份、权限和工作负载隔离；容器镜像只是交付格式，不自动成为强安全边界。

# 身份优先于网络位置

服务不应因为“位于内网”就被默认信任。工作负载身份需要回答：谁在调用、允许执行什么、凭据能用多久、怎样撤销和审计。优先使用平台签发的短期身份，避免把长期云密钥写入镜像、环境模板或代码仓库。

RBAC 权限按 namespace、资源和动词拆分，避免通配符。人类管理员、CI/CD 和在线服务使用不同身份；高风险操作需要更强认证、审批或临时授权。

# 镜像与运行配置

- 使用受维护的最小基础镜像并锁定可追溯版本。
- 多阶段构建隔离编译工具；生成 SBOM，扫描依赖和镜像。
- 默认非 root，移除不需要的 Linux capabilities，启用只读文件系统。
- 限制 CPU、内存、进程数和临时存储。
- 不把 Docker socket、宿主机目录或特权模式暴露给普通工作负载。

正确验证制品签名及签名者身份可帮助确认来源和完整性，扫描用于发现部分已知风险，两者都不证明镜像没有漏洞；运行时配置错误同样可能绕过构建阶段控制。

# Kubernetes 边界

NetworkPolicy 控制允许流量，但能否生效取决于网络插件。Secret 对象不是机密管理终点；还需关注 etcd 加密、访问权限、外部密钥系统和日志泄漏。

Admission policy 可阻止特权容器、未签名镜像和危险挂载。Pod Security、seccomp、AppArmor/SELinux 与沙箱运行时提供不同层次限制，应按威胁模型组合。

Kubernetes 的 ServiceAccount token 不等于云角色；若需要云 API，应通过受信任的工作负载身份联合，将集群身份映射到权限受限的云身份。该映射必须约束发行方、audience、namespace 与具体 ServiceAccount，并在云侧限制资源动作。部署前做反向测试：换一个 ServiceAccount 或 namespace 后，是否仍能取得同一权限？

# Pod 到云资源的身份链

优先使用工作负载身份联合：Pod 的 ServiceAccount 经受信任发行方换取短期云凭据，策略同时约束 namespace、service account、audience 和目标角色。避免节点级权限被所有 Pod 继承，也不要把长期 access key 放进 Secret 后永不轮换。

容器基线包括非 root、只读根文件系统、删除 capabilities、seccomp、资源限制和受控卷。镜像固定 digest、扫描并验证来源；admission policy 阻止特权、hostPath、hostNetwork 和未批准 registry。NetworkPolicy 需要同时验证入口和出站，且不能替代应用身份授权。

实验：用普通 Pod 尝试读取其他 namespace Secret、访问 metadata、创建特权容器和连接未授权服务；预期由已正确配置的 RBAC、网络、admission 与云 IAM 分层阻断；分别验证审计或网络遥测是否已启用及有无证据。

参考：[Kubernetes Security Checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)。

# 验证清单

1. 被入侵的 Pod 能访问哪些云 API、Secret 和其他服务？
2. ServiceAccount 是否被无关工作负载共享？
3. 镜像来源、依赖和部署清单能否追溯？
4. 管理员权限如何申请、过期和审计？
5. 节点或容器逃逸时还有哪些隔离层？

**参考资料：** [Kubernetes Security](https://kubernetes.io/docs/concepts/security/) · [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)


## 例子：身份与网络分别判断

假设订单 Pod 调用库存 Pod：入口和出口策略都允许连接，只说明网络可达；库存服务仍须验证调用者身份并检查其是否能读取该资源。反之，身份有权但网络拒绝，连接仍失败。以下是简化的本地逻辑模型，不是 Kubernetes 或 IAM 策略求值器：

```python
def request(egress, ingress, authenticated, authorized):
    return egress and ingress and authenticated and authorized
assert request(True, True, True, True)
assert not request(False, True, True, True)
assert not request(True, True, True, False)
print('允许、网络拒绝、授权拒绝：符合预期')
```

默认无选中策略时 Pod 对相应方向不隔离；多个选中策略的允许规则取并集，不是后写规则覆盖前者。两端分别受出口和入口约束时须同时允许；DNS 等必要出口也需明确考虑。标准 NetworkPolicy 不提供事件日志，节点流量等存在例外，metadata 防护依云平台和插件实现，不能只凭一条策略假定有效。[官方 NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) 描述了这些限制。

Secret 的 Base64 不是加密；上游 Kubernetes 默认 etcd 未加密，发行版或托管服务配置可能不同。应检查实际加密配置和密钥保护。能在 namespace 创建 Pod 的主体通常可通过挂载间接读取该 namespace 的 Secret，不能只检查 `get secret`；`list`/`watch` 也会暴露数据。见 [Kubernetes Secret 安全说明](https://kubernetes.io/docs/concepts/configuration/secret/)。

演练仅在明确授权、隔离的测试集群进行；逐项记录实际策略、拒绝证据和审计配置。网络拒绝日志需网络插件或其他遥测支持，RBAC/admission/云 IAM 的审计也需分别配置，不能保证每次拒绝自动产生事件。

# 考察题目

## 1. 动手题

给容器服务配置最小云权限，故意访问未授权资源并收集拒绝证据。

> [!note]- 验收要点
> 只允许实际所需 API/资源，凭据不在镜像或日志，拒绝行为可审计。

## 2. 机制追问

容器镜像没有漏洞报告，是否就能授予管理员权限？

> [!note]- 参考答案
> 不能。镜像扫描只覆盖已知问题的一部分；运行身份、文件系统、网络和云权限应最小化，并验证凭据暴露与逃逸边界。

> 相关：[[01-Container Images and Runtime (容器镜像与运行时)]]
