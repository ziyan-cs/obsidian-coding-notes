---
study_stage: backlog
review_due:
tags: [language/go, topic/resource-management]
---

> [!abstract] 本篇要点
> slice 和 map 的副本可能共享底层状态；string 是不可变字节序列，容量、别名与生命周期必须显式推理。

# Array 与 Slice

array 的长度属于类型，赋值会复制全部元素；slice 描述一段底层 array，包含指针、长度和容量。复制 slice 只复制描述符，元素仍共享。

~~~go
base := []int{1, 2, 3, 4}
view := base[1:3]
view[0] = 20
fmt.Println(base) // [1 20 3 4]
~~~

`append` 在容量足够时复用底层 array，容量不足时分配新 array；所以 append 后两个 slice 是否共享不能凭直觉判断。始终接收 append 返回值。

~~~go
items = append(items, value)
~~~

API 若要保留调用方数据，应明确是否复制：

~~~go
owned := append([]byte(nil), input...)
// 或 slices.Clone(input)
~~~

子 slice 会让整个大 array 保持可达。读取大文件后仅保留很小切片，可能意外保留全部内存；复制需要长期保存的小片段即可解除引用。

# 长度、容量与分配

`make([]T, length, capacity)` 创建指定长度的可写元素；若只想预留容量，应使用 `make([]T, 0, capacity)`。把预分配长度和 append 混用，会在前面留下零值元素。

预估容量可减少扩容和复制，但错误的大容量也会浪费内存。优化前用 benchmark 的 `-benchmem` 和 profile 查看真实分配，不背运行时增长倍数。

# Map 的语义

nil map 可以读取和删除，但写入会 panic；`make(map[K]V)` 后才能写。读取缺失键返回值类型零值，使用 comma-ok 区分“不存在”和“存在但值为零”。

~~~go
count, ok := counts[key]
if !ok {
    // key does not exist
}
~~~

map 不是并发安全容器。一个 goroutine 写、另一个读也可能 race 或触发运行时错误。简单共享状态使用 mutex；`sync.Map` 只适用于文档描述的特定访问模式，不是通用更快 map。

map 迭代顺序未定义。序列化、测试快照和用户输出需要确定性时排序 key。作为 key 的值必须可比较；slice、map 和 function 不能直接作为 key。

# String、Byte 与 Rune

string 是不可变字节序列，不保证内容一定是合法 UTF-8。`[]byte` 适合原始数据和可变缓冲，`[]rune` 适合按 Unicode code point 处理，但“用户看到的字符”还可能由多个 rune 组成。

~~~go
for offset, r := range text {
    fmt.Printf("byte=%d rune=%U\n", offset, r)
}
~~~

string 与 `[]byte` 转换通常复制数据。高频协议解析避免无意义来回转换，但不要为了减少一次分配使用 unsafe 破坏不可变和生命周期保证。

# 所有权与 API 约定

Go 类型系统不直接表达唯一所有权，因此文档必须说明：函数是否保留参数、返回 slice 能否修改、并发时谁负责同步、buffer 何时可复用。`bytes.Buffer` 或对象池中的 byte slice 交给异步任务前通常需要复制，否则下一次复用会改写尚未消费的数据。

函数返回内部 map/slice 会让调用方绕过不变量。可以返回副本、只提供查询方法，或明确把所有权转移给调用方。

# 实验与排查

1. 创建容量不同的 slice，记录 append 前后首元素地址，观察何时分离。
2. 从 100 MB byte slice 截取 10 字节并长期保存，用 heap profile 观察底层 array 是否仍存活；复制小片段后比较。
3. 对共享 map 写 race 测试，运行 `go test -race`，再用 mutex 修复。
4. 处理含中文、emoji 和非法 UTF-8 的 string，比较字节、rune 与显示字符。

**参考资料：** [Go Slices: usage and internals](https://go.dev/blog/slices-intro) · [Strings, bytes, runes and characters in Go](https://go.dev/blog/strings) · [Go Memory Model](https://go.dev/ref/mem)

# 动手：区分切片长度、容量和底层数组

保存并运行下列完整程序。`x` 和 `y` 的长度都为 1；容量为 2 的 `x` append 复用数组，`y` 的容量为 1 因而必须分配新数组。调用者的 slice 长度不会因为函数内 append 自动增长。

```go
package main
import "fmt"
func add(s []int) { s = append(s, 9) }
func main() {
    a := []int{1, 2}
    x, y := a[:1:2], a[:1:1]
    add(x)
    fmt.Println(len(x), a[1]) // 1 9
    a[1] = 2
    add(y)
    fmt.Println(len(y), a[1]) // 1 2
}
```

三下标表达式 `a[low:high:max]` 将容量限制为 `max-low`，不能使已有元素变成独立副本；如需独立修改，应复制元素。复制 slice 的元素若本身是指针、slice 或 map，仍只是浅复制。空 nil slice 和非 nil 空 slice 的长度都为零，但比较 nil 和某些编码结果可能不同。

> [!question]- 自测与答案
> 1. 为什么 `add(x)` 后不能直接读取 `x[1]`？**长度仍为 1**；如契约允许，可先重新切片至容量内。
> 2. `make([]int, 2, 4)` 后 append 一个 7 得到什么？**[0 0 7]**，前两个元素已存在。

# 考察题目

## 1. 动手题

写一个函数对传入 slice 执行 `append`，分别给足容量与刚好容量，打印底层数据和地址关系。

> [!note]- 验收要点
> 容量足够时可能共享数组，扩容后新数组分离；测试不能依赖具体增长倍数。

## 2. 机制追问

把 slice 传给函数后 append，调用方为何有时看见修改、有时看不见？

> [!note]- 参考答案
> slice 头部被复制，但可能共享底层数组；append 若容量足够会写共享数组，扩容后转向新数组。应明确所有权并避免依赖偶然容量。
