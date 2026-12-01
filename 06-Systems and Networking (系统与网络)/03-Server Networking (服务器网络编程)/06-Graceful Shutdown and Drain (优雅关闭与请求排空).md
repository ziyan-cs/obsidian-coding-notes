---
study_stage: backlog
review_due:
tags: [topic/reliability, topic/resource-management]
---

> [!abstract] 本篇要点
> 把“收到停止信号”展开为停止接流量、排空进行中请求、关闭依赖与超时强退的完整生命周期。

# 为什么需要优雅关闭

**本节要点：** 信号驱动的关闭流程、graceful period、drain 连接、C++ 服务平滑重启

线上服务直接 `kill -9` 会导致：
- 正在处理的请求被中断，客户端收到连接重置
- 数据写一半（日志、DB、消息队列）处于不一致状态
- 连接可能异常中断；TIME_WAIT 属于主动正常关闭等 TCP 状态，不能由 kill -9 推断对端必然堆积
- 注册中心未及时摘除节点，流量仍分发到此实例

**优雅关闭的目标：** 停止接受新请求 → 处理完正在进行的请求 → 释放资源 → 退出。

# 信号驱动的关闭流程

## 信号选择

| 信号 | 来源 | 建议行为 |
|------|------|---------|
| `SIGTERM` (15) | `kill` 命令/k8s pod 删除 | 优雅关闭（默认） |
| `SIGINT` (2) | Ctrl+C | 优雅关闭 |
| `SIGQUIT` (3) | Ctrl+\ | 默认终止并可能生成 core；自定义处理时须明确策略 |
| `SIGUSR1` (10) | 自定义 | 重新打开日志文件（log rotate） |
| `SIGHUP` (1) | 终端断开 | 重载配置 |
| `SIGKILL` (9) | `kill -9` | **无法捕获**，最后手段 |

**信号约定由服务定义：** 常用 `SIGTERM`/`SIGINT` 触发关闭；其他信号可按需要定义，避免覆盖平台或现有约定。

# C++ 优雅关闭的实现

以下是流程伪代码，依赖未定义的连接类型与事件循环，不能直接编译。

## 基本模式：事件循环 + 退出标志

```cpp
#include <csignal>
#include <csignal>

volatile sig_atomic_t g_stop = 0;

extern "C" void signalHandler(int sig) {
    if (sig == SIGTERM || sig == SIGINT) {
        g_stop = 1;
    }
}

int main() {
    // 注册信号处理
    struct sigaction sa{};
    sa.sa_handler = signalHandler;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;
    sigaction(SIGTERM, &sa, nullptr);
    sigaction(SIGINT, &sa, nullptr);
    // SIGQUIT 忽略（用默认 core dump）
    // SIGPIPE 忽略（防止 write 到关闭连接时进程退出）
    signal(SIGPIPE, SIG_IGN);

    // 事件循环
    while (!g_stop) {
        int n = epoll_wait(epfd, events, MAX_EVENTS, 1000);  // 带超时
        // ... 处理事件
    }

    // --- 优雅关闭阶段 ---
    std::cerr << "Shutting down gracefully..." << std::endl;

    // 1. 停止接受新连接
    close(listen_fd);

    // 2. 关闭空闲连接
    for (auto& conn : connections) {
        if (conn.is_idle()) conn.close();
    }

    // 3. 等待正在处理的请求完成（graceful period）
    auto deadline = std::chrono::steady_clock::now() + std::chrono::seconds(10);
    while (hasPendingRequests() && std::chrono::steady_clock::now() < deadline) {
        // 继续处理已有连接的事件
        int n = epoll_wait(epfd, events, MAX_EVENTS, 100);
        // ... 只处理已有连接，不接受新连接
    }

    // 4. 超时未完成 → 强制关闭
    for (auto& conn : connections) {
        if (conn.is_active()) conn.forceClose();
    }

    // 5. 清理资源
    cleanup();

    std::cerr << "Shutdown complete." << std::endl;
    return 0;
}
```

## 带 graceful timeout 的封装边界

总 deadline 用单调时钟；由所属 loop 持续处理已接受的任务，超时后取消或强制关闭并记录未完成工作。不要 detach 一个持有对象指针的超时线程并在其中无条件 `std::exit(0)`：它可能与析构、回调和业务资源竞态，也会把失败伪装为成功。管理并 join 超时线程，或让事件循环自己的定时器执行超时动作。

# 服务注册中心的优雅摘除

gRPC/微服务场景下，关闭前需要先从注册中心摘除本节点：

```
关闭流程（含服务发现）：
1. 收到 SIGTERM
2. 从注册中心（etcd/Consul）注销本节点
3. 在总预算内等待可观测的传播或按部署配置等待（不能假定固定秒数）
4. 关闭 listen fd（停止接受新请求）
5. Drain 已有连接（处理完或超时强制关闭）
6. 释放资源，退出
```

```cpp
void shutdownWithDiscovery() {
    // 1. 摘除
    consulClient.deregister(serviceName, instanceId);

    // 2. 等待 LB 感知
    waitForDiscoveryPropagationWithinBudget();  // 部署相关，不能假定固定 5 秒

    // 3. 停止接受新连接
    reactor.stopAccept();

    // 4. drain
    auto deadline = now() + 10s;
    while (reactor.hasActiveConnections() && now() < deadline) {
        reactor.pollOnce(100ms);  // 继续处理事件
    }
    reactor.forceCloseAll();
    reactor.stop();
}
```

# k8s 环境中的优雅关闭

Kubernetes 删除 Pod 时，宽限计时先开始；若配置了 `preStop`，kubelet 会先执行它，完成后容器运行时才向容器主进程发送终止信号。`terminationGracePeriodSeconds` 默认 30 秒，但它覆盖 `preStop` 与应用排空的总过程，**不是收到 SIGTERM 后再额外获得 30 秒**；期限届满可能被强制终止。设置预算时要给 hook、应用收尾和调度误差留出空间。

控制面并行更新 EndpointSlice：终止中的 endpoint 的 `ready` 会变为 false，但负载均衡器、客户端连接池与传播延迟并不保证瞬间停止流量。先标记应用不再接新业务、限制排空时间，再处理已有连接；同时测试老连接复用和晚到请求。具体行为按部署平台与 [Kubernetes Pod termination flow](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) 核对。

> [!warning]- 易错点
> | 陷阱 | 原因 | 解决 |
> |------|------|------|
> | `write()` 到已关闭连接 | 对端已关闭但本端继续发送 | 处理 `EPIPE`，Linux 可按需使用 `MSG_NOSIGNAL`；全局忽略 `SIGPIPE` 前评估整个进程 |
> | 信号处理中调用非可重入函数 | `printf`、`malloc` 在信号上下文中不安全 | handler 只设 `volatile sig_atomic_t`，其余在主循环处理 |
> | 关闭顺序错误 | 先释放资源再等待请求完成 | 先 stop accept → drain → cleanup |
> | 关闭超时未退出 | 某个环节阻塞 | 分阶段设置 deadline、记录未完成工作，让进程/平台按明确策略退出 |
>

> [!tip]- **工程要点**：关闭流程要有总期限和分阶段预算。信号 handler 内只做允许的极简通知（例如设置 `volatile sig_atomic_t` 标志或使用经核对的 async-signal-safe 机制），在主循环停止接收新工作、排空在途请求并清理依赖。`std::atomic<bool>` 不能不加条件地当作任意平台的 signal-handler 安全替代品。

下一步：[07-Backend Architecture Patterns (后端架构模式)](<./07-Backend Architecture Patterns (后端架构模式).md>)

# 考察题目

## 1. 动手题

在服务处理长请求时发 SIGTERM，同时发新请求；记录已接收与拒绝请求、排空时间和最终退出码。

> [!note]- 验收要点
> 停止新接入、旧请求在期限内完成或明确取消，资源按顺序释放。

## 2. 机制追问

优雅关闭为何要先停止接入，再等待旧请求？

> [!note]- 参考答案
> 停止新连接可让在途请求集合收敛；排空设定期限，之后取消或中止剩余任务，并按依赖顺序释放资源，避免无限等待。

## 可实测：排空和截止时间

以下是完整 Python 3 小实验，保存为 `demo.py` 后运行 `python3 demo.py`。预期：完成、等待、超时强制关闭。这是纯状态模型，不替代 SIGTERM、负载均衡与真实排空集成测试。

```python
def drain(pending, deadline, now):
    return ("done" if pending == 0 else "force" if now >= deadline else "wait")
assert drain(0, 10, 5) == "done"
assert drain(1, 10, 5) == "wait"
assert drain(1, 10, 10) == "force"
print("完成、等待、超时强制关闭")
```

## 可运行：RAII 信号注册与单调截止时间

下面的 POSIX/C++17 示例将信号处理器的注册与恢复交给 RAII；处理器只设置 `volatile sig_atomic_t`，正常线程观察后开始排空。截止时间由同一线程用 `steady_clock` 检查，不使用 detached 线程，也不调用 `exit`。析构恢复先前信号处理方式；本例只演示单线程，未覆盖多线程信号屏蔽、真实 socket、注册中心或可中断的事件循环，生产集成须确保 loop 被信号唤醒并将剩余预算传给每一步。超时只标记强制关闭，真实服务还需取消任务、关闭连接并选择非成功退出状态。

保存为 `shutdown.cpp`，运行 `g++ -std=c++17 -Wall -Wextra -pedantic -O2 shutdown.cpp -o shutdown && ./shutdown`；预期输出 `shutdown OK`。测试使用 `raise(SIGTERM)`，并以可控时间点验证正常排空和超时，不需要等待。

```cpp
#include <cassert>
#include <chrono>
#include <csignal>
#include <iostream>
#include <stdexcept>

class SignalScope {
    inline static volatile std::sig_atomic_t requested_ = 0;
    struct sigaction old_term_{}, old_int_{};
    static void handler(int) { requested_ = 1; }
public:
    SignalScope() {
        requested_ = 0;
        struct sigaction action{};
        action.sa_handler = handler;
        sigemptyset(&action.sa_mask);
        if (sigaction(SIGTERM, &action, &old_term_) != 0)
            throw std::runtime_error("sigaction SIGTERM failed");
        if (sigaction(SIGINT, &action, &old_int_) != 0) {
            sigaction(SIGTERM, &old_term_, nullptr);
            throw std::runtime_error("sigaction SIGINT failed");
        }
    }
    SignalScope(const SignalScope&) = delete;
    SignalScope& operator=(const SignalScope&) = delete;
    ~SignalScope() {
        sigaction(SIGINT, &old_int_, nullptr);
        sigaction(SIGTERM, &old_term_, nullptr);
    }
    static bool requested() { return requested_ != 0; }
};
class Drain {
public:
    using Clock = std::chrono::steady_clock;
    enum class State { running, draining, done, forced };
private:
    State state_ = State::running;
    Clock::time_point deadline_{};
public:
    void begin(Clock::time_point now, Clock::duration budget) {
        if (state_ == State::running) {
            deadline_ = now + budget;
            state_ = State::draining; // 此处集成停止接入动作
        }
    }
    State poll(Clock::time_point now, unsigned pending) {
        if (state_ == State::draining) {
            if (pending == 0) state_ = State::done;
            else if (now >= deadline_) state_ = State::forced;
        }
        return state_;
    }
};
int main() {
    using namespace std::chrono_literals;
    SignalScope signals; // 进程范围处理器；只允许一个活动实例
    assert(!SignalScope::requested());
    std::raise(SIGTERM);
    assert(SignalScope::requested());
    auto now = Drain::Clock::now();
    Drain normal;
    normal.begin(now, 10s);
    normal.begin(now, 100s); // 重复通知不能延长总预算
    assert(normal.poll(now + 5s, 1) == Drain::State::draining);
    assert(normal.poll(now + 6s, 0) == Drain::State::done);
    Drain timeout;
    timeout.begin(now, 10s);
    timeout.begin(now, 100s);
    assert(timeout.poll(now + 10s, 1) == Drain::State::forced);
    std::cout << "shutdown OK\n";
}
```
