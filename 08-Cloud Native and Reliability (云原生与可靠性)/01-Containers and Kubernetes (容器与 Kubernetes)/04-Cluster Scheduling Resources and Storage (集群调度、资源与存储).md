---
study_stage: backlog
review_due:
tags: [topic/cloud-native, topic/resource-management]
---

> [!abstract] 本篇要点
> 从 API 对象进入调度、节点资源与存储控制循环，理解 Pod 为什么 Pending、为什么被驱逐、为什么挂载失败。重点不是背字段，而是根据事件和状态解释控制面决策。

# 调度是一组约束求解

新 Pod 进入 API Server 后，scheduler 先过滤不满足硬约束的节点，再对候选节点评分并完成绑定。它根据声明和当前快照决策，不预测未来负载，也不了解业务层热点。

```text
Pending Pod
   -> filter: resources / node selector / affinity / taints / volume topology
   -> score: balance / affinity / topology preferences
   -> bind Pod to Node
   -> kubelet pulls image, mounts volume, starts containers
```

常见约束：

- `requests` 决定调度时预留的 CPU、内存等资源；实际使用量不能替代声明。
- node selector 与 required affinity 是硬条件；preferred affinity 只影响评分。
- taint 表示节点排斥条件，toleration 只表示 Pod 可以被考虑，不保证一定调度到该节点。
- topology spread 和 anti-affinity 可分散故障域，但约束过严会让 Pod 无处可放。
- Priority 与 preemption 可为高优先级 Pod 腾出位置，却不能创造资源，也可能放大低优先级服务抖动。

看到 `Pending` 时先读 Pod events 和 scheduler reason。`Insufficient cpu`、未满足 affinity、未绑定 PVC、不可容忍 taint 的处置完全不同，不能统一靠“加节点”解决。

例：节点可分配 CPU 为 2 核，已调度 Pod 的 CPU requests 合计 1.7 核，新 Pod 请求 0.5 核；即使当前监控显示 CPU 空闲，按请求合计 2.2 核也不能放入该节点。若另有节点满足所有约束则可以调度到那里。请求不是实时使用上限，空闲资源允许使用超过 request；实际调度还涉及 init container、Pod overhead 和版本特性等，不能只做简单容器求和。[资源管理](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

# requests、limits 与驱逐

CPU 是可压缩资源：达到 CPU limit 时通常表现为 throttling；内存不可压缩，超过容器限制可能触发 OOM kill。节点整体资源紧张时，kubelet 还会根据 eviction signal 和 QoS 等因素驱逐 Pod。

| 配置 | 主要作用 | 常见风险 |
| --- | --- | --- |
| CPU request | 调度与份额基准 | 过低造成过度承诺，过高造成 Pending |
| CPU limit | 限制 CPU 使用 | 延迟型服务可能被不必要地 throttling |
| memory request | 调度与 QoS | 低估工作集会加剧节点压力 |
| memory limit | 容器内存上限 | 峰值、缓存或泄漏触发 OOM |
| ephemeral-storage | 临时存储预算 | 日志或临时文件填满节点磁盘 |

容量配置应来自负载测试和生产分位数，区分稳定工作集、启动峰值、突发余量与故障转移容量。HPA 根据指标调整副本数，但新副本仍受调度、镜像拉取、启动时间和下游容量限制；VPA、Cluster Autoscaler 或节点自动供给解决的是不同控制环。

# 持久化控制链

Pod 本地可写层随容器或 Pod 生命周期变化，不能承担数据库持久数据。Kubernetes 存储对象的职责如下：

```text
Pod -> PVC -> PV -> CSI driver -> storage backend
          ^
          +-- StorageClass controls dynamic provisioning
```

- PVC 表达工作负载对容量、访问模式和 StorageClass 的需求。
- PV 表示集群可用的存储资源及其回收策略。
- StorageClass 描述动态供给方式、参数、绑定模式等。
- CSI driver 将 Kubernetes 操作映射到底层云盘、块存储或文件系统。
- StatefulSet 提供稳定 Pod 身份和卷声明模板，不替数据库完成复制、选主、备份或一致性恢复。

最小 PVC 示例（实验集群需有默认 StorageClass，否则要填可用的 `storageClassName`）：

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: demo-data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
```

创建后先看 `kubectl get pvc demo-data` 与 `kubectl describe pvc demo-data` 的状态和事件，并查看对应 StorageClass 的绑定模式与 provisioner。若 StorageClass 使用 `WaitForFirstConsumer`，PVC 会等待使用它的 Pod 参与调度后才绑定或供给；没有消费 Pod 时 Pending 可以是正常现象。使用 `Immediate` 时通常较早绑定，但仍可能失败。详见 [StorageClass 绑定模式](https://kubernetes.io/docs/concepts/storage/storage-classes/#volume-binding-mode)。`ReadWriteOnce` 是卷可由**一个节点**读写挂载的访问模式，不等于“同一时间只有一个 Pod 能写”；数据库仍要自己保证文件/事务并发安全。删除 PVC 前先查 PV 的 `persistentVolumeReclaimPolicy`，避免把实验删除步骤误用于重要数据。

若需要 Kubernetes 层面的单 Pod 挂载约束，了解 `ReadWriteOncePod` 及其 CSI/版本前提；它也不替代应用级数据一致性。[Kubernetes PV 访问模式](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes)

访问模式是调度与挂载能力声明，不等于应用并发写入一定安全。卷快照也不必然具备应用一致性；数据库需要协调 flush、锁、日志或使用原生备份机制。

# 故障定位

按对象状态向下追踪，不要先删除 Pod 让证据消失：

1. `kubectl describe pod`：调度、拉镜像、挂载与探针事件。
2. `kubectl get pod -o wide`：节点、IP、重启次数和状态。
3. `kubectl describe node`：条件、可分配资源、taint 与压力。
4. `kubectl get pvc,pv,storageclass`：绑定、容量、回收策略与 provisioner。
5. CSI controller/node plugin 日志和云存储事件：供给、attach、mount 的具体失败。

`CrashLoopBackOff` 是重启退避结果，不是根因；`Pending` 也可能来自调度或卷绑定。记录首次失败时间、事件顺序与对象 generation，才能区分持续配置错误和瞬态基础设施故障。

# 实验与验收

在本地集群完成四个实验：设置无法满足的 request、添加未容忍 taint、创建错误 StorageClass 的 PVC、让容器超过内存 limit。每次先预测状态和事件，再观察 Pod、Node、PVC 与容器退出原因，最后修复并证明恢复。

# 参考资料

- [Kubernetes Scheduling, Preemption and Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/)
- [Kubernetes Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes Storage](https://kubernetes.io/docs/concepts/storage/)

# 考察题目

## 1. 动手题

设置过高 requests 让 Pod Pending，再设置过低 memory limit 触发 OOM；分别诊断。

> [!note]- 验收要点
> 用调度事件与容器终止原因解释两种故障，资源参数调整有测量依据。

## 2. 机制追问

Pod 长期 Pending 与运行后 OOMKilled，各自先看什么？

> [!note]- 参考答案
> Pending 查资源请求、节点约束、污点、卷绑定和调度事件；OOMKilled 查容器内存限制、实际峰值和应用分配。requests 与 limits 作用不同。

## 3. 判断题：PVC 与 OOM

PVC 使用 `WaitForFirstConsumer` 且尚无使用它的 Pod，Pending 是否一定是故障？容器曾 OOMKilled 是否一定需要加 limit？

> [!note]- 参考答案
> 不是：延迟绑定模式下等待消费 Pod 是预期行为，创建 Pod 后还须结合调度和事件判断。OOM 可能来自峰值、泄漏、限制或节点级压力；先看终止状态、内存指标和节点证据，修复原因后再根据负载调整。

> 相关：[[02-GPU Scheduling Containers and Multi Tenancy (GPU 调度、容器与多租户)]]
