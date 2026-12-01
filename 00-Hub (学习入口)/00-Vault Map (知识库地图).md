---
study_stage: reference
tags: [topic/documentation, topic/learning]
---

> [!abstract] 学习入口
> 新学顺序看学习周期，复习看笔记属性；其余页面按需要查阅。

# 学习与查阅

| 现在要做什么 | 打开哪里 |
| --- | --- |
| 继续学习 | [学习周期](<./09-Study Cycle (学习周期).md>)：查看任务清单；实际进度以真实记录为准 |
| 跨模块找同一问题 | [主题知识图谱](<./08-Topic Network (主题知识图谱).md>)：从机制走向实现与验证 |
| 按概念查位置 | [主题索引](<./10-Topics (主题入口)/00-Topic Index (主题索引).md>)：跨模块主题，列到各模块的具体笔记 |
| 看清主线怎么走 | [能力主线方案](<./11-Capability Plan (能力主线方案).md>)：历史草案：主线裁剪、改造提议与验收口径，不是当前执行清单 |
| 开始学计算机核心 | [计算机核心专题](<./12-CS Core (计算机核心专题).md>)：12 章课程主页，含顺序、目标、实验与自测 |
| 理解长期方向 | [后端学习路线](<./01-Backend Learning Roadmap (后端学习路线).md>)：看能力依赖与语言分工 |
| 安排下一次复习 | [间隔复习系统](<./02-Spaced Review System (间隔复习系统).md>)：区分 Sprout 学习状态与笔记本地复习日期，并查检索命令 |
| 查工程词义 | [工程英语术语](<./04-Engineering English Glossary (工程英语术语).md>)：结合当前笔记理解 |

# 第一次从这里开始

1. 打开[学习周期](<./09-Study Cycle (学习周期).md>)的「1. 基础程序与测试」，先做第一项：[计算机系统总览](<../01-Foundations (基础能力)/01-CS Core (计算机核心)/01-Computer System Overview (计算机系统总览).md>)与[数据表示](<../01-Foundations (基础能力)/01-CS Core (计算机核心)/02-Data Representation (数据表示).md>)；画源码到进程的路径，再用整数或浮点边界验证表示差异。
2. 先理解术语、机制与适用条件，背记关键概念和容易混淆的边界；合上笔记口述或手写，先独立做题、预测结果，再运行或查资料核对。答错先定位原因、补前置并重做；值得追踪的误区记入[错误记录](<./05-Mistake Log (错误记录).md>)。
3. 用小程序、测试或实验留下可复现的实践证据；首次学懂并完成小验证后，可按[间隔复习系统](<./02-Spaced Review System (间隔复习系统).md>)自行安排本地复习；Sprout 的实际状态与日期另行记录。未完成不勾选、不推断掌握；到期先闭卷回忆，再对照纠错。

# 路线与前置

默认路线是 **01 基础与 02 工程能力 → 03 C++ 资源/构建（04 Python 辅助验证）→ 06 Linux、网络与 HTTP → 07 SQL/事务 + 05 Go 数据服务 → 11 主项目**；算法与测试贯穿，12 从首个服务起积累真实证据。详见[后端学习路线](<./01-Backend Learning Roadmap (后端学习路线).md>)与可勾选的[学习周期](<./09-Study Cycle (学习周期).md>)。这是推荐依赖而非硬性课程表：遇到不懂的概念回补前置，通过验证后再前进。

- **核心**：程序与调试、C++ 资源模型、构建测试、Linux/网络、SQL 事务及服务交付；项目中的认证、授权和输入边界要尽早考虑。
- **按需拓展**：07 的缓存、消息与分布式，08 云原生与可靠性，09 安全专项，10 AI 系统，以及性能深入；依据项目问题或目标岗位选择，不要求全部先学完。
- **模块关系**：01 提供计算机与算法基础；02 提供构建、测试和诊断；03、04、05 分别承担 C++ 资源与性能、Python 自动化、Go 服务实现；06 解释运行与通信；07 管理数据及跨节点一致性；08 负责部署和运行可靠性；09 横贯设计与交付的安全边界；10 将模型能力接入工程系统；11 用项目综合验证；12 将真实实践转化为设计与表达。按下方标准页查每个模块的能力与自测。

[能力主线方案](<./11-Capability Plan (能力主线方案).md>)是历史草案，包含不同的裁剪、时间安排和状态变更提议；不是当前执行清单，不据此批量改变学习状态。具体任务以学习周期为入口，实际进度和证据以真实记录为准。

# 与 Sprout、Forge 协作

- **Sprout 辅助学习**：指定正在学的笔记或任务，让它解释前置、出闭卷题、根据你的原答指出错误并给出核对依据；你独立作答、复现与决定是否安排复习。AI 的解释和判分也要回到笔记、实验或权威来源核验。
- **Forge 辅助工程实践**：围绕同一任务交接需求、已有代码、约束和验收条件；由 Forge 协助实现或排查，再检查实际代码、测试和运行结果。把可复现证据带回学习与复盘，不把生成代码或一次对话当作掌握。
- 不自动同步或假定两者共享状态；交接时明确路径、当前结果和未完成项。只有真实完成的任务才更新对应记录。

# 模块速查

以下按能力关系分组，链接进入模块标准页；任务顺序见学习周期。

- **程序与工程基础**：[基础能力](<../01-Foundations (基础能力)/00-Foundations Standard (基础能力标准与自测).md>) · [工程基础](<../02-Engineering Fundamentals (工程基础)/00-Engineering Fundamentals Standard (工程基础标准与自测).md>)
- **语言与资源模型**：[C++ 后端](<../03-C++ Backend (C++ 后端)/00-C++ Backend Standard (C++ 后端标准与自测).md>) · [Python 工程](<../04-Python Engineering (Python 工程)/00-Python Engineering Standard (Python 工程标准与自测).md>)
- **系统与数据机制**：[系统与网络](<../06-Systems and Networking (系统与网络)/00-Systems and Networking Standard (系统与网络标准与自测).md>) · [数据系统与分布式](<../07-Data Systems and Distributed Computing (数据系统与分布式)/00-Data Systems and Distributed Computing Standard (数据系统与分布式标准与自测).md>)
- **服务实现与交付**：[Go 后端](<../05-Go Backend (Go 后端)/00-Go Backend Standard (Go 后端标准与自测).md>) · [项目实践](<../11-Projects (项目实践)/00-Project Standard (项目标准与自测).md>)
- **运行与专项扩展**：[云原生与可靠性](<../08-Cloud Native and Reliability (云原生与可靠性)/00-Cloud Native and Reliability Standard (云原生与可靠性标准与自测).md>) · [安全工程](<../09-Security Engineering (安全工程)/00-Security Engineering Standard (安全工程标准与自测).md>) · [AI 系统工程](<../10-AI Systems Engineering (AI 系统工程)/00-AI Systems Engineering Standard (AI 系统工程标准与自测).md>)
- **设计与技术表达**：[求职与成长](<../12-Career (求职与成长)/00-Career Standard (求职能力标准与自测).md>)

# 按需维护

- 写作与排版：[笔记规范](<./03-Note Standard (笔记规范).md>)。
- 容易重犯的理解错误：[错误记录](<./05-Mistake Log (错误记录).md>)。
- 版本、来源与性能数字：[来源与时效规则](<./06-Sources & Freshness Policy (来源与时效规则).md>)。
- 笔记本身需要修复的问题：[审计与迁移队列](<./07-Vault Audit & Migration Queue (审计与迁移队列).md>)。
