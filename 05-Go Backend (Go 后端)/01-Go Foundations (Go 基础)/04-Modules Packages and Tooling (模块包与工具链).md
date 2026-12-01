---
study_stage: backlog
review_due:
tags: [language/go, topic/build]
---

> [!abstract] 本篇要点
> module 是依赖版本边界，package 是代码命名空间；目录结构应服务于业务边界，而不是照搬 C++ 的头文件层级。

> [!tip] 先按业务组织，再抽公共层
> 对第一个服务，`internal/todo` 这样的业务包比 `utils`、`common` 更容易维护。只有出现稳定、重复且语义明确的能力，再抽取共享 package。

# 三个概念

- **module**：由 `go.mod` 定义的一组 packages 和依赖版本。
- **package**：同一目录内、同一个 `package` 名的 Go 文件组成的编译单元。
- **import path**：引用 package 的路径，例如 `example.com/app/internal/user`。

如果 module 未来会被其他项目依赖，module path 应是可定位的规范路径；主版本为 v2 及以上时，通常 path 需要包含 `/vN` 后缀；`gopkg.in` 等存在特殊路径规则，详见模块参考。`go.mod` 记录当前 module path、所需 Go 最低版本和依赖约束，`go.sum` 保存模块内容校验信息；二者都应由 Go 工具维护并提交。

```text
todo-api/
  - go.mod
  - cmd/api/main.go          # composition and startup
  - internal/todo/service.go # importable only inside this module
  - internal/httpapi/handler.go
```

# 常用命令

| 命令 | 用途 | 什么时候用 |
| --- | --- | --- |
| `go mod init <path>` | 创建 module | 新项目一次 |
| `go mod tidy` | 同步声明与实际依赖 | 新增/删除 import 后 |
| `go run .` | 编译并运行 main package | 开发时 |
| `go test ./...` | 测试所有 package | 每次改动后 |
| `go fmt ./...` | 统一格式 | 提交前 |
| `go vet ./...` | 静态检查常见问题 | 提交前 |

> [!warning]- 易错点
> - 不要手改 `go.sum` 来“解决”依赖问题；先理解是版本、网络还是 import 错误。
> - `internal/` 的可导入范围由其父目录树决定，不是简单的“只有同一 module 能导入”；把它放在 module 根下时，通常符合本项目的封装预期。
> - 不在同一项目中随意创建多个 module；初学项目先保持一个 `go.mod`。
>

> [!question]- 自测：先回答再展开
> 1. `go mod tidy` 为什么不是“万能修复命令”？它会做什么、不做什么？
> 2. `cmd/api/main.go` 与 `internal/todo/service.go` 分别应承担什么职责？
> 3. 当一个 package 出现循环 import，优先检查哪种边界设计问题？

# 练习

建立 `todo-api` 骨架，创建一个 `internal/todo` package，并让 `cmd/api` 调用它。解释为什么 handler 不应直接操作数据库细节。

# 官方资料

- [Go Modules Reference](https://go.dev/ref/mod)
- [go.mod file reference](https://go.dev/doc/modules/gomod-ref)

**参考资料：** 下一步：[05-Errors Panic Defer and Resource Safety (错误、panic、defer 与资源安全)](<./05-Errors Panic Defer and Resource Safety (错误、panic、defer 与资源安全).md>)

# 动手：从零建包并验证

以下命令在**新的空临时目录**执行，不依赖网络。`module` 路径是导入前缀，`package` 声明是源文件内的包名，两者不必相同。

```sh
mkdir -p cmd/app internal/greet
printf 'module example.com/demo\n\ngo 1.22\n' > go.mod
printf 'package greet\nfunc Hello() string { return "hello" }\n' > internal/greet/greet.go
printf 'package main\nimport ("fmt"; "example.com/demo/internal/greet")\nfunc main() { fmt.Println(greet.Hello()) }\n' > cmd/app/main.go
printf 'package greet\nimport "testing"\nfunc TestHello(t *testing.T) { if got := Hello(); got != "hello" { t.Fatal(got) } }\n' > internal/greet/greet_test.go
go test ./...
go run ./cmd/app
```

末条输出 `hello`；测试输出含包名及 `ok`，耗时与缓存标记可能不同。`go test ./...` 只匹配当前 module 内的包，不递归测试嵌套的独立 module；`go mod tidy` 可能访问网络、修改 go.mod/go.sum，不修复错误的业务逻辑。`internal` 限制基于其父目录对应的 import 路径树，并非运行时访问控制。

> [!question]- 自测与答案
> 1. 如何打破 A、B 包互相 import？**重新划分职责**，将共用抽象放在合适的下层包，或由消费方定义小接口，依赖方向保持单向。
> 2. `cmd/app` 负责什么？**组装依赖并启动**；业务规则放可测试的业务包中。

# 考察题目

## 1. 动手题

创建两个 Go 包和一个命令入口，写表驱动测试；从干净目录运行 `go test ./...`。

> [!note]- 验收要点
> 包导入路径与 module 名一致，无未声明的本地 replace；命令可构建。

## 2. 机制追问

代码在本机可编译，干净环境却找不到模块，先检查什么？

> [!note]- 参考答案
> 检查 go.mod、模块路径、版本约束和包导入路径；运行 go test 与构建验证依赖，避免依赖本地工作区或未声明的 replace。
