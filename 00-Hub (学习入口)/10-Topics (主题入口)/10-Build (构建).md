---
study_stage: reference
review_due:
tags:
  - topic/build
  - topic/learning
---

> [!abstract] 主题入口：构建
> 导航页，不解释机制。`build` 出现在 6 个模块、14 篇笔记里；每条后面的「能答」摘自该篇的机制追问，不是新结论。

# 构建在各模块的位置

## 01 基础能力

- [03-Program Build and Execution (程序构建与执行)](<../../01-Foundations (基础能力)/01-CS Core (计算机核心)/03-Program Build and Execution (程序构建与执行).md>) — 能答：程序编译通过却在启动时找不到共享库，错误落在哪个阶段？如何定位？

## 02 工程基础

- [00-Engineering Fundamentals Standard (工程基础标准与自测)](<../../02-Engineering Fundamentals (工程基础)/00-Engineering Fundamentals Standard (工程基础标准与自测).md>) — 能答：一个修改在本机通过、CI 链接失败，你会如何区分环境、依赖、ABI 和构建图问题？
- [01-CMake Project and Targets (CMake 项目与目标)](<../../02-Engineering Fundamentals (工程基础)/02-Build and Dependencies (构建与依赖)/01-CMake Project and Targets (CMake 项目与目标).md>) — 能答：一个库的头文件被下游使用时，include 路径应写成 PRIVATE 还是 PUBLIC？
- [02-CMake Dependencies (CMake 依赖)](<../../02-Engineering Fundamentals (工程基础)/02-Build and Dependencies (构建与依赖)/02-CMake Dependencies (CMake 依赖).md>) — 能答：项目在开发机能构建、CI 找不到依赖，如何定位依赖来源？
- [03-Package Management and Reproducible Builds (包管理与可复现构建)](<../../02-Engineering Fundamentals (工程基础)/02-Build and Dependencies (构建与依赖)/03-Package Management and Reproducible Builds (包管理与可复现构建).md>) — 能答：锁定版本号后为何仍可能无法重现构建？
- [04-Make and Shell Automation (Make 与 Shell 自动化)](<../../02-Engineering Fundamentals (工程基础)/02-Build and Dependencies (构建与依赖)/04-Make and Shell Automation (Make 与 Shell 自动化).md>) — 能答：Make 目标明明有依赖却未重建，可能遗漏了什么？Shell 脚本怎样保留失败语义？

## 03 C++ 后端

- [03-Headers Namespaces and Separate Compilation (头文件命名空间与分离编译)](<../../03-C++ Backend (C++ 后端)/01-Language Basics (语言基础)/03-Headers Namespaces and Separate Compilation (头文件命名空间与分离编译).md>) — 能答：头文件里定义非 inline 全局变量导致重复定义，为什么单文件编译可能没暴露？
- [07-Concepts and SFINAE (Concepts 与 SFINAE)](<../../03-C++ Backend (C++ 后端)/03-Modern C++ (现代 C++)/07-Concepts and SFINAE (Concepts 与 SFINAE).md>) — 能答：模板调用失败时，Concepts 比无约束模板改善了什么？
- [01-Build Organization and Preprocessing (构建组织与预处理)](<../../03-C++ Backend (C++ 后端)/06-Engineering Practice (工程实践)/01-Build Organization and Preprocessing (构建组织与预处理).md>) — 能答：同名符号在多个源文件中定义，编译各自成功但链接失败，怎样定位？
- [02-CMake and Dependencies (CMake 与依赖)](<../../03-C++ Backend (C++ 后端)/06-Engineering Practice (工程实践)/02-CMake and Dependencies (CMake 与依赖).md>) — 能答：CMake 中库能编译，使用它的程序却缺头文件或链接库，问题可能在哪？

## 04 Python 工程

- [01-Runtime Modules Packages and uv (运行环境、模块与包管理)](<../../04-Python Engineering (Python 工程)/01-Python Foundations (Python 基础)/01-Runtime Modules Packages and uv (运行环境、模块与包管理).md>) — 能答：脚本直接运行正常，作为模块运行却导入失败，先检查什么？
- [03-Testing Packaging and Delivery (测试打包与交付)](<../../04-Python Engineering (Python 工程)/04-Python Practice (Python 实践)/03-Testing Packaging and Delivery (测试打包与交付).md>) — 能答：本地 `python script.py` 能运行，为什么仍可能不是可交付包？

## 05 Go 后端

- [04-Modules Packages and Tooling (模块包与工具链)](<../../05-Go Backend (Go 后端)/01-Go Foundations (Go 基础)/04-Modules Packages and Tooling (模块包与工具链).md>) — 能答：代码在本机可编译，干净环境却找不到模块，先检查什么？

## 06 系统与网络

- [12-System Calls and Libraries (系统调用与动态库)](<../../06-Systems and Networking (系统与网络)/01-Linux Runtime (Linux 运行时)/12-System Calls and Libraries (系统调用与动态库).md>) — 能答：调用 read 时从用户代码到内核经历什么？libc 函数一定是系统调用吗？

# 怎么用这一页

- 复习时某一处答不上来，换到同主题的另一个模块问同一个机制：暴露的多半是命名差异，不是理解差异。
- 出题时在主题内交错，比跨主题跳更能考出辨析；跨主题只用来找联系。
- 这页可能随标签变化失效；修改 `topic/*` 后请核对并按需手动更新，避免覆盖已有内容。

<!-- 历史生成页；主题标签：build -->
