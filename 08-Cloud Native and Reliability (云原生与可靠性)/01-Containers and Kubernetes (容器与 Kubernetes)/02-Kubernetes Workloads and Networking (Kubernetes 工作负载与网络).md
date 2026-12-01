---
study_stage: backlog
review_due:
tags: [topic/cloud-native, topic/networking]
---

> [!abstract] 本篇要点
> Kubernetes 用声明式 API 和控制器把“期望状态”持续协调为“实际状态”。先理解 Pod、Controller、Service 和调度边界，再学习 YAML；不要把它当成一组需要背诵的 kubectl 命令。

# 集群与控制循环

```text
kubectl / CI
     |
     v
API Server ---- etcd
     |
     +---- Scheduler --------> choose Node
     |
     +---- Controllers ------> reconcile desired vs actual
                                  |
                    +-------------+-------------+
                    |                           |
                  Node A                      Node B
             kubelet + runtime          kubelet + runtime
                    |                           |
                   Pods                        Pods
```

API Server 是资源操作入口；etcd 保存集群状态；scheduler 为未调度 Pod 选择节点；controller 不断观察差异并采取动作；kubelet 负责让本节点 Pod 规格落地。一次 `kubectl apply` 成功只表示 API 接受对象，不代表应用已经 Ready。

Pod 是最小部署单元，内部容器共享网络命名空间和声明的卷，适合紧密耦合的 sidecar/init container，不是把任意服务塞在一起的“小虚拟机”。Pod 可被替换，应用不能依赖它的名称、IP 或本地临时文件永久存在。

一个具体协调过程：创建 replicas=3 的 Deployment 后，Deployment controller 管理 ReplicaSet，ReplicaSet 补足 Pod；scheduler 为每个未绑定 Pod 选择节点，节点 kubelet 再通过运行时拉取镜像、挂载并启动容器。EndpointSlice controller 根据 Service selector 与 Pod 标签维护 EndpointSlice，网络数据面再依据 endpoint 实现转发。各控制环异步工作，任一环节失败都可能让已接受的对象迟迟无法服务。

# Workload Controller（工作负载控制器）

| 资源 | 适用场景 | 关键语义 |
| --- | --- | --- |
| Deployment | 无状态、可互换副本 | 管理 ReplicaSet，支持滚动更新 |
| StatefulSet | 稳定身份或持久卷的有状态副本 | 有序身份与卷绑定，不自动保证数据库一致性 |
| DaemonSet | 每节点一个 agent | 日志、监控、网络或存储组件 |
| Job / CronJob | 有结束条件的批任务 | 重试、并行度、截止时间和幂等 |

Controller 只能根据探针和对象状态协调，不理解业务事务。副本数增加也不会自动解决共享状态、热点、下游容量或幂等问题。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels: { app: api }
  template:
    metadata:
      labels: { app: api }
    spec:
      containers:
        - name: api
          image: registry.example/api@sha256:...
          ports:
            - containerPort: 8080
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { memory: 256Mi }
```

镜像使用不可变 digest 可以避免同一 tag 指向不同内容。`requests` 参与调度与资源保障；`limits` 的 CPU/内存行为不同，设置前要理解 throttling、OOM 与应用负载。

上面的 `registry.example/api@sha256:...` 是占位符，替换成真实镜像与完整 digest 后才能应用。仅有 Deployment 时，Pod IP 仍不稳定；下面的 Service 与 Deployment 使用同一个 `app: api` 标签，把 Service 的 80 端口转发到容器监听的 8080 端口：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  type: ClusterIP
  selector: { app: api }
  ports:
    - port: 80
      targetPort: 8080
```

这只创建**集群内部**服务入口；要从集群外访问，还需按环境选择 Gateway/Ingress、LoadBalancer 或其他入口。Service 不会替应用修复错误监听地址，也不保证下游调用成功。

# Service 与网络路径

Pod IP 会变化。Service 用 selector 选择一组后端 Pod，并提供稳定虚拟地址与服务发现；Ingress 或 Gateway API 处理进入集群的 HTTP/TLS 流量。它们不自动提供业务认证、授权和幂等。

排查请求路径时逐层确认：

1. DNS 是否解析到预期 Service。
2. Service selector 是否匹配 Pod label，EndpointSlice 是否有 Ready endpoint。
3. Pod 是否监听正确地址与端口，而不是只监听 `127.0.0.1`。
4. NetworkPolicy、CNI、节点网络和入口控制器是否允许流量。
5. 应用是否因下游超时、连接池或资源限制而慢。

最小验证顺序：`kubectl get deploy,pod,svc -o wide` 看对象与副本；`kubectl get endpointslice -l kubernetes.io/service-name=api` 看实际后端；从同 namespace 的测试 Pod 请求 `http://api/`，再从应用日志核对请求。DNS、Service 端口、EndpointSlice 和 Pod 本地监听是四个独立故障点。

# 调度、容量与故障

- Pod 重启不等于节点故障迁移；Controller 会根据实际状态创建替代副本。
- anti-affinity 或 topology spread 用于避免副本集中在同一故障域，但会增加调度约束。
- requests 过低会导致节点过度承诺，过高则可能 Pending；容量规划应基于真实指标。
- 临时磁盘、PID、连接数和下游配额同样可能成为资源边界。
- 优雅终止需要应用处理 SIGTERM、停止接流量、排空请求，并与 `terminationGracePeriodSeconds` 配合。

## 架构自测

从一次 Deployment 更新开始，说明 API Server、controller、scheduler、kubelet、Pod 和 Service 分别做什么；再解释一个 Pod Running 但请求仍失败时应检查哪些层。
> [!note]- 参考答案
> API 接受模板后，Deployment/ReplicaSet 控制器创建替代 Pod，scheduler 绑定节点，kubelet 启动容器；Service 利用标签与 EndpointSlice 提供稳定入口。Running 不代表 Ready：再核对探针、端点、端口、DNS、网络策略及下游。

官方参考：[Kubernetes Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/) · [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) · [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

# 考察题目

## 1. 动手题

部署两个副本与 Service，故意改错 selector 和 targetPort；用 Endpoint、事件与请求验证定位。

> [!note]- 验收要点
> 能分别发现无 Endpoint 与端口错配；修复后通过分别核对各后端或充分观察请求和日志，验证两个副本均可服务；少量请求受连接复用等影响，不保证均匀分发。

## 2. 机制追问

Pod 正常运行但 Service 无法访问，排查顺序是什么？

> [!note]- 参考答案
> 核对 selector 与 Endpoint、容器监听地址和端口、readiness、Service/targetPort、网络策略及 DNS；Pod Running 不代表流量已被路由。

## 3. 定位题：标签与端口

Pod 标签是 `app: api`、监听 8080；Service selector 写成 `app: web`。修正 selector 后仍无法访问，发现 targetPort 为 9090。分别预期什么证据？

> [!note]- 参考答案
> 首先 selector 不匹配，正常情况下没有匹配后端；修正后检查 EndpointSlice 中地址及 ready 条件。目标端口错误仍可能导致连接失败，即使 endpoint 已存在；将 targetPort 改为 8080 后再请求验证。连接复用或负载分配不保证少量请求必定命中两个副本。
