---
study_stage: backlog
review_due:
tags: [topic/project-delivery]
---

> [!abstract] 本篇要点
> 从对象、引用、工作区和暂存区理解 Git；能选择 merge、rebase、cherry-pick 与主干协作方式，并知道哪些操作会改写共享历史。

# Git 保存的是快照与关系

Git 对内容寻址对象建立有向图：

```text
blob：文件内容
tree：目录快照，引用 blob 与子 tree
commit：引用根 tree、父 commit、作者与说明
tag：可选的带注释引用对象
```

分支本质是指向某个 commit 的可移动引用；`HEAD` 通常指向当前分支，分离 HEAD 时直接指向 commit。commit 不保存“第几行被修改”的动作列表，diff 是比较两个快照后计算出的视图。

## 工作区、暂存区与 HEAD

```text
HEAD 中的快照  ← commit ←  Index / staging area  ← add ←  Working tree
```

- working tree：当前可编辑文件；
- index：下一次提交准备采用的快照；
- `HEAD`：当前检出提交的基准。

因此同一文件可以同时存在 staged 和 unstaged 修改。先分别查看：

```bash
git status --short
git diff                 # 工作区 vs index
git diff --staged        # index vs HEAD
git diff HEAD            # 工作区总体 vs HEAD
```

`git add -p` 让一个工作文件中的不同改动进入不同提交。提交应围绕一个可解释目的，而不是按“今天改了什么”打包。

# 引用、远端与同步

`origin/main` 是最近一次 fetch 后本地记录的远端跟踪引用，不是远程服务器的实时状态。

```bash
git fetch origin
git log --graph --decorate --oneline --all
```

`fetch` 获取对象和更新远端跟踪引用，不自动整合当前分支；`pull` 等于 fetch 后再按配置 merge 或 rebase。学习阶段建议分开执行，先观察图再决定如何整合。

# merge、rebase 与 cherry-pick

## Merge

merge 寻找共同祖先并创建合并结果；不能 fast-forward 时通常产生带多个父提交的 merge commit。

```text
A---B---C main
     \   \
      D---M
```

它保留真实分叉关系，适合已经共享的分支。代价是历史可能出现更多合并节点。

## Rebase

rebase 把一组提交的补丁重新应用到新基底，产生新的 commit ID：

```text
原来：A---B---C main
          \
           D---E feature

之后：A---B---C---D''---E''
```

它让待审查历史线性、便于整理本地提交，但本质是历史改写。不要随意 rebase 已被他人基于其继续工作的共享提交；必须强推时优先 `--force-with-lease`，它仍需团队约定，不能保证没有协作风险。

## Cherry-pick

cherry-pick 把指定提交引入当前分支，也会创建新提交。适合把独立修复移植到维护分支，不适合代替日常分支同步，否则容易重复补丁和增加溯源难度。

| 需求 | 常用选择 |
|---|---|
| 保留已共享分叉历史 | merge |
| 整理尚未共享的本地提交 | interactive rebase |
| 移植少量独立提交 | cherry-pick |
| 撤销公共历史中的错误 | revert |

# 分支与交付策略

策略不是 Git 命令集合，而是团队对集成频率、评审、发布和回滚的约定。

## 短生命周期分支

从主干创建小分支，频繁同步，小批量评审，通过门禁后合并。它降低长期分叉与冲突成本，是个人项目和多数持续集成团队的稳健起点。

## Trunk-based development

开发者频繁集成到主干；未完成能力通过 feature flag、branch by abstraction 等方式保持不可见。它依赖快速测试、严格门禁和可回滚发布，不等于“所有人直接无检查推 main”。

## 长期发布分支

多版本维护或受监管发布可能需要 release/hotfix 分支。分支越多，补丁传播和版本矩阵成本越高。经典 Git Flow 是一种可选策略，不是现代项目的默认正确答案。

# 可审查提交

一个高质量提交应：

- 目的单一，构建和测试状态明确；
- 消息说明“为什么”，正文补充约束与影响；
- 不混入格式化、生成物或无关重命名；
- 不包含密码、密钥和个人数据；
- 大重构与行为修改尽量分开，降低 diff 噪声。

示例格式可采用：

```text
fix(parser): reject truncated frame header

The old path read payload length before proving that the full header
was available, which allowed an out-of-bounds read on partial input.
```

# 检查理解

1. 为什么 `git diff` 可能为空，但 `git diff --staged` 有内容？
2. rebase 后 commit ID 为什么变化？
3. `origin/main` 为什么不是服务器上的实时 main？
4. feature flag 如何减少长期分支，又引入哪些运行期治理成本？

> [!summary] 本篇结论
> Git 用对象图和引用管理快照；index 让提交内容可被精确组织。merge 保留拓扑，rebase 重写提交，cherry-pick 移植补丁。协作策略应服务小批量集成、可审查证据和安全回滚。

## 权威依据

- [Git reference manual](https://git-scm.com/docs/git)
- [Pro Git: Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects)

下一步：[02-Conflicts and Recovery (冲突与恢复)](<./02-Conflicts and Recovery (冲突与恢复).md>)

# 考察题目

## 1. 动手题

在练习仓库创建分支，做两个独立提交并合并；画出合并前后的提交图和引用移动。

> [!note]- 验收要点
> 提交粒度按动机划分；用 `git log --graph` 核对父子关系，合并后保留可审查历史。

## 2. 机制追问

本地提交、分支和远端分支各是什么？一次可审查变更应如何组织？

> [!note]- 参考答案
> 提交是快照与父子关系，分支是指向提交的引用，远端跟踪分支记录上次所见远端状态；小步提交并说明动机，推送前检查 diff 与测试。

# 动手观察：同一文件的三个版本

在**一次性练习仓库**执行（需要 Git 与 shell；不要在现有项目里执行 `git init`）：

```bash
mkdir git-model-lab && cd git-model-lab
git init
git config user.name Learner
git config user.email learner@example.invalid
printf 'v1\n' > demo.txt
git add demo.txt && git commit -m 'add demo'
printf 'v2\n' > demo.txt && git add demo.txt
printf 'v3\n' > demo.txt
git status --short
git diff --staged -- demo.txt
git diff -- demo.txt
```

此时 `HEAD`、index、工作区依次是 v1、v2、v3；两份 diff 分别展示 v1→v2 和 v2→v3。`git commit` 只提交 index 中的 v2，v3 仍留在工作区。`git diff HEAD` 比较 HEAD 与工作区最终状态，并非两份 diff 的简单文本拼接；默认不列出未跟踪文件，需结合 `git status`。

## 分叉后的图如何读

例如 `main` 从共同祖先 A 前进到 B，`feature` 从 A 前进到 C。站在 main 合并 feature：普通非快进合并产生 M，父提交依次为 B、C；如果 main 仍停在 A，则通常只将 main 快进到 C，不创建 M。使用 `--no-ff` 可明确要求生成合并提交。rebase 则把 C 的改动在 B 上重放为 C′，C′ 的父提交与原 C 不同，因此 ID 通常不同；遇到空提交、冲突或 patch 已存在时，具体行为还受选项影响。图中时间先后不等同于父子关系。

`--force-with-lease` 检查远端引用是否符合本地预期，但后台 fetch 可能更新这个预期；强推前核对远端、明确协作者并考虑显式期望值，不能把它当成备份。

## 自测答案

1. 修改已全部 `git add`，工作区与 index 相同，但 index 与 HEAD 不同。
2. 新提交的父提交等内容改变，提交对象内容及其哈希随之变化。
3. 它是本地跟踪引用，仅在 fetch 等操作时更新；服务器之后仍可变化。
4. 小步合并未完成代码；代价包括开关组合测试、权限和过期开关清理，敏感功能不能只靠隐藏 UI 保护。
