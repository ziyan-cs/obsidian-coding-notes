---
study_stage: backlog
review_due:
tags: [topic/consistency, topic/distributed-systems, topic/project-delivery, topic/reliability]
---

> [!abstract] 本篇要点
> 配置中心应将配置作为不可变、可验证、可回滚的发布物；watch 是通知加速器，版本化拉取才是恢复事实。
>
> 客户端须能在断连后按版本重新拉取并原子切换有效配置；历史不修改，回滚通过发布已知安全的新版本完成。

# 最小范围

- namespace / key / version / value / author / timestamp。
- client 拉取、版本比较、watch 通知、校验与回滚。
- 不做跨地域强一致和复杂权限系统。

# 必答问题

- 配置格式错误谁拦截？发布前还是客户端加载时？
- 通知丢失后如何补偿？客户端如何重新同步？
- 灰度发布如何定义目标集合与回滚点？
- 配置生效是否需要原子切换？

# 配置发布的最小记录

```json
{"namespace":"checkout","key":"rate_limit","version":17,"value":"200","author":"ops","created_at":"..."}
```

发布端先校验 schema 和危险范围，再创建新版本；客户端校验版本和值后，将完整新配置构造成新对象再替换旧引用。不要逐字段原地修改共享配置，否则请求可能读到半新半旧的状态。

# API、版本与存储模型

把一次发布建模为不可变 revision，而不是直接覆盖 key：

```text
namespace -> revision 17 -> complete configuration snapshot
          -> revision 18 -> complete configuration snapshot
release: revision 18 -> target group canary-a
```

最小 API 包含创建草稿/校验、发布 revision、按 namespace 和版本拉取、获取当前 release、watch 变更以及回滚。写接口带幂等键；发布使用 compare-and-swap 或期望基线版本，防止两名操作者互相覆盖。

数据库保存 revision、内容摘要、schema 版本、作者、审批人和时间；内容较大时存对象存储并在数据库保存不可变引用。审计记录单独追加，不允许普通发布者修改历史。

# Watch 是提示，拉取才是事实

客户端启动时先拉当前版本，再建立 watch。收到通知后只获得 namespace/version，随后拉取完整配置、验证 checksum/schema，并构造新对象原子替换。watch 断线后携带 last seen version 重连；服务端无法补齐历史时要求客户端重新拉当前快照。

这里有一个易漏的窗口：客户端拉到 revision 17，尚未建立 watch 时服务端发布 18。如果 watch 只监听“连接建立后的新事件”，18 会永久错过。协议必须支持从已读 revision 17 开始补发后续版本；若历史已被裁剪，服务端明确要求全量重新拉取。周期性对账是额外保险，不是掩盖这个竞态的主要设计。

```text
start -> fetch current -> validate -> activate
     -> watch(version changed)
     -> fetch new -> validate -> atomic swap -> report status
```

通知可能重复、延迟或丢失，因此客户端按版本幂等处理，并周期性对账。若新配置无法解析，继续使用 last-known-good，报告失败并告警；不能把坏配置激活一半。

客户端按当前目标范围的单调发布序号判断新旧，而不是只比较内容 revision；回滚创建更高序号的 release，指向或复制历史安全内容。迁组时需重新获取当前目标及其发布序号，不直接比较不同目标范围的序号；同一目标内忽略过期通知。这样既可处理乱序，又保留可审计的回滚动作。服务端记录目标集合与各客户端激活回执，不能只靠 watch 发送成功判断发布完成。

# 灰度、权限与故障边界

发布目标可以按实例标签、用户组或百分比分组，但同一实例必须稳定落在同一组。先观察 canary 的业务 SLI 和配置加载状态，再扩大范围。回滚创建指向旧内容的新 release，保留完整审计链。

RBAC 至少区分读取、编辑、发布和管理权限；敏感配置不应以明文混入普通配置，可保存 secret reference 并由运行时身份读取秘密系统。所有管理操作记录 actor、source、diff 摘要和结果。

服务端不可用时，客户端继续使用本地加密/受保护的 last-known-good，并限制最大陈旧时间。首次启动且无本地版本时应显式失败或进入受限模式，不能静默使用空配置。

# 实验和指标

- 两个发布者基于同一旧版本提交，验证冲突检测。
- watch 丢通知、重复通知、乱序通知和断线重连。
- 新版本 schema 错误，验证旧版本仍在服务。
- 灰度一半失败，验证停止推广并回滚。
- 服务重启和数据库短暂故障，验证客户端不读到半成品。

监控发布成功/失败、传播延迟、各版本活跃实例数、watch 连接、重连、客户端校验失败、last-known-good 年龄与回滚次数。一次发布完成的判据是目标实例报告已激活且业务信号正常，不只是服务端写库成功。

# 验收

- [ ] 配置版本不可变，回滚创建新版本而非改历史。
- [ ] Python 校验器验证 schema 和危险配置。
- [ ] 模拟 watch 断连、漏通知和服务重启。
- [ ] 专门注入“拉取 revision 17 与建立 watch 之间发布 18”的竞态，并验证历史裁剪后的全量重同步。

版本化订阅可参考 [Kubernetes list-then-watch 与 resourceVersion 语义](https://kubernetes.io/docs/reference/using-api/api-concepts/#efficient-detection-of-changes)；本项目不必照搬 Kubernetes API，但必须解决相同的读后订阅窗口。

> [!question]- 项目表达检查：学完后再展开
>
> 配置中心把配置当成带版本的发布物：服务读取的是可验证版本，watch 只是加速通知而不是唯一事实来源；断连后必须能重新拉取并比较版本，回滚通过生成新版本保留审计链。
>

> [!warning] 常见误区
> “所有实例最终拿到同一配置”不等于安全发布。格式校验、灰度目标、回滚点和生效原子性都需要单独设计。

# 动手推演：灰度中的版本与恢复

定义两个不同概念：revision 是不可变配置内容版本；release 是某目标集合的一次发布决定。客户端不能只比较内容 revision：灰度规则变化、实例从 canary 转到普通组，即使内容版本不变也可能需要重新计算目标。为每个 namespace/目标计算单调的发布序号，目标变化时重新获取该目标的当前发布状态，不跨目标直接比较序号；回滚是新 release，指向或复制旧的安全内容，保持审计。

例如客户端读取发布序号 17 后，在建立 watch 前发生 18：服务端必须从 17 之后重放，或在历史不可用时告知客户端全量读取当前 release。客户端校验目标、完整配置、schema 后一次性替换，成功才报告激活；若校验失败则保留旧对象，报告目标版本、当前版本和失败原因。校验和用于检测内容不一致，不能单独证明来源可信，传输与发布身份仍需认证。

**练习与判据**：分别制造拉取与 watch 之间的发布、乱序/重复事件、历史裁剪、灰度迁组与无本地配置冷启动；记录每个客户端的目标 release、实际生效内容和恢复结果。示例为自定义协议推演，不代表实测 Kubernetes 行为。

# 考察题目

## 1. 动手题

实现配置版本发布和灰度客户端拉取，故意让一半客户端失败后回滚。

> [!note]- 验收要点
> 每个客户端可查当前版本与发布记录，回滚恢复到已知可用配置。

## 2. 机制追问

配置发布后部分客户端更新失败，如何保证可追踪与回滚？

> [!note]- 参考答案
> 配置记录版本、目标范围与状态，客户端按版本拉取或确认；灰度观测失败后回滚到已知版本，并保留审计与兼容策略。

> 相关：[[04-Config Center System Design (配置中心系统设计)]]
