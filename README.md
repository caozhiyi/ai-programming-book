<div align="center">

<img src="docs/images/book-cover.svg" alt="AI 编程的第一性原理" width="320" style="border-radius: 8px; margin-bottom: 12px;" />

# AI 编程的第一性原理

**不教具体工具怎么用，而是从底层原理出发，讲透 AI 编程的机制、边界与工程落地**

<p>
  <a href="https://caozhiyi.cc/ai-programming-book/"><img src="https://img.shields.io/badge/在线阅读_(中文)-mkdocs-2196F3?style=for-the-badge" alt="在线阅读"></a>
  <a href="https://caozhiyi.cc/ai-programming-book/en/"><img src="https://img.shields.io/badge/Read_Online_(EN)-mkdocs-1565C0?style=for-the-badge" alt="Read Online"></a>
  <a href="README_en.md"><img src="https://img.shields.io/badge/English-README-4CAF50?style=for-the-badge" alt="English README"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey?style=for-the-badge" alt="License"></a>
</p>

<p>
  <strong>22 万字原创工程书 · 20+ 张自绘 SVG 架构图 · 中英双语 · 全文免费在线阅读</strong><br />
  <a href="README_en.md">English README</a> · <a href="https://caozhiyi.cc/ai-programming-book/">中文在线版</a> · <a href="https://caozhiyi.cc/ai-programming-book/en/">English Online Edition</a>
</p>

</div>

---

## 为什么写这本书

在真实项目里深度用了一阵 AI 编程工具或 Coding Agent 之后，你可能也遇到过这些事：

- AI 写的代码编译能过、看着也没毛病，**一跑起来就不对，边界情况总是有问题**；
- 让它修 bug，它认准一个错方向死磕，**改完一处又带出新问题，越改越乱**；
- 团队全员用上 AI，每个人都觉得写得快了，**但整体交付却没见快多少**；
- 上下文、RAG、MCP、Skill、多 Agent、Spec……新概念一个接一个，**工具一更新，刚学完的教程就过时了**。

这本书不教具体工具怎么使用，也不给现成的 Prompt 模板，而是从底层机制出发，顺着一条完整的逻辑主线，一路讲到 Agent 架构、上下文设计、代码评审、团队协同与组织落地。

| 市面上的教程 | 这本书 |
|---|---|
| 怎么写 Prompt、怎么调上下文参数 | 上下文窗口为什么有上限、多轮对话成本为什么飙升，以及 Prompt Caching 为什么反过来决定了上下文该怎么排布 |
| 怎么配置 MCP、怎么搭多 Agent | 为什么单步很聪明的 Agent 一跑长任务就容易失控，以及怎么靠编译器、测试和权限边界兜住底线 |
| 怎么给代码库搭一套向量 RAG | 为什么经典 RAG 在代码场景不好用，以及现代 AI 工具到底是怎么在几十万行代码里实现精准定位 |
| 怎么让 AI 写得更快、产出更多 | 代码越写越快之后，**Code Review 不过来怎么办、团队怎么协作，以及几百个 Skill 怎么避免过期失效** |

---

## 书里的几个核心观点

- **长任务失控，不是因为模型不够聪明**：单步 95% 的成功率，连跑 20 步就只剩 36%。想稳住它，靠的不是让模型“再反思一下”，而是编译器、类型检查、单元测试这些不会犯错的外部防线。（第 7 章）
- **别只评审 Agent 给你的方案，更评要审它没提到的地方**：Agent 眼里只有它读进上下文的那几个文件，看不到跨服务、配置和运行时的隐式依赖。模型越强、方案写得越漂亮，盲区反而越容易被忽略。（第 7 章）
- **省钱和提效，依赖同一种上下文排版**：Prompt Caching 要求前缀保持稳定，模型的注意力特点又决定硬约束该放开头、当前指令该放结尾，两者最后落到了同一种写法上。（第 9 章）
- **测试可信度比覆盖率重要得多**：让 Agent 顺手补测试，它很容易按现有 bug 写死断言、到处 mock、只测 happy path。一旦指标本身成了优化目标（Goodhart 定律），质量门禁就得持续演进。（第 13 章）
- **个人写得快，不等于团队交付快**：个人用得顺手，靠的是对项目的熟悉；团队想拿到红利，得把这些隐性经验沉淀为共享规范与 Skill 放进 Git，同时定期清理过期的旧资产。（第 14–15 章）

---

## 原创结构图预览（全书共 20+ 张 SVG）

<p align="center">
  <img src="docs/images/07-fault-tolerance.svg" alt="Agent 自治权按可逆性分区" width="48%" />
  &nbsp;
  <img src="docs/images/10-code-native-retrieval.svg" alt="代码库原生检索与 Agentic Search 闭环" width="48%" />
</p>

<p align="center">
  <sub>左：第 7 章《Agent 自治权按可逆性分区》　|　右：第 10 章《代码库原生检索与 Agentic Search 闭环》</sub>
</p>

---

## 在线阅读

> **推荐直接看 [在线版（MkDocs）](https://caozhiyi.cc/ai-programming-book/)**：自带目录导航、暗黑模式、代码高亮、全文检索和全部高清 SVG 配图。

也可以直接点下面目录阅读 GitHub 上的 Markdown 原文。

---

## 章节目录

全书共 **4 卷 15 章**，前后递进：不理解模型原理，就看不懂 Agent 为什么这样设计；不理解 Agent，就搞不清上下文和检索怎么取舍；不理解这些基础原理，团队和组织就很容易踩坑。

### 卷一：大模型的运行真相
> [卷一导读](docs/00a.卷一导读大模型的运行真相.md) · 先搞懂底层引擎工作原理，后面的工程判断才有根基。

- **第 1 章** [大模型是怎么思考的](docs/01.大模型是怎么思考的.md) —— Token 化、注意力机制、自回归生成与模型天生的能力边界
- **第 2 章** [与大模型交互的本质](docs/02.与大模型交互的本质.md) —— 无状态多轮的 $N^2$ 成本、Lost in the Middle 与 Chat 范式的由来

### 卷二：从对话到自主
> [卷二导读](docs/00b.卷二导读从对话到自主.md) · 从“你问它答”到 Agent 自主执行任务，中间都有哪些机制？

- **第 3 章** [从问答到执行：Agentic 的运行原理](docs/03.从问答到执行Agentic的运行原理.md) —— ReAct 循环、Function Calling、任务分解与固有瓶颈
- **第 4 章** [工具的标准化：MCP 交互原理](docs/04.工具的标准化MCP交互原理.md) —— 动态发现、三层架构、工具描述怎么写，以及 MCP 的瓶颈
- **第 5 章** [预定义的能力包：Skill 交互原理](docs/05.预定义的能力包Skill交互原理.md) —— 为什么不是所有能力都该做成工具，以及按需加载怎么设计
- **第 6 章** [一个不够用：多 Agent 协作原理](docs/06.一个不够用多Agent协作原理.md) —— 单 Agent 瓶颈、协作拓扑、上下文隔离，以及什么时候不该用多 Agent
- **第 7 章** [Agent 的能力边界与失败模式](docs/07.Agent的能力边界与失败模式.md) ★ —— 误差累积、注意力锚定、隐式耦合盲区，以及按可逆性划分权限

### 卷三：记忆与上下文工程
> [卷三导读](docs/00c.卷三导读记忆与上下文.md) · 怎么给 AI 合适的视野，顺便算清楚 Token 账单。

- **第 8 章** [让 AI 记住你：记忆体系的原理与设计](docs/08.让AI记住你：记忆体系的原理与设计.md) —— 提取、存储、检索、遗忘整条链路，以及项目规则和私人记忆怎么管理
- **第 9 章** [Token 经济学：上下文工程的艺术](docs/09.Token经济学：上下文工程的艺术.md) ★ —— 账单花在哪、少读/少写/少算三个抓手、注意力配额与 Prompt Caching
- **第 10 章** [知识注入：从 RAG 到代码库原生检索](docs/10.知识注入：从%20RAG%20到代码库原生检索.md) ★ —— 经典 RAG 在代码库里为什么不好用，以及检索决定权怎么转到模型侧

### 卷四：工程化与组织化
> [卷四导读](docs/00d.卷四导读工程化与组织化.md) · 从规范、安全、代码评审到团队协同与组织治理，讨论怎么把 AI 变成能长期可靠的工程体系。

- **第 11 章** [规范驱动编程：当需求变成工程产物](docs/11.规范驱动编程：从提示词到OpenSpec.md) —— 全局规则、单次变更规范与模块长期规范怎么进 Git、进 CI
- **第 12 章** [安全与对齐：AI 系统的信任边界](docs/12.安全与对齐：AI系统的信任边界.md) —— 身份、工具风险、数据分级与沙箱隔离四层防线
- **第 13 章** [判定权重建：AI 写的代码该怎么审](docs/13.判定权重建.md) ★ —— 代码写太快审不过来怎么办、五层运行时把关、假测试与变异测试
- **第 14 章** [当 AI 进入团队：协同重排](docs/14.当AI进入团队：协同重排.md) ★ —— 个人闭环与团队闭环的落差、康威定律加速与团队中 Agent 怎么对齐
- **第 15 章** [当 AI 进入组织：从工具到能力底座](docs/15.当AI进入组织：从工具到能力底座.md) ★ —— 旧 Skill 过期失效怎么治理、成对指标防跑偏、中层角色变化与组织经验沉淀

### 附录

**延伸随笔**（跳出具体工程，聊聊 LLM 智能、软件产业、基础设施与工程师职业）
- [智能黑箱：关于 LLM 智能本身的几个判断](docs/llm-intelligence-blackbox.md) —— 从图灵测试与中文房间出发，再看 LLM 的“思考”与智能边界
- [软件吃掉了世界的一半](docs/software-second-half.md) —— 从规则化到 Token 化，软件产业的下半场
- [从 API 网关到 AI 网关](docs/ai-gateway-as-infra.md) —— 当不确定性向基础设施层下沉
- [被重新定价的工程师](docs/engineer-repricing.md) —— 稀缺性迁移与资深工程师的分化

**实用附录**（合上书就能直接用）
- [附录 A · 快速参考卡片](docs/appendix-quick-reference.md) —— 一页速查全书 15 章的核心结论与选型框架
- [附录 B · 30 天实践路径](docs/appendix-30-day-path.md) —— 四周落地清单，把书里的原则一步步搬进你的项目

---

## 适合谁，怎么读

- **适合**：有真实项目经验的一线工程师、Tech Lead、系统架构师、研发管理者。
- **不适合**：零编程基础的初学者、想看 Transformer 数学推导的研究者，或者只想直接抄 Prompt 模板的读者。

**带着问题直接看**：
- Agent 跑长任务老翻车、不知道哪些权限能放开 → 直接看 **[第 7 章](docs/07.Agent的能力边界与失败模式.md)**
- Token 账单居高不下、长对话越聊越笨 → 直接看 **[第 9 章](docs/09.Token经济学：上下文工程的艺术.md)**
- 大项目里 AI 定位不准、纠结要不要建向量 RAG → 直接看 **[第 10 章](docs/10.知识注入：从%20RAG%20到代码库原生检索.md)**
- AI 写代码太快、Code Review 审不过来、担心假测试 → 直接看 **[第 13 章](docs/13.判定权重建.md)**
- 全员用 AI 但团队交付没快多少、Skill 越积累越乱 → 直接看 **[第 14 章](docs/14.当AI进入团队：协同重排.md)** 和 **[第 15 章](docs/15.当AI进入组织：从工具到能力底座.md)**

---

## 本地构建

```bash
pip install -r requirements.txt
mkdocs serve   # 默认 http://127.0.0.1:8000
mkdocs build
```

---

## 关于作者

**曹智轶**（caozhiyi），系统架构师，十年研发经验，专注分布式系统架构、高性能网络、底层系统开发与 AI 工程，研究大模型真正落地时遇到的系统工程问题。现于一线云厂商从事基础设施研发。

- 个人网站：[caozhiyi.cc](https://caozhiyi.cc/)
- 邮箱：[caozhiyi5@gmail.com](mailto:caozhiyi5@gmail.com)（勘误、交流、媒体转载均欢迎）
- 公众号：**煮码宝藏**（持续分享 AI 编程底层思考、架构方法论与后续章节更新）

<img src="docs/images/wechat-qr.jpg" alt="公众号：煮码宝藏" width="140" />

---

## 参与、赞赏与协议

- **参与反馈**：发现错漏、补充案例或交流讨论，欢迎提 [Issue](https://github.com/caozhiyi/ai-programming-book/issues) 或 [PR](https://github.com/caozhiyi/ai-programming-book/pulls)。
- **开源协议**：本书采用 [**CC BY-NC-SA 4.0**](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh) 协议，欢迎署名非商用自由传播与二次创作。
- **支持作者**：如果这本书帮你理清了 AI 编程的底层逻辑，点个 **Star** 就是最大的鼓励；也欢迎请作者喝杯咖啡：

<div align="center">
  <img src="docs/images/wechat-pay.jpg" alt="微信打赏" width="220" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/images/ali-pay.jpg" alt="支付宝打赏" width="220" />
</div>
