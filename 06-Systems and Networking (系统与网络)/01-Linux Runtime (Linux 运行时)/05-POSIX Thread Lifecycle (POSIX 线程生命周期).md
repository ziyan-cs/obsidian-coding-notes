---
study_stage: backlog
review_due:
tags: [topic/concurrency, topic/systems]
---

> [!abstract] 本篇要点
> 掌握 pthread 创建、等待、分离、取消与线程资源回收边界。

# 线程的本质

**本节要点：** POSIX 线程 pthread_create/join/detach API、线程属性设置、线程生命周期管理

线程是进程内的**执行流**，共享进程的地址空间、文件描述符、信号处理，但拥有独立的：

- 栈（Stack）
- 寄存器（包括 PC、SP）
- 线程本地存储（TLS）
- errno

# 创建与等待

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
// 编译：cc -std=c11 -Wall -Wextra -pthread prog.c -o prog

static void *worker(void *arg) {
    int id = *(int *)arg;
    printf("Thread %d running\n", id);
    return NULL;
}

int main(void) {
    pthread_t tid;
    int arg = 42;
    int rc = pthread_create(&tid, NULL, worker, &arg);
    if (rc != 0) {
        fprintf(stderr, "pthread_create: %s\n", strerror(rc));
        return EXIT_FAILURE;
    }
    rc = pthread_join(tid, NULL);
    if (rc != 0) {
        fprintf(stderr, "pthread_join: %s\n", strerror(rc));
        return EXIT_FAILURE;
    }
    return EXIT_SUCCESS;
}
```

# 线程属性

```c
pthread_attr_t attr;
pthread_attr_init(&attr);

// 设置栈大小（默认值依平台与资源限制而异）
pthread_attr_setstacksize(&attr, 2 * 1024 * 1024);   // 2MB

// 分离状态（detached：线程结束自动回收，不需要 join）
pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);

pthread_create(&tid, &attr, worker, NULL);
pthread_attr_destroy(&attr);
```

# 分离（detach）与合并（join）

```c
// join：主线程等待子线程，获取返回值
pthread_join(tid, &retval);

// detach：线程结束后自动释放资源，无法 join
pthread_detach(tid);
// 或在线程内部自我分离：
pthread_detach(pthread_self());
```

> 若线程既没有 join 也没有 detach，线程结束后资源泄漏（类似僵尸进程）。

# 线程本地存储（TLS）

每个线程有独立的副本，互不干扰：

```c
// C++11
thread_local int counter = 0;    // 每个线程有自己的 counter

// POSIX
pthread_key_t key;
pthread_key_create(&key, free);         // 创建 key，free 是析构函数
pthread_setspecific(key, malloc(100));  // 设置当前线程的值
void *val = pthread_getspecific(key);   // 获取当前线程的值
```

# 生命周期状态与错误处理

`pthread_create` 成功后，joinable 线程最终必须恰好被 `pthread_join` 或 `pthread_detach` 一次。线程函数返回只结束该线程，不释放 joinable 线程的全部实现资源；detached 线程自动回收，但调用方无法再等待结果。

这里使用的 `pthread_create`、`pthread_join` 等接口直接返回错误码而非通过 `errno` 报错，必须检查；并非所有 pthread 函数都采用相同返回约定：

```c
int rc = pthread_create(&tid, NULL, worker, arg);
if (rc != 0) {
    fprintf(stderr, "pthread_create: %s\n", strerror(rc));
    return EXIT_FAILURE;
}
```

传入参数的生命周期必须覆盖线程读取时间。循环中把同一个栈变量地址传给多个线程会产生竞态；为每个任务分配独立参数，或由受同步保护的队列传递。线程返回值也必须指向仍有效的对象，不能返回局部变量地址。

# 取消、清理和进程退出

`pthread_cancel` 是协作式请求，默认在 cancellation point 执行延迟取消。异步取消可能在持锁或资源半更新时终止线程，通常不应使用。若必须支持取消，使用 cleanup handler/RAII，明确哪些函数是取消点，并保证锁和内存释放。

主线程从 `main` 返回会终止整个进程；需要让其他线程继续可调用 `pthread_exit`，但工程上通常由显式 shutdown 协议通知、join 并收敛。fork、多线程和信号处理有额外限制，应独立学习。

线程栈默认值依平台、资源限制和属性实现而异，不能假定固定 8 MiB。`pthread_attr_getstacksize` 查询，设置时考虑 `PTHREAD_STACK_MIN`、递归深度和 guard page。

实验：创建 N 个线程并 join；故意复用循环变量观察错误；改为独立参数；再实现 stop flag + condition variable 的关闭流程，并用 sanitizer 检查竞态。

参考：[pthreads(7)](https://man7.org/linux/man-pages/man7/pthreads.7.html)、[pthread_create(3)](https://man7.org/linux/man-pages/man3/pthread_create.3.html)。

# 考察题目

## 1. 动手题

创建 pthread 传入临时局部对象地址，复现寿命风险；改为拥有参数并 join，记录资源释放。

> [!note]- 验收要点
> 线程参数存活到读取结束，join 或 detach 明确，不能返回已失效栈地址。

## 2. 机制追问

pthread 创建成功后不 join 也不 detach，会留下什么资源问题？

> [!note]- 参考答案
> 线程结束后其线程描述信息仍需 join 回收，或事先 detach；参数和返回值指向的数据也必须活到使用结束。

# 可运行实验：参数所有权与 join

成功创建后，工作线程可能在 `pthread_create` 返回前就运行；参数地址必须一直有效到线程读取完。`join` 既等待结束，也让调用者可以安全读取线程此前写入的结果；它不会替你释放参数指向的堆内存。下面参数由 main 持有，join 后验证结果。负例模式通过退出码 2 显示“还未执行 join”，**不是**去运行有数据竞争的未定义行为。

```c
#include <pthread.h>
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
struct task { int input, output; };
static void *work(void *p) {
    struct task *t = p;
    t->output = t->input * 2;
    return NULL;
}
int main(int argc, char **argv) {
    struct task t = {21, 0}; pthread_t id;
    int e = pthread_create(&id, NULL, work, &t);
    if (e) { fprintf(stderr, "create: %s\n", strerror(e)); return 1; }
    if (argc > 1 && strcmp(argv[1], "nojoin") == 0) {
        puts("unsafe to consume result before join");
        pthread_join(id, NULL); /* 清理实验线程，不读取未同步结果 */
        return 2;
    }
    e = pthread_join(id, NULL);
    if (e) { fprintf(stderr, "join: %s\n", strerror(e)); return 1; }
    printf("result=%d\n", t.output);
    return t.output != 42;
}
```

`cc -std=c11 -Wall -Wextra -pthread demo.c -o demo && ./demo` 应输出 `result=42`；`./demo nojoin` 应输出警告并以 2 退出。不要让 detached 线程引用提前离开作用域的栈对象；detach 仅回收线程实现资源，不替调用方管理任务数据。`pthread_key_create` 创建的 key 是进程内共享的标识，每个线程各自绑定值；析构函数在线程退出时按 POSIX 规则对非空值调用，删除 key 不会自动释放各线程值。

> [!question]- 自测：join 与 detach 能互换吗？
> 不能：detach 后无法通过 join 等待并取得返回值；若需要等任务完成，另建同步和数据所有权协议。单次成功执行不证明其他调度也安全。
