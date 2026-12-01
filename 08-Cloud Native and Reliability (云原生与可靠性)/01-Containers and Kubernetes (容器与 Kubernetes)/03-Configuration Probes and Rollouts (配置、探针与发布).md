---
study_stage: backlog
review_due:
tags: [topic/cloud-native, topic/reliability]
---

> [!abstract] 本篇要点
> 可交付的 Kubernetes 服务必须把配置、秘密、健康、发布和观测设计成运行时契约。探针不是装饰，Secret 也不是天然加密；每个配置项都要能安全变更和回滚。

# ConfigMap 与 Secret

ConfigMap 保存非敏感配置，Secret 保存敏感数据对象，但 Kubernetes Secret 默认并不等于“已安全加密”：访问 API 或底层 etcd 的权限仍是关键风险，需要启用静态加密、严格 RBAC，并限制哪些 workload 能引用 Secret。

配置注入方式：

- 环境变量：简单，但进程通常无法自动看到更新，且可能进入诊断信息。
- 卷文件：适合证书和结构化配置。更新向 Pod 投射有传播延迟，应用还须正确 reload；通过 `subPath` 挂载的 ConfigMap/Secret 文件不会自动收到更新。
- 配置服务/API：支持动态更新，但引入可用性、缓存、版本和权限问题。

配置要有 schema、默认值、启动校验和版本。无法识别的关键配置应 fail fast；动态配置更新要先校验、再原子切换，并保留最后一个可用版本。环境变量方式注入的 ConfigMap/Secret 值不会在运行进程中自动更新，通常需要重建 Pod。[ConfigMap 更新规则](https://kubernetes.io/docs/concepts/configuration/configmap/)

# Startup、Readiness 与 Liveness

三类探针回答不同问题：

- startupProbe：慢启动应用是否已经完成初始化；成功前抑制 liveness/readiness 的干扰。
- readinessProbe：当前实例是否可以接收新流量；失败时对应 EndpointSlice endpoint 通常变为 not ready、停止接收普通 Service 流量，而不是一定从对象移除；也不因 readiness 单独重启。`publishNotReadyAddresses` 等配置会改变这一默认行为。
- livenessProbe：进程是否陷入无法自行恢复的状态；失败会触发重启。

不要让 liveness 依赖数据库、缓存等共享下游，否则下游故障可能导致所有 Pod 同时重启。readiness 可以反映关键依赖，但要防止短抖动造成流量雪崩。探针超时和阈值必须覆盖最坏但仍健康的响应时间。

```yaml
startupProbe:
  httpGet: { path: /startup, port: 8080 }
  failureThreshold: 30
  periodSeconds: 2
readinessProbe:
  httpGet: { path: /ready, port: 8080 }
  periodSeconds: 5
livenessProbe:
  httpGet: { path: /live, port: 8080 }
  periodSeconds: 10
```

探针失败不是瞬时的：kubelet 按配置周期检测，连续失败达到 `failureThreshold` 才采取对应动作；startup 成功后才开始另两类探针。上例 startup 的 30 次、2 秒是约一分钟的预算，实际时间还受探测耗时、调度及其他配置影响，并非严格计时器。HTTP 成功与否还要看响应状态；要在应用实现对应端点，YAML 不会自动创建它们。[探针机制](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#container-probes)

# 发布与回滚

滚动发布同时存在新旧版本，因此接口、数据库 schema、消息格式和缓存 key 必须在过渡期兼容。推荐顺序是 expand → deploy → migrate traffic → contract，而不是先删除旧字段再部署新代码。

发布前明确：

- `maxUnavailable` 与 `maxSurge` 如何影响容量。
- 新版本 readiness 成功的真实条件。
- preStop、SIGTERM 和 termination grace 是否足够排空请求。
- 失败指标、停止条件、回滚命令和数据库回退策略。
- 旧版本是否能读取新版本写入的数据。

Deployment 回滚只能恢复 Pod template，不能自动回滚外部数据库、消息或对象存储中的状态。高风险变更使用 canary 或分批发布，并让指标决定是否继续，而不是只等待固定时间。

小型练习：将镜像从版本 A 更新到 B，先执行 `kubectl rollout status deployment/api` 并观察新 Pod readiness 与 EndpointSlice，再注入错误配置使新 Pod 不就绪，查看 Deployment events；确认旧副本是否仍可服务后运行 `kubectl rollout undo deployment/api`。记录的是 Deployment 模板变化，不要在这个实验里修改生产数据库。

# 观测与排障

最小证据链：

```bash
kubectl get deploy,rs,pod,svc,endpointslice
kubectl describe pod <pod>
kubectl logs <pod> --previous
kubectl get events --sort-by=.lastTimestamp
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>
```

排障顺序：对象是否创建 → Pod 是否调度 → 容器是否启动 → 探针是否通过 → Service 是否有 endpoint → 网络是否可达 → 应用依赖是否健康。

应用日志写 stdout/stderr 并使用结构化字段；指标至少覆盖请求率、错误率、延迟、资源饱和度和队列积压；trace 需要贯穿入口与下游。Kubernetes 自身事件与日志有保留和格式边界，生产环境需要独立的集中存储、告警和关联标识。

# 交付验收

- [ ] 镜像不可变、非 root、无构建凭据，依赖与来源可追踪。
- [ ] requests、limits、探针和优雅关闭经过故障测试。
- [ ] 配置与 Secret 不进入镜像，权限遵循最小化原则并可轮换。
- [ ] 发布过程中至少验证一条成功请求、一个预期失败和一次回滚。
- [ ] 能解释 Pending、CrashLoopBackOff、OOMKilled、ImagePullBackOff 和 Ready=false 的证据入口。
- [ ] 数据库或缓存不可用时，不会因探针设计引发全量重启风暴。

## 发布自测

说明一次新版本从镜像进入 Deployment，到 Pod Ready、Service 接流量、指标确认成功的完整过程；指出代码回滚不能自动撤销哪些外部状态。

> [!note]- 参考答案
> Deployment 模板更新触发新 ReplicaSet，调度和启动后探针确认 Ready，EndpointSlice 和数据面异步更新，随后以真实请求、错误率与延迟验证；回滚模板不撤销数据库、消息或外部副作用。

官方参考：[Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) · [Configure Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) · [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

# 考察题目

## 1. 动手题

给服务配置 startup/readiness/liveness，注入数据库故障并滚动发布新版本。

> [!note]- 验收要点
> 依赖故障导致实例暂不接流量而非无意义重启；失败版本可回滚。

## 2. 机制追问

把依赖数据库的检查写进 liveness，可能引发什么事故？

> [!note]- 参考答案
> 数据库短暂故障会让所有实例反复重启，扩大故障；liveness 检查进程是否需重启，readiness 表示能否接流量，startup 保护慢启动。

## 3. 推演题：慢启动与回滚

初始化约 40 秒，startupProbe 的 periodSeconds=2、failureThreshold=30；数据库短暂不可用时 readiness 失败。分别预测启动阶段、流量和回滚边界。

> [!note]- 参考答案
> 若启动探测在失败阈值前成功，liveness/readiness 才开始；约 60 秒是粗略预算而非精确截止。readiness 失败使该端点通常不再作为普通 Service 流量目标，不因此单独重启；回滚 Deployment 模板不会恢复已修改数据库数据。应结合超时、传播延迟与实际负载验证。
