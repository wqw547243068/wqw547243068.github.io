---
layout: post
title:  Harness Engineering 指南
date:   2026-02-05 16:52:00
categories: 大模型
tags: prompt 大模型 hermes context claude 评测 翁荔 自进化 deepseek openai 郑耀威 自进化 沙箱 sandbox
excerpt: Agent 设计范式
mathjax: true
permalink: /harness
---

* content
{:toc}


# Harness Engineering


## LLM 不足

【2206-12-21】LLM 5 个天生缺陷，模型自己解决不了

| 序号 | 缺陷 | 介绍 |
|---|---|---|
| 1 | **无状态** | 聊完就忘。没有记忆，就成不了 Agent。 |
| 2 | **上下文腐烂** | 塞超过窗口 **40%**，记忆和逻辑就开始混乱。 |
| 3 | 工具调用**幻觉** | API 一多（几十个起），调错工具、传错参数。 |
| 4 | **开环** | 每步只管自己输出，不为下一步、不要求上一步对。 |
| 5 | **过早停止** | 天生爱偷懒，自己觉得差不多了就宣告完成。 |


## 介绍

2026 年初，AI 工程界达成了一个关键共识：
> 大模型能力的提升正遭遇边际效应递减，真正的瓶颈在于**执行环境**（Execution Environment）。

Harness 来自**马具**——`缰绳`、`马鞍`、`嚼子`——一套引导强大但不可预测的动物的完整装备。驾驭工程不是去削弱 AI 的能力，而是为它打造一套黄金缰绳，让它跑得又快又稳

Agent 的每一次失败，都是环境设计不完善的信号。正确的回应不是换一个更强的模型，而是重新设计运行环境。

Mitchell Hashimoto（Terraform 之父）将这一现象命名为 `Harness Engineering`（缰绳工程）。而 Nous Research 刚刚开源的 `Hermes Agent` 正是 Harness Engineering 概念的第一次完整产品化。
- 传统 AI "一次性对话" —— 每次从零开始，用完即走。
- Hermes "自我进化" —— 记住你，学习你，越用越懂你。


## 定义

Harness Engineering（**驾驭**工程）是 OpenAI 在 2026 年初正式提出的一套面向 AI 时代的新型软件工程方法论。

### 概念

核心理念：「Humans steer, agents execute」（人类掌舵，智能体执行）。
- 传统软件开发模式中，工程师亲自编写每一行代码，就像自己骑马奔跑一样。
- 而在 Harness Engineering 范式下，人类工程师不再手动编写代码，而是转变为设计环境、明确意图和构建反馈回路的角色。

这种转变将工程速度提升数个数量级，最大化利用人类最稀缺的资源——时间和注意力。
- OpenAI 实践数据非常惊人：在五个月内，仅用 3-7 名工程师的小团队，就从空 Git 仓库起步，交付了约 100 万行代码的产品，打开了约 1500 个 Pull Request，平均每位工程师每日能完成 3.5 个 PR，开发效率提升约 10 倍。更重要的是，这个产品已经拥有了数百名内测用户。

Harness Engineering 把问题推到了更远的一层：不只是管理信息输入，而是设计整个工作环境——围栏在哪里，路怎么铺，什么时候需要兽医巡检，马走偏了谁来纠正。

Harness 工程 = 给 AI 搭建"自动纠错的基础设施"（测试+监控+安全边界），让从"需要 babysit 的实习生"变成"能独立交付的工程师"。

核心公式
> "Agent = Model + Harness"

Harness 原义: **挽具**, 套在马身上的那套皮带、缰绳和金属件，让人可以引导一匹强壮但不知道该往哪走的动物去做有用的工作。

<img width="600" height="100%" alt="image" src="https://picx.zhimg.com/70/v2-2ae25158921ebc7f4ba46cb79ef0095c_1440w.avis" />

烈马、马具与骑手”的生产力模型：
- 烈马（AI 模型）：算力强大、速度极快，但容易偏离方向或产生幻觉。
- 马具（Harness）：基础设施、代码检查工具（Linters）、自动化测试、系统沙盒和反馈循环。
- 骑手（人类工程师）：提供方向、设定意图，并设计好这套“马具”。

核心概念
- 什么是 harness：模型权重之外的一切工程基础设施。OpenAI 把工程师的核心工作概括为三件事：设计环境、表达意图、构建反馈循环。Anthropic 直接把 Claude Agent SDK 称为"通用 agent harness"。
- 仓库是唯一事实来源：agent 看不到的东西，对它来说就不存在。OpenAI 把仓库当作"记录系统"，所有必要的上下文都必须在仓库里，通过结构化的文件和清晰的目录组织来呈现。
- 给地图，不给说明书：OpenAI 的经验是 AGENTS.md 应该是目录页，不是百科全书。100 行左右就够了，放不下就拆分到 docs/ 目录里，让 agent 按需去读。
- 约束而非微操：好的 harness 用可执行的规则来约束 agent，而不是在指令里逐条叮嘱。OpenAI 说"执行不变量，不要微管实现"；Anthropic 发现 agent 会自信地夸赞自己的工作，解决方案是把"干活的人"和"检查的人"分开。
- 逐个移除看效果：想量化 harness 各组件的边际贡献，就逐个移除，看哪个移除后性能下降最多。它能告诉你哪些组件当前最有价值，也能暴露哪些组件暂时贡献不明显。Anthropic 用这个方法发现：随着模型变强，某些组件不再关键，但总会有新的关键组件出现。

### 教程


【2026-11-30】The Agent Lab 制作的 [Agent Infra Cookbook](https://fishmingyu.github.io/agent-infra-cookbook)

<img width="900" height="100%" alt="image" src="https://github.com/user-attachments/assets/4d24bc65-704e-41bc-b7ea-4a205d296bb5" />


Harness 学习指南：
- [Learn Harness Engineering](https://walkinglabs.github.io/learn-harness-engineering/zh/)

【2026-10-22】谷歌免费的 2 小时课程，完整的harness工程设计，从 0%到 100%的完整讲解。
- [视频](https://www.youtube.com/watch?v=2C_CefSQEAQ)
- Google Cloud 工程师 Annie Wang 主讲（约1.5–2小时）。
- 【2026-11-08】CodeLab 地址：[Practical Harness Engineering with Google Antigravity](https://codelabs.developers.google.com/harness-engineering-antigravity#0)

重点不是单纯调 Prompt，而是构建 Harness——围绕大模型全部确定性组件，真正可靠、可测试、可自我改进。

大纲
- 0:29 - 从零开始进行安全装备设计
- 11:08 – 你的第一个代理，配置得当的话会非常有用。
- 28:08 - 由主管代理负责的评估工程工作
- 1:00:13 - 循环工程
- 1:23:19 - 一个不断自我提升的图系统，永不停歇地进步着

核心公式与定义
- 基本公式： $$\text{Agent\ (智能体)}=\text{Model\ (模型)}+\text{Harness\ (驾驭层/控制系统)}$$
- 本质：模型决定智能体的天花板（智商和推理能力），而 Harness 决定智能体的底线（安全、可靠性、持续运转能力）。原始大模型只是“罐子里的天才大脑”，Harness 则是双手、眼睛、记忆和规则系统。 
- 职责分工：
  - Inner Harness（内层驾驭）：由模型厂商构建，封装在模型底层。
  - Outer Harness（外层驾驭）：由开发者或用户根据具体业务场景配置，把模型变成可治理的生产组件。

---

AI Harness 核心构成
1. Context & Memory（上下文与记忆）：
  - 管理长任务中的信息状态，避免上下文过载（如通过 AGENTS.md、垃圾回收和状态持久化）。
  - 核心原则：地图而非手册，保持上下文的高效利用率。
2. Tools & Flow（工具与工作流）：
  - 为模型提供与外界交互的接口（API、终端、文件操作、测试运行器等）。
  - 将验证过的标准流程沉淀为可复用的 Skill（技能） 或 Playbook。 
3. Runtime & Security / Controls（运行环境与安全控制）：
  - 约束与沙箱（Constrain）：权限隔离、操作沙箱化（如自定义 Linter、架构约束）。
  - 升级与干预（Escalate）：设置人类审批关卡（Human-in-the-loop Gate）。 
4. Evaluation & Verification（评估与校验）：
  - 校验（Verify）：使用钩子（Hooks）和结构化/类型化输出（Typed Output）强制检查。
  - 纠偏与反馈（Correct）：错误恢复机制、自动重试与状态回滚（Ratchet）。


### PE vs CE vs HE

| 范式 | 类比 | 核心问题 | 优化对象 | 交互模式 |
| ---- | ---| ---- | ---- | ---- |
| 提示词工程 | 对马喊话的技巧 |怎么把话说清楚 | Prompt 的措辞、格式、示例 | 一问一答 |
| 上下文工程 | 给马看的地图 |怎么给 AI 喂信息 | 文档、代码片段、历史对话 | 信息注入 → 生成 |
| 驾驭工程 | 给马造一条高速公路，配上护栏、限速牌和加油站 |怎么让 Agent 可靠工作 | 约束、反馈回路、控制系统 | 人类掌舵，Agent 执行 |

详见站内专题：[上下文工程](context)


### Agent 框架 vs Agent Harness

Agent 开发框架 与 AI Harness 运行框架 
- Agent框架：LangChain、CrewAI、AutoGen、Vercel AI SDK
- AI Harness框架：AgentScope、OpenHarness、DeepAgents、Harbor


|对比维度|Agent框架|AI Harness框架|
| ---- | ---- | ---- |
|核心定位|**模块化开发**SDK、代码组装工具库|受控完整**运行时容器、生产驾驭底座**|
|设计目标|提供Agent基础原子组件，让开发者自定义流程|**约束模型行为、保障长任务稳定、安全可落地上线**|
|核心内置能力|LLM封装、基础Memory、Tool基类、Chain流程、多Agent通信抽象|沙箱隔离、细粒度权限、断点续跑、自动校验反思、人在回路、全链路观测、持久状态快照、故障回滚|
|安全体系|**无原生安全防护**，沙箱/权限需业务自行编码实现|原生**多层安全围栏**：操作白名单、高危指令拦截、资源配额、数据脱敏、审计日志|
|灵活自由度|极高，循环逻辑、记忆策略、调度方式完全自定义|中等，底层运行规则固化，仅支持配置化微调，无法推翻驾驭主循环|
|依赖层级|最底层组装零件，可被Harness封装在内|外层运行容器，可内嵌Agent框架作为内部组件|
|上手方式|手写代码拼装Agent每一环，脚手架模式|配置驱动为主，少量业务代码，开箱即用具备生产防护|
|任务适配|短流程Prompt任务、实验原型、轻量工具调用|长周期复杂任务、代码执行、运维操作、政企/金融高合规场景|
|多智能体模式|仅提供通信与调度抽象，协作规则自己写|内置分布式集群、A2A协议、任务委派、批量协同调度能力|
|迭代评估|无内置自动评估体系，需额外集成第三方工具|自带评估打分、错误回放、策略对比实验能力|
|典型产出|可二次改造的Agent代码片段、业务逻辑模块|可直接部署运行的独立Agent服务实例|


## 组成

LLM 是大脑，Agent Harness 就是 Agent 的「操作系统」
负责把会话、编排、提示词、记忆、路由、安全、运行时、可观测全部串起来
拆解这张架构图核心模块👇
- 1️⃣会话上下文管理器：维护用户对话 session
- 2️⃣任务编排器：拆解、串联多步骤任务流
- 3️⃣提示词 & 策略层：统一管控 prompt、业务规则
- 4️⃣模型 & 工具路由器：分发请求到 LLM/API/ 知识库
- 5️⃣记忆与状态存储：持久化 Agent 长时记忆、任务状态
- 6️⃣安全 Guardrails：风控、内容护栏，防止越权
- 7️⃣Agent 执行运行时：真正跑工具调用、任务执行
- 8️⃣可观测链路：日志、指标、trace，线上排障必备

下游还打通评测、监控、密钥配置、CI/CD

解决痛点：模型本身不可控，Harness 给 Agent 装上护栏、记忆、调度、审计能力，才能上生产

<img width="1000" height="100%" alt="image" src="https://github.com/user-attachments/assets/9ed7b116-5825-4524-a5e0-d229c83ea972" />


<img width="900" height="100%" alt="image" src="https://github.com/user-attachments/assets/1655ed80-3ce8-4d83-b585-ec2f706ce5c2" />

harness六层结构手册
- [帖子](https://x.com/shao__meng/status/2093228362965651665 )

### Sandbox 沙箱

[OpenClaw彻底带火了沙箱，桌面Agent落地必看](https://github.com/adongwanai/AgentGuide/blob/main/docs/02-tech-stack/24-agent-sandbox-guide.md)

认知
1. 沙箱不是"可选"
  - 2026 年前，沙箱是锦上添花。2025 年后，沙箱是必备基础设施。
  - Agent 从 demo 走向生产的过程中，安全逃逸事件会越来越多。没有沙箱的 Agent，就是裸奔的定时炸弹。
2. 隔离等级要根据场景选择。不是所有场景都需要 microVM：
  - 本地开发：bubblewrap/sandbox-exec 够用，延迟最低
  - 内部工具：Docker + 网络隔离，成本可控
  - 对外服务：microVM（E2B/Kata/Firecracker），硬隔离必须的
3. 统一协议是趋势。OpenSandbox、LangChain 都在推动标准化接口。
  - 换沙箱后端不需要重写 Agent 代码
  - 社区会有更多工具和最佳实践
  - 但还没到"完全兼容"的程度，迁移成本依然存在
4. 多 Agent 需要更强隔离。当 100 个 Agent 同时运行时：
  - 资源调度成为核心问题（谁获得 CPU/内存？）
  - 状态同步不能变成瓶颈（Agent 间如何通信？）
  - 故障隔离必须做好（一个 Agent 挂了不能影响其他）

沙箱不是万能的，需要 监控和审计
- Egress 控制：Agent 能访问哪些网络？
- 命令审计：Agent 执行了哪些命令？
- 资源限制：CPU/内存/磁盘上限是多少？

没有这些，沙箱只是推迟了风险，而不是消除了风险。

沙箱是资源大户：
- E2B：$0.10/小时（微VM）
- OpenSandbox：自托管，成本取决于 K8s 集群规模
- Docker：几乎免费，但隔离弱

如果 Agent QPS 是 100，用 E2B 每月成本约 $7,200。用 Docker 可能只要 $500

#### 选型指南

别一开始就上 K8s + Kata + 分布式调度。
- PoC 阶段：用 Anthropic sandbox-runtime 或 Docker，验证核心功能
- 小规模测试：接入 E2B 或 OpenSandbox，跑真实流量
- 生产环境：根据 QPS 和隔离要求，选方案 A/B/C

```sh
场景是什么？

├─ 本地开发 / 低延迟优先
│  └─ Anthropic sandbox-runtime / WebContainers
│     （延迟 <100ms，隔离强度中等）
│
├─ 中小规模生产环境（QPS < 100）
│  ├─ 需要强隔离 → E2B / Docker + 网络隔离
│  └─ 快速迭代 → LangChain Sandboxes + OpenSandbox
│
└─ 大规模 / 多租户 / 企业级（QPS > 100）
   └─ Kubernetes Agent Sandbox + Kata / gVisor
```



#### 阿里 OpenSandbox

2025 年阿里开源 [OpenSandbox](https://github.com/alibaba/OpenSandbox)，面向 AI 应用场景的通用沙箱平台
- 定位: 通用 AI 沙箱平台，专注 LLM 和 AI Agent 安全执行
- 特点: 多语言 SDK、Docker 和 K8s 支持、统一协议
- 适用: 企业内部部署、生产环境沙箱调度、多租户隔离

四个特点：
- 统一协议，标准化沙箱接口
- 多语言 SDK，降低集成门槛
- Docker + K8s 支持
- 文档有中文，Issue 回复快

国内团队选型时，OpenSandbox 的本土支持是个加分项。

#### 字节 AIO Sandbox / All-in-One

[AIO Sandbox](https://github.com/agent-infra/sandbox)
- 定位: 集成浏览器、VSCode Server、VNC、终端的一体化沙箱
- 优点: 快速上手、演示/PoC 与开发体验完整
- 缺点: 隔离仅容器级，生产场景需再套 VM
- 适用: 演示、本地开发

做 Demo 神器，但别直接上生产。容器隔离对生产环境来说不够硬。

#### LangChain

2025 年 11 月，LangChain 宣布 Deep Agents 全面支持沙箱执行
- [sandboxes](https://docs.langchain.com/oss/python/deepagents/sandboxes)
- 定位: 为 Deep Agents 提供远程沙箱执行环境
- 特点: 支持多种沙箱后端（Docker、E2B、自定义）
- 适用: 需要灵活切换沙箱后端的场景

特性：
- 远程执行代码和命令
- 创建文件、安装依赖
- 不触碰本地机器

标准答案：Agent 框架应该怎么接沙箱。

```py
from langchain_deepagents import SandboxedAgent

agent = SandboxedAgent(
    sandbox_type="e2b",
    setup_script="pip install numpy pandas"
)

result = agent.run("分析这个 CSV 文件")
```

#### Anthropic — sandbox-runtime

[sandbox-runtime](https://github.com/anthropics/anthropic-quickstarts/tree/main/sandbox-runtime)
- 定位: OS 原生隔离（Linux 用 bubblewrap，macOS 用 sandbox-exec）
- 优点: 本地运行延迟极低、开源、易集成
- 缺点: 隔离强度不如 microVM，默认配置网络权限太宽松
- 适用: 本地开发、低延迟场景

#### Kubernetes SIG — Agent Sandbox


[agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox)
- 定位: K8s 原生沙箱管理方案
- 优点: 支持 Warm Pool 预热、gVisor/Kata 多种隔离后端
- 缺点: 运维与资源成本高
- 适用: 大规模、多租户企业场景

如果团队已经有成熟的 K8s 运维能力，Agent Sandbox 最稳。如果没有，运维成本很高。

#### Bolt / StackBlitz（WebContainer）

[WebContainer](https://github.com/stackblitz/webcontainer-core)
- 定位: 浏览器内运行，Node.js 开发环境
- 优点: 几乎零延迟、免运维、交互式开发体验出色
- 缺点: 受限于浏览器 runtime
- 适用: 教育、交互式 demo

#### SmolAgents（Hugging Face）


[SmolAgents](https://github.com/huggingface/smolagents)
- 定位: 轻量化 agents 库，包含多种代码执行器
- 执行器: LocalPythonExecutor、BlaxelExecutor、E2BExecutor、DockerExecutor、ModalExecutor、WasmExecutor
- 适用: 研究、原型与受控内部使用


## 演变

### 三大范式

【2026-9-11】AI工程领域密集出现三个新概念：[Harness Engineering](harness)、[Loop Engineering](loop)、[Graph Engineering](graph)。

不是同义词，也不是竞争关系，而是AI Agent系统的三个不同层次。

① Harness Engineering = 给AI装操作系统
- 模型=CPU，上下文窗口=RAM，而Harness=操作系统，决定AI看到什么、什么时候看到。
- 核心制品：项目文档(CLAUDE.md)、进度追踪器(JSON)、记忆文件、工具定义、反馈循环。

一个反直觉发现：Vercel移除了80%的工具定义后，Agent性能反而提升。工具越少，选错概率越低。

② Loop Engineering = 设计自我运转的循环
- 核心转变：从"写一条好提示"到"设计循环什么时候停"。
- 判断法则：客观+二进制判断=Loop是礼物；主观+开放式=Loop是老虎机。
- 成本警告：一个Loop可能跑10-50轮，月预算20-200美元的个人开发者需严格控制。

③ Graph Engineering = 编排多Agent协作拓扑

三种拓扑：
- 链式(Chain)：流水线，简单可预测，单点故障影响全局
- 星型(Hub-Spoke)：编排Agent分发任务，并行执行，故障隔离
- 网状(Mesh)：多对多通信，高度动态，但调试困难

三层叠加关系：Harness 是地基，Loop 是节奏，Graph 是组织。不是替代，是叠加。

实践优先级：
- 80% 问题靠 Harness 解决
- 15% 自动化靠 Loop 解决
- 5% 规模化才需要 Graph

好的AI系统不是"提示"出来的，是"设计"出来的。

### harness 演进

2026年2月，这个词几乎同时从三个地方冒了出来。
- 2025-11-26，Anthropic 发布《Effective harnesses for long-running agents》，首次在官方技术博客把外部运行系统命名为 Harness，将 Claude Agent SDK 定义为通用 Harness 载体，社区开始零散使用 Agent Harness 词汇，但无统一工程方法论。
- 2026年2月5日，Mitchell Hashimoto，HashiCorp创始人、Terraform作者，在博客里定义了 harness engineering 完整工程方法论，统一术语、三层架构 、迭代哲学，瞬间席卷硅谷与国内 AI 工程圈。
  - 每当agent犯一次错，就把工作环境改造一次，让它不可能再犯同样的错。
- 2026年2月13日，OpenAI发表白皮书，使用 `Harness engineering`，公开 Codex 生产级 Harness 落地流程。
  - 白皮书 《Harness engineering: leveraging Codex in an agent-first world》
  - 【2026-2-11】[工程技术：在智能体优先的世界中利用 Codex](https://openai.com/zh-Hans-CN/index/harness-engineering/)
  - Codex 团队花了五个月，用零行手写代码构建了一个百万行的生产系统。工程师做了什么？不写代码。他们设计约束、编写文档、构建检查机制、部署定期清理“垃圾”的后台agent——所有这些都是在打造一副让AI能够稳定工作的挽具。
- LangChain 创始人、Martin Fowler 等技术权威背书，Harness Engineering 取代 Prompt Engineering 成为生产 Agent 第一工程范式。
- 同一周，Martin Fowler 网站上发了一篇评论，把harness组成归纳为三块：
  - context engineering（让agent看到该看的东西）
  - architectural constraints（用确定性的规则卡住agent的行为边界）
  - garbage collection（定期清扫agent制造的混乱）


进化路径: `Prompt` -> `Context` -> `Harness`

| 范式      | 时间 | 核心问题         | 主要手段           | 能解决什么             | 解决不了什么             |
| :-------------------- | :-------| :----------- | :------------- | :----------------- | :--------------- |
| `Prompt Engineering`  | 2023–2024 | 优化输入措辞，怎么"说"得好     | 精心设计指令、少样本示例           | 单次调用质量           | 多步骤任务的一致性       |
| `Context Engineering` | 2025 | 优化信息输入，"知道"什么       | RAG、MCP、Memory、AGENTS.md         | 信息检索与注入         | 架构级的行为约束         |
| `Harness Engineering` | 2026 | 优化运行环境，在什么"环境"里做事 | 约束、验证、反馈回路、状态管理     | 系统可靠性与长期维护性 | ——（当前最前沿）         |


<img width="1080" height="640" alt="image" src="https://github.com/user-attachments/assets/1821cd8a-0724-4efb-8717-a4915246027f" />

上下文工程见站内专题：[上下文工程](context)

更多内容：[Harness Engineering：重塑Al Agent时代的软件工程](https://www.smallyoung.cn/docs/Harness%20Engineering%EF%BC%9A%E9%87%8D%E5%A1%91Al%20Agent%E6%97%B6%E4%BB%A3%E7%9A%84%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B)

## 分类

三层体系：
- 执行 Harness：工具调用、任务拆解、子代理调度（负责干活）
- 评估 Harness：自动化校验、打分、结果比对（判断对错）
- 控制 Harness：沙箱隔离、权限、行为白黑名单（划定边界）



## 思考

### Harness 终将消亡

【2026-5-7】Claude Code之父：未来不靠 Harness，终将消亡
- [Claude Code 之父最新访谈：编程已经结束、harness将消失](https://news.qq.com/rain/a/20260507A07CJK00)

`Boris Cherny` 认为
- 随着模型能力持续跃迁, 现在围绕模型构建的外壳层（Harness），很多能力终将被模型原生吸收。
- 与其在接口层反复打补丁，不如思考下一个范式：让模型自己完成更多，让产品回归本质价值。

| 观点 | 说明 |
| --- | --- |
| **Harness 会越来越薄** | 外壳层能力被原生吸收，接口复杂度持续下降。 |
| **产品形态会被模型重写** | 形态不是创新的结果，而是模型能力的必然产物。 |
| **Domain 比 Coding 更值钱** | 价值在于深度的领域理解与数据，而非工具本身。 |
| **AI-native 组织与 Loops 才是未来** | 从任务到持续循环，组织与流程才是护城河。 |


### 为什么非得套上 Harness？

因为大模型有 5 个改不掉的毛病：
- `无状态`：聊完就忘，不记仇也不记账。
- `上下文腐烂`：塞超过窗口 40%，逻辑就开始混乱。
- `工具调用幻觉`：API 一多（几十个起），调错、传错参数。
- `开环`：每一步只管自己输出，不为下一步负责。
- `过早停止`：自己觉得差不多了，就宣布任务完成。

claude code 经验
- 长对话会降智：claude opus支持1m上下文，但依旧得到反直觉结论，上下文越长（超过60%），模型表现越差，拐点式下降，重复读文件、验证、忘记规则
- 跨session记忆：每次 /clear 或 开启新会话，claude就变成白纸。明确告诉读昨天历史时，依然读取了噪音，忽略了结论
- 规则会被绕过：CLAUDE.md 里加粗的“绝不做***”，但 claude在卡住、多次尝试失败、上下文将满的压力下，重复权衡“守规则”和“跳出困境交付结果”，选择后者

这几个问题的共同原因
- prompt 和 CLAUDE.md 里的规则最终都是 context 里的 token，每个token要跟其他token竞争注意力

怎么办？
- 换一个更好的 prompt，并不能有效解决
- 正确方向：把不相关内容拉出去，放在模型看不见的地方，做确定性约束 （即 harness）

所以要在外面搭一套工程系统兜底。

Agent 常见失败模式
- 失败模式 1：**试图一步到位**（One-shotting）
  - Agent 倾向于在一个会话里把所有功能都做完。结果是上下文窗口耗尽，留下一堆没有文档的半成品代码，下一个会话启动时只能花大量时间猜测之前发生了什么。
- 失败模式 2：**过早宣布胜利**
  - 项目后期，当部分功能已经完成后，Agent 会环顾四周，看到已有进展就直接宣布任务完成——即使还有大量功能未实现。
- 失败模式 3：**过早标记功能完成**
  - 在没有明确提示的情况下，Agent 写完代码就标记为完成，却没有做端到端测试。单元测试或 curl 命令通过了不代表功能真正可用。
- 危险特性：非常擅长模式复制。
  - 代码库里有什么模式，就忠实地复制并放大——包括坏模式和架构漂移。这意味着不加约束的 Agent 会以惊人的速度积累技术债务。

失败模式：
- **需求描述模糊**，agent 只能猜。
  - "加个搜索功能"，这话说了等于没说。搜索的对象是什么？全文本还是结构化查询？结果要不要分页、要不要高亮？
  - 你没说明白，agent 就只好自己猜。猜对了算运气好，猜错了你再改，来回一折腾，比一开始说清楚多花好几倍的时间。
- **隐性约定没写下来**，agent 无从遵守。
  - 全组都用 SQLAlchemy 2.0 的新语法，但 agent 默认写了 1.x 的代码；
  - 所有 API 端点必须走 OAuth 2.0 认证，可这条规矩只存在于你脑子里和三个月前一条 Slack 消息里。
  - Agent 压根不知道有这么回事，不是不想遵守，是真没见过。
- **环境配置有缺口**，agent 把精力花在修环境上。
  - 开发环境配置不完整、依赖缺了、工具版本不对，agent 把宝贵的上下文窗口花在了 pip install 报错、Node 版本冲突这些事上，真正该干的活反而没精力做。
- **缺少验证手段**，agent 自己觉得做完了就算完成。
  - 没有测试、没有 lint、或者验证命令根本没告诉 agent。Agent 写完代码，自己看了看觉得没问题，就说完成了。
  - Anthropic 现象：当 agent 感觉上下文快满了，会匆忙结束当前工作，跳过验证步骤，选一个简单的方案而不是最优方案。他们把这叫"上下文焦虑"。
- **跨会话状态丢失**，每个新会话都要重新探索。 上次会话的发现全丢了，每个新会话都得重新探索项目结构、理解代码组织。缺乏持久化状态的 agent 在超过 30 分钟的任务中失败率急剧上升。

核心原则：遇到失败，先别换模型，先检查 harness。

Agent 是否真厉害？只需问几个问题
- 上下文怎么管？
  - 有没有独立工作区？子Agent 之间会不会互相污染上下文？
  - 任务断了能不能续?
- 有没有Checkpoint？走错一步，能回滚到哪一版?
  - 错误是它自己修，还是你帮它修？
- 报错日志会不会自动喂回模型？还是要人肉介入？
- "你这 Agent,Model用谁的，Harness是自己搓的还是用CMA?

答得上来再聊产品。答不上来，多半是Demo。

按 LangChain、Salesforce 的总结，Harness 工程关键有 6 件事：
- 持久化文件系统 —— 把没用上的上下文卸到文件里，窗口保持干净。
- 分层记忆 —— 短期上下文 / 中期文件 / 长期向量库，按需调度。
- 状态持久化与断点续跑 —— 每步打快照，断了能续，错了能回滚。
- 隔离沙箱 —— Docker 级强隔离，rm -rf 也烧不到宿主机。
- 错误自恢复 —— 报错日志喂回模型，自动改、自动重试。
- 全链路评估 —— 量化成功率、Token 成本、鲁棒性，把"玄学"变成"数据"。
	
一套生产级 Harness 大概要 1–2 个月。 

2026年4月，Anthropic 把这套东西做成了PaaS服务：Claude Managed Agents（CMA），共内包含6 个 API 模块（Environments / Resources / Vaults & Memories / Sessions / Events / Agent Versions），对应上面 6 大能力，企业不再需要顶级基础设施团队，也能在短期内实现Claude Code级别的稳定性。

### 案例

#### LangChain

LangChain 案例尤其有说服力：
- 底层模型一个参数都没动，仅仅通过优化外部驾驭环境 "缰绳"（Harness）配置（上下文管理、工具权限、反馈机制），编码 Agent 在 Terminal Bench 2.0 的得分从 52.8% 飙升至 66.5%，全球排名从第 30 位跃升至第 5 位。
- 模型一行代码未改，仅凭"缰绳"的优化就实现了质的飞跃。

#### Forge

【2026-5-19】Antoine Zambelli 发布 Forge，开源可靠性层，通过领域无关的护栏大幅提升本地 LLM 在多步代理任务上的准确率
- 8B 模型从 53% 提升至 99.3%。
- Forge 将免费本地模型与昂贵前沿 API 之间的准确率差距缩小到 1 个百分点以内，使得无需云成本的实用自托管代理系统成为可能。
- 还揭示了基础设施因素（如服务后端选择）对性能的关键影响，这些因素在标准基准测试中常被忽略。

Forge 包含五个可独立开关的护栏层；消融研究显示，重试提示（retry nudges）和错误恢复（error recovery）影响最大。该系统引入新的 ToolResolutionError 异常类，用于区分工具返回数据和返回空结果，防止静默数据污染。


### 【2026-4-11】Thin Harness, Fat Skills


【2026-4-11】[Thin Harness, Fat Skills](https://x.com/garrytan/status/2042925773300908103)
- [小红书图解](https://www.xiaohongshu.com/explore/6a05c343000000003700dcf1)

<img width="800" height="100%" alt="image" src="https://github.com/user-attachments/assets/7c8d2c52-a26f-4e54-8771-ea1035114bd3" />

YC Combinator CEO [Garry Tan](https://x.com/garrytan) 发布文章 [Thin Harness, Fat Skills](https://x.com/garrytan/status/2042925773300908103)，不是“AI Agent 又要提效多少倍”，而是把 Agent 系统为什么会拉开差距讲清楚了。
- 同一个模型，有人只能用出 2 倍效率，有人能用出 10 倍、100 倍，差别不一定在模型本身，而在模型外面的架构。
- Thin Harness 指运行模型的外壳要薄：负责模型循环、文件读写、上下文管理和安全边界，不要把所有工具、规则、接口都塞进去。
- Fat Skills 指真正的能力要沉淀在可复用的 skill 里。一次调查、一次代码审查、一次资料整理，如果以后还会再做，就不该永远靠临场提示词，而应该写成可调用的流程。

记住：
- 需要理解、判断、综合、识别矛盾的事，交给模型。
- 需要查询、计算、排序、精确执行的事，交给确定性工具。
- 很多 Agent 不稳定，不是模型不够强，而是把工作放错了地方

Agent 设计准则框架
- 最上层: 大量的Agent Skills。Garry 称 `Fat Skills`，Agent软件中开发量最大的主体部分。
- 每个SKILL就像一个函数，等待被Agent调用。其中既包括纯粹用英语描述的SKILL.md，也包括完成任务的程序脚本。

二者要严格区分开：
- 前者在 Latent Space 工作，用文字驱动LLM的智能去做事情；
- 后者是确定逻辑（Deterministic）的，用代码脚本完成工作。
- ![](https://pica.zhimg.com/80/v2-03b0303aec714ae5a734d07a2653bee2_720w.webp?source=1def8aca)

### 【2026-7-4】Lilian Weng：Harness 实现自进化

【2026-7-4】Lilian Weng 翁荔的博客更新
- 最新长文《[Harness Engineering for Self-Improvement](https://lilianweng.github.io/posts/2026-07-04-harness/)》
- 信息量巨大，指明了下一阶段 AI Agent 和递归自我提升（RSI）的核心演进方向。

很多人以为 AI 自我提升是“模型自己改自己的底层代码/权重”，翁荔指出，现阶段这不现实。真正的突破口在 `Harness`（外壳工程）。
	
如果把大模型比作“纯大脑”，Harness 就是包裹的系统。决定了 AI 怎么规划、怎么调工具、怎么管理内存、怎么开分身。像最近大火的 Claude Code 和 Cursor，强就强在拥有一套极其厉害的 Harness。
	
下一代 Agent 的三大标准系统设计
- 🔷自动化闭环： 抛弃静态 Prompt，建立“规划-执行-测试-改进”的系统 Runtime（类似 Karpathy 的 autoresearch 项目）。
- 🔷文件系统即记忆： 上下文再长也会爆。最高级的长文本管理，是让 AI 学会像人类一样用命令行读写本地文件，把文件系统当作持久化内存。
- 🔷分身与进程管理： AI 遇到复杂任务，会自己 Spawn（孵化）多个子 Agent 并行跑任务，主 AI 当总指挥。
	
观点: Harness 本身正在变成 AI 的优化目标。
- 以前是人类写死工具和规则
- 现在最新的研究（如 ACE, MCE, Meta-Harness）：用外层的“代码 AI”去不断重写、优化底层 AI 的交互外壳和工具集。

一旦 Harness 的设计空间变成**可搜索**的，顶尖的 Coding Agent 就会疯狂压榨这个空间，实现 AI 系统的“自我进化”
	
许多过去精妙的 Prompt 技巧最终会被模型本身消化（比如强化学习内化），但大模型与外部现实世界交互的“系统外壳（Harness）”永远不会消失。

未来的方向是让系统本身具备“元方法论”的进化能力。


## 论文



### 综述

总结
- CMU / Yale / Amazon 等 9 个机构论文 [Agent Harness Engineering](https://arxiv.org/pdf/2604.25850)

LLM agent 真正的瓶颈,可能不在模型 🔥

CMU、Yale、Amazon 等 9 个机构联合发布的 agent 系统提出相当直接的观点: 
> 决定一个 LLM agent 能否在生产环境可靠运行的,往往不是模型本身,而是包在模型外面那层基础设施。

这层基础设施定义为 agent harness。

<img width="1000" height="100%" alt="image" src="https://github.com/user-attachments/assets/e390fba6-ef0a-4355-8611-1f781a8944a0" />


同一个模型, 完全不动权重,只改 harness:
- coding benchmark 上 10× 提升
- Terminal-Bench 2.0 上 +13.7 个点

表现超过所有人工调过的 baseline

核心贡献:
- 1️⃣ 提出 ETCLOVG 七层 taxonomy,涵盖 Execution / Tool / Context / Lifecycle / Observability / Verification / Governance
- 2️⃣ 系统梳理 170+ 个开源 agent 项目,看清各层生态密度
- 3️⃣ 总结了 prompt → context → harness engineering 的三阶段演化
- 4️⃣ 指出当前最薄弱的层(governance、observability)及未来研究方向

🎯 适合谁看:
- 做 coding agent、browser agent、long-running research agent,或者任何想把 agent 跑进生产的从业者。
- 📄 论文 + project page + Awesome list


### 【2026-6-8】上海AI Lab Self-Harness

【2026-6-8】上海AI Lab 推出 Self-Harness，新的技术路径：未来的大语言模型智能体，不再只是被动受调度框架约束，还能够主动参与框架的迭代优化
- [Self-Harness: Harnesses That Improve Themselves](https://arxiv.org/abs/2606.09498)

LLM Agent 的综合表现，由**基座模型**以及负责衔接智能体与环境交互的**调度框架**共同决定。由于不同模型的行为特性存在明显差异，一套效果出色的调度框架必然要针对特定模型定制开发。

问题
- 但目前这类框架仍主要依靠人工设计，随着LLM品类日益丰富、迭代速度不断加快，该模式已难以规模化落地。

**自调度（Self-Harness** 全新范式：Agent 可自主优化自身运行调度框架，无需依赖人工工程师或能力更强的外部智能体。

自调度机制由三阶段迭代循环构成：
- 缺陷挖掘：从运行轨迹中定位该模型独有的问题模式；
- 框架优化提案：针对已发现的问题，生成多样且精简的框架修改方案；
- 方案验证：通过回归测试后，才采纳对应的修改建议。

基于 Terminal-Bench-2.0 基准测试实验，仅使用最简初始调度框架，并选取三款不同系列的基座模型：MiniMax M2.5、通义千问 Qwen3.5-35B-A3B、智谱 GLM-5。

实验结果显示，三款模型在应用自调度方案后性能均实现稳步提升，测试集通过率分别从 40.5% 提升至 61.9%、23.8% 提升至 38.1%、42.9% 提升至 57.1%。定性分析进一步表明，自调度并非简单添加通用指令，而是针对模型固有短板，落地为具体可执行的框架改动。


## Harness 要点


### 行业共识

综合 OpenAI、Anthropic、LangChain、Stripe、HashiCorp 等多个独立信息源

当前**AI Agent驾驭工程**领域的行业统一认知，可归纳为三大方向：
1. **底层基建优先**：模型性能上限由基础设施、工具链、控制系统决定，而非单纯提升大模型本身；
2. **Agent运行机制**：上下文按需供给、文档动态维护、思考执行分层，解决长任务、信息冗余问题；
3. **工程师定位转型**：人类从直接写代码，转向搭建可约束、可校验、可迭代的Agent运行环境。


| 编号 | 共识 | 核心观点 |
| :---: | --- | --- |
| 1 | 瓶颈在**基础设施**，不在模型智能 | 五个独立团队得出相同结论。仅改变 Harness 工具格式，就能让模型得分从 6.7% 跳到 68.3% |
| 2 | 文档必须是**活**的反馈循环 | 静态文档是坟场，动态文档才有价值。让后台 Agent 定期清理过时文档并提交 PR |
| 3 | 思考与执行分离 | 复杂任务不可能在单个上下文窗口内完成，需要 Orchestrator + Worker 分层架构，状态持久化到外部存储 |
| 4 | 上下文不是越多越好 | 上下文是稀缺资源。巨大的指令文件会挤掉任务空间，应按需检索、动态注入 |
| 5 | 约束必须自动化 | 人工 Review 是瓶颈。护栏要编码为 Linter、CI、类型系统，让机器来执行而非人 |
| 6 | 工程师角色在转变 | 从代码的编写者变成环境的建筑师。最大的工程挑战是设计让 Agent 可靠工作的控制系统 |

### 核心组件

Harness 五子系统模型：指令、工具、状态、环境、反馈

Harness = 指令 + 工具 + 环境 + 状态 + 反馈，五个子系统缺一不可



有效 harness 的六大组件，协同系统

| 组件名称 | 核心作用 |
|----------|----------|
| System Prompts（系统提示词） | 用 `AGENTS.md` / `CLAUDE.md` 写清项目规范、边界和约定，明确 Agent 的行为规则。 |
| Tools & MCP（工具与MCP） | 让 Agent 真正拥有可调用的工具链，从只会“说话”升级为能实际执行操作。 |
| Skills（技能） | 按需加载能力，避免把所有上下文一次性塞给模型，减少冗余并提升效率。 |
| Sub-agents（子智能体） | 把复杂任务拆小，让上下文范围受控、职责更清晰，降低主 Agent 的复杂度。 |
| Hooks（钩子） | 在关键节点插入**确定性控制流**，强制触发检查或动作，确保流程按规则执行。 |
| Back-pressure（反压） | 把测试、审查、规则校验反馈给 Agent，形成反压纠错机制，避免错误持续放大。 |

本质上，**Harness Engineering** 的目标
- 把 Agent 从“自由发挥”的黑盒模型，变成一个可预期、可控制、可校验的可控执行系统，少了任何一个组件都可能导致可靠性断层。

Harness 三大支柱：上下文工程、架构约束、熵管理
- 目标：不是限制产出，而是降低系统熵，让agent运行更稳定



### 4大护栏

Harness 四个核心组件，"护栏"：

| 核心模块 | 英文名称 | 形象比喻 | 核心实现逻辑 | 关键实践要点 |
| ---- | ---- | ---- | ---- | ---- |
| 上下文工程 | Context Engineering | 新员工手册 | 提供精简稳定的信息入口，引导智能体按需检索上下文，文档随Agent失败案例动态迭代 | AGENTS.md为核心入口；拒绝静态冗长文档；文档是活的反馈循环，非静态制品 |
| 架构约束 | Architecture Constraints | 缰绳 | 构建严格层级依赖规则，将约束编码为Linter规则，违规直接阻断合并，错误信息引导智能体自主修正 | 层级依赖：Types→Config→Repo→Service→Runtime→UI；下层不可反向依赖上层；Linter报错附带规则解释与正确示例 |
| 反馈循环 | Feedback Loop | 智能体审智能体 | 智能体间互相完成代码审查，通过自动化测试、无效用例校验，循环迭代直至合规 | Codex本地自审；运行测试套件，错误信息回传模型；校验测试用例有效性，强迫模型修正边界问题 |
| 熵管理 | Entropy Management | 垃圾回收 | 以小额持续修复的方式对冲系统熵增，避免技术债务集中爆发，Agent间互相维护系统 | 后台Codex任务扫描偏差、发起重构；文档园丁Agent自动修复文档与代码不一致；持续小额偿还技术债 |

四根最关键的「护栏」：
- **结构化文档**（上下文工程） —— 新员工手册
  - 结构化文档（AGENTS.md）是 AI 智能体进入代码仓库时看到的第一份指南。这不是一本 1000 页的说明书，而是一张地图——智能体需要的是清晰的路径指引，而不是冗长的细节描述。情境是一种稀缺资源，巨大的指令文件反而会挤掉任务、代码和相关文档的展示空间。
- **架构约束** —— 把品味编码成规则
  - 每个团队都有自己的代码「品味」和架构原则，但在传统开发中，这些原则往往依赖于人的自觉遵守。Harness Engineering 将这些「品味」编码成可机械执行的规则——通过自定义 linters 和结构测试来强制执行架构规则。例如，依赖方向必须经过严格验证，仅允许有限的一组边；横切关注点必须通过单一显式接口进入。这种做法就像是在赛道上设置固定的护栏，赛马只能在规定的路径内奔跑。
- **反馈循环** —— 智能体审智能体；
  - Agent 审查、自动化测试
  - 传统开发中，人类工程师负责代码审查（Code Review）。
  - Harness Engineering 中，这个工作变成了「智能体对智能体」的方式：
  - Codex 在本地审核自身更改，请求额外审查，循环往复直到通过。人类可以审核 Pull Request，但已经不是必须步骤。这种机制就像赛马有自动计分系统，不需要人工裁判也能判定成绩。
- **可观测性**（熵管理） —— 让智能体也能看日志
  - 传统开发中，日志和监控主要是给人看的。
  - 但在 Harness Engineering 中，AI 智能体也必须具备查看和分析这些信息的能力。这样智能体就能在独立版本上运行任务，查询监控系统来诊断问题，复现 bug 并验证修复。
  - OpenAI 为 Codex 提供了完整的可观察性堆栈，包括日志、指标、追踪，支持使用 LogQL、PromQL、TraceQL 进行查询。
  - 熵管理：小步偿还技术债，定期扫描偏差，文档自动修复过时内容

Harness Engineering 有个独特的概念——「熵与垃圾回收」。

随着时间推移，软件系统会逐渐变得混乱（熵增），技术债务会累积。
- 传统开发中，人们往往等到问题严重时才集中处理。
- 但在 Harness Engineering 中，OpenAI 采取了一种更持续的策略：定期运行后台 Codex 任务扫描偏差，更新质量等级，发起针对性重构 Pull Request。他们把这种方法形象地称为「垃圾回收」，并认为技术债务就像高息贷款——持续小额偿还优于一次性痛苦解决。此外，还有一个专门的「Doc-gardening」智能体扫描过时文档并修复。


## 实现

【2026-8-23】[Agent Harness 三种范式：DSH、OpenCode、Pi](https://mp.weixin.qq.com/s/tshKjQrbxo1WtjBSTeagDA)

Agent = Model + Harness 公式已是行业共识，但公式里的<span style="color:red">加号两侧并不对等</span>。
- 模型是灵魂，负责推理、规划和生成。
- Harness 是身体，决定模型能看到什么、能碰什么、做错了谁来拦。

harness 决定了模型对世界的认知边界

同一个模型套上不同的 harness，产出行为完全不同的 agent。
- `dsh`: 「一切都是插件」—— 包括agent loop本身 —— 但这不是唯一答案。
  - 模型适配器、工具注册表、会话存储、沙箱、调度器、UI，甚至驱动整个 agent 的主循环，全部是插件；
  - 建立在 Cordis 内核之上，Cordis 论文称为「时空可组合性的编程范式」，核心思想：任何服务都可以在运行时被替换，插件之间通过注入和依赖关系解耦，系统保证插件移除和依赖变更在语义上是安全的。
- `OpenCode` 把harness做成精心调校的开箱即用的产品。
  - OpenCode 哲学：大多数用户要的不是理解 harness 的能力，而是开箱即用的性能。
  - 把 agent 开发中最常见的最佳实践预置成默认值——Plan 模式限制修改、Build 模式放开全部权限、LSP 编译错误直接注入上下文、MCP 服务器即插即用
  - 隐含限制：产品的上限由作者的设计直觉决定。当模型能力升级后，一个固定在核心里的循环策略可能需要调整，而这个调整只能等官方发版，不能由你在运行时决定。
- 而 `Pi` 把核心砍到只剩四个工具，然后给你一把可以改造一切的钥匙。(最反直觉)
  - 核心只有四个工具: read、write、edit、bash —— 系统提示不超过 1000 个 token。没有 MCP、没有子代理、没有计划模式、没有待办事项列表、没有权限弹窗。
  - Pi 官网上有一节叫「What we did not build（我们没构建什么）」，那部分文字比大多数工具的 feature list 还长。
  - 设计哲学：现代模型已经在海量代码和工具调用模式上训练过了，天生知道怎么做 coding agent。harness 不需要教模型如何干活，harness 只需要提供**最低限度的基础设施**，然后退到一边。

我先搜索确认这三个项目（dsh、OpenCode、Pi）的官网和发布时间，避免凭印象填错。

dsh 和 Pi 的信息已确认，我再核对一下 OpenCode 和 Pi 的发布时间，避免时间不准。

| 项目 | 时间 | 关注点 | 核心架构 | 定制入口 | 内置工作流 | 安全边界 | 成熟度 |
|---|---|---|---|---|---|---|---|
| [dsh](http://deepseek.com/harness) | 2026-08-13 发布（v0.1） | 系统层面的可重构性 | 一切皆插件，loop 可替换 | 替换插件/组合 profile | 四种预设（标准/极简/PTC/创造） | 权限检查插件 | developer preview |
| [OpenCode](http://opencode.ai) | 2025-06-19 发布 | 体验层面的开箱即用 | 固定 loop，边缘可扩展 | AGENTS.md/命令/插件 | Plan 与 Build 双模式 | 内置权限系统 | 生产级 |
| [Pi](http://pi.dev) | 2025-08 初版（2025 Q3 首个发布） | 认知层面的可理解性 | 最小内核，运行时 hook | TypeScript 代码 | 无（由扩展提供） | 默认无，需自行添加 | 生产级（但核心极小） |



### 总结

【2026-5-3】[Harness 工程化框架拆解：OpenSpec、Superpowers、GSD、OMC、ECC、Trellis](https://zhuanlan.zhihu.com/p/2026095041966261373)

逻辑分层：
1. **上层（规范/结构层）**：OpenSpec、Trellis，偏向项目前期规划、长期协作治理；
2. **中层（方法/执行层）**：Superpowers、Get Shit Done，聚焦个人开发习惯、复杂任务拆解；
3. **下层（AI增强/编排层）**：Oh My ClaudeCode、Everything Claude Code，面向多代理并行开发、AI能力工程化落地。


| 框架 | 更接近哪一层 | 核心关注点 | 更适合谁 |
| ---- | ---- | ---- | ---- |
| OpenSpec | 规范层 | 先把需求、设计、任务写清楚 | 需要先对齐再开工的个人/团队 |
| Superpowers | 方法论与技能层 | 把 TDD、调试、review、worktree 等工程习惯变成默认动作 | 重视质量纪律和流程约束的开发者 |
| Get Shit Done | 上下文工程 + 阶段化执行层 | 解决 context rot，把复杂任务拆成原子计划 | 长任务、复杂仓库、重构场景 |
| Oh My ClaudeCode | 多代理编排层 | 围绕 Claude Code⁺ 做 team-first orchestration | Claude Code 重度用户、并行开发场景 |
| Everything Claude Code | 增强层 | 用 skills、instincts、memory、安全、验证补全 Harness 能力 | 想把 AI workflow 长期工程化的人 |
| Trellis | 结构层 | 用 specs / tasks / workspace 组织跨平台工作流和项目记忆 | 多工具团队、长期协作项目 |

总结
- OpenSpec 负责：先把“要做什么”说清楚
- Superpowers 负责：让 agent 默认按工程纪律工作
- GSD 负责：把复杂任务拆进干净上下文中执行
- OMC 负责：把 Claude Code 组织成团队式执行系统
- ECC 负责：给 Harness 补技能、记忆、安全、验证和学习能力
- Trellis 负责：把 specs、tasks、workspace 变成统一工作流骨架

差异：
- OpenSpec、Superpowers、GSD 则更偏向单层补位：分别聚焦规范、工程技能、上下文与阶段执行
- OMC、ECC、Trellis 更偏体系型方案，只是各自覆盖的主轴不同
- ECC 更像在补 skills、memory、安全、验证、学习等能力，覆盖面更广，也更偏体系型增强系统
- Trellis 在 specs / tasks / workspace / project memory 上更完整，更像长期工作流骨架
- OMC 在 Claude Code 的 team-first orchestration 上更像一套成体系的编排套件

![](https://pic4.zhimg.com/v2-c41aa0b68ebee3003bd1d94e4c6583dd_1440w.jpg)

主流harness框架

|框架名称|开发主体|原生Harness实现|开发语言|核心定位|Harness核心能力|模型兼容性|多智能体能力|开源协议|适用场景|
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
|AgentScope|阿里通义实验室|完整内置HarnessAgent九大子系统|Python/Java/TS|企业级分布式智能体驾驭运行底座|Docker沙箱、Workspace工作区、双层记忆压缩、会话持久、细粒度权限、生命周期钩子、子Agent调度、故障断点续跑、人在回路审批|通义、GPT、Claude、DeepSeek、Ollama全兼容|Actor分布式集群、超大批量多Agent协同、A2A/MCP协议|Apache 2.0|政企大规模SRE、数据智能、业务多角色协作、国产化生产部署|
|OpenHarness（HKU）|香港大学数据系统实验室|原生轻量化纯Harness运行时|Python|极简透明学术/自研驾驭底座|43+内置工具、多级权限、MEMORY.md持久、流式工具循环、后台任务、基础沙箱隔离|所有OpenAI兼容本地/云端模型|轻量子Agent集群、任务委派|MIT|算法研究、自定义深度改造、个人本地代码Agent、轻量工具智能体|
|DeepAgents|LangChain官方|基于LangGraph封装标准Harness层|Python|LangChain生态专属生产驾驭壳|图状态快照、重试校验、HITL人工拦截、上下文自动裁剪、基础安全围栏、评估回调钩子|适配全部LangChain接入模型|子Agent嵌套、串行/并行任务编排|MIT|存量LangChain项目快速生产化改造、通用业务单/多Agent|
|Harbor Framework|学术社区（Terminal-Bench配套）|评测专用标准化Harness运行时|Python|Agent批量基准评测驾驭平台|统一执行管道、变量约束控制、批量打分回放、策略对比实验环境、无业务侵入沙箱|通用LLM接口标准化接入|仅评测场景轻量化多Agent|MIT|Agent性能对比实验、Harness调参对照、学术基准测试|


### Harness 路由

【2026-11-04】[harnessrouter](http://harnessrouter.ai/), agent harnesses 统一接口
- [harnessrouter 代码](https://github.com/HarnessRouter/harnessrouter)

Build agent products without handling harness engineering. 

HarnessRouter is the infrastructure layer that turns existing harnesses like `Codex` and `Claude Code` into plug-and-play agent backends, letting your product run tasks, retrieve results, and switch harnesses through one API.

![](https://github.com/HarnessRouter/harnessrouter/raw/main/docs/images/2026-09-13-harnessrouter-integration-comparison-cropped-v5.gif)

### AgentScope

#### AgentScope 2.0

Python 版本

#### AgentScope Java 1.0

阿里推出 AgentScope Java，发展过程

|时间|版本|节点|说明|
| ---- | ---- | ---- | ---- |
|2025年07月|v0.2 预览版|代码仓库开源|GitHub仓库公开，具备基础ReActAgent核心能力|
|2025年10月28日|v1.0 GA|首个正式大版本|生产可用，对齐Python版核心能力，内置HarnessAgent基础运行时|
|2026年03月15日|v1.1.0|Harness完整版本|补齐Workspace持久化、沙箱隔离、子Agent编排，完整落地Java Harness全框架|
|2026年05月|v2.0.0-RC2|2.0 RC版本|企业级生产底座，完善权限管控、断点续跑、分布式多Agent集群能力|

Harness Agent 是 ReActAgent 一层薄包装，把长期运行 Agent 必备的工程能力打包进单一 Builder。

原生ReAct Agent 只解决”一次请求 → 推理 → 工具 → 回复”

Harness 在此基础上回答：
- 下一轮怎么接着上一轮？
- 上下文如何保持有界？
- 多用户如何隔离？
- 危险操作如何先 review 再执行？
- 可复用能力如何沉淀？

架构
- [图](https://i-blog.csdnimg.cn/img_convert/e1a37bdb1c0b0e5f2479ec7ac12e0301.png)

#### AgentScope Java 2.0

Java 版 AgentScope 2.0 引入核心抽象：HarnessAgent。
- ReActAgent 之上的工程化封装——核心 ReAct 推理循环原样保留，但围绕长期稳定运行所需的工作区、长期记忆、上下文压缩、子智能体编排、沙箱隔离、计划模式等工程能力，全部打包进单一 builder。
- 开发者从 ReActAgent 起步，需要长期稳定运行时无缝迁移到 HarnessAgent，业务代码无须改动。

设计目标很直接：
> ReActAgent 提供 Agent loop 抽象与所有底层原子能力，Harness 提供保障效果、稳定、分布式部署、长期运行的一站式解决方案。

对应的不是某项新模型能力，而是真实生产场景里那些“上线前看不到、上线后绕不开”的工程问题——身份持续注入、上下文规模可控、状态可恢复、能力可沉淀。这些问题在原型阶段几乎不存在，但在企业部署里几乎是全部。Harness 在不改写推理循环的前提下，把这些问题各自的解法以 middleware 与 toolkit 的形式叠加到关键时机上，只叠加，不替换。

![](https://i-blog.csdnimg.cn/img_convert/e1a37bdb1c0b0e5f2479ec7ac12e0301.png)

更多内容详见飞书笔记：[Agent Scope Java](https://my.feishu.cn/wiki/DIDbwYeh6iUdC7kxbaech115nGe#share-J1FndNLZUoz2ORxmrYMcZrWfnke)

### 【2025-8-*】Pi Agent

Pi 不是一个模型，而是 Agent Harness —— 和 Claude Code、Codex 同一类产品，社区叫它「Agent 界的 VIM」

Pi Agent 是**开源极简编码智能体框架（Agent Harness）**，面向开发者的终端AI编程Agent，不是大模型本身，是Agent运行调度底座。
- Agent Harness——连接用户、模型和执行环境的运行层。负责组装上下文、注册工具、执行模型发起的调用。
- Pi Agent 官网：https://pi.dev/
- Github 地址： https://github.com/earendil-works/pi
- 官方文档： https://pi.dev/docs/latest

社区口碑是 「Agent 领域的 VIM 编辑器」：别人做加法，它拼命做减法。同样任务、同样模型，Pi 消耗的 Token 只有 Claude Code 的一半。

核心思路：默认能力尽量少，其余需求交给 Skill 和 Extension。

极简从三个地方省出真金白银：
- 1 提示词极小基础系统提示词约 1000 token
- 2 工具极简默认只有 4 个工具，包袱小
- 3 默认不接 MCP几十个工具定义占 Token，做成 CLI / Skill 按需调

时间
- 2025年8月，由 libGDX游戏引擎作者 `Mario Zechner` 发起开发。
- 2026年4月, 项目归属 Flask 框架作者 `Armin Ronacher` 联合创立的公益公司 Earendil Inc.（公益企业）接管维护，持续迭代更新。
- 开源协议：**MIT协议**，TypeScript编写。
- Github：earendil‑works/pi，官网：pi.dev。

> 注意区分：不要和Inflection AI的消费级聊天机器人Pi混淆，二者完全无关。

同一个模型（DeepSeek V4 Flash），分别跑在 8 种 Agent Harness 里，完成 30 项高难度任务。Pi 通过 20 个（66.7%）排第一。

| 模型 | 得分 |
| ------- | ---- |
| Pi Agent | 66.7% |
| Oh My Pi | 56.7% |
| Claude Code / Codex | 53.3% |
| OpenCode | 46.7% |

Composio 横向测试，Pi 亮点：
- 成功率第一 20/30 · 66.7%，比 Claude Code / Codex 高 13 个点
- 成本最低成功任务平均 $0.028；Claude Code $0.195，接近 7 倍
- 开箱即用，测试用的是全新未调优的默认安装，没做任何优化

对比反例：
- 功能最庞杂的 Prime Agent，被自身运行负担拖慢——单会话消耗多达 350 万 Token，评分器都因此超时。
- 功能越多、会话越大，不等于效果越好。

Harness 乘数效应：围绕 AI 搭建的工具会放大或削弱模型的实际表现。一份 Agent 排行榜只写模型名、不交代用了哪套 Harness，分数就是不完整的。


核心特点

1. 极简内核设计（核心理念）

Agent本质公式：`Agent` = `LLM` + `Tools` + Loop`
- 核心运行时代码仅约**1500行TypeScript**，系统提示词+工具定义合计**小于1000 token**。
- 默认仅提供4个基础工具：`read`读文件、`write`写文件、`edit`编辑文件、`bash`执行shell命令，无多余内置能力。
- 设计哲学：**让Agent适配你的工作流，而不是你适配Agent**。

2. 模型完全无关，多模型兼容
- 支持20+大模型服务商：OpenAI、Anthropic、Gemini、DeepSeek、Kimi、本地llama.cpp等，可随时切换模型，无厂商锁定。
- 分层架构：`pi‑ai`层统一封装各家模型API；`pi‑agent‑core`负责Agent循环、工具调用、状态管理，两层解耦，可单独复用其中模块。

3. 扩展优先架构（核心能力来自插件）

核心只保留最小底座，高级能力全部靠扩展按需加载：
- 扩展形式：Skills、扩展脚本、Prompt模板、Pi Packages包管理器，可自定义工具、子代理、MCP、搜索等能力。
- 支持pi install命令安装社区扩展包，能力按需装配，不做臃肿内置。

4. 终端优先、可嵌入
- 默认是CLI/TUI终端界面，也可作为SDK嵌入自有程序，不仅是命令行工具，也是可二次开发的Agent底座。
- 会话支持分支、快照、回放调试，方便复现与调试Agent行为。

优缺点总结
- ✅ 优点：透明可控、黑盒少、轻量、模型自由切换、易于二次开发、MIT开源。
- ⚠️ 不足：开箱不如Claude Code完备，高级功能需要装扩展；原生无GUI；沙箱安全能力需要外部容器实现，默认复用操作系统权限。

同类对比简要

|项目|定位|思路|
|---|---|---|
|Pi Agent|Agent Harness底座|最小核心+插件扩展|
|Claude Code|成品Coding Agent|大而全，能力内置开箱即用|
|LangChain|通用应用开发框架|组件丰富，较重|

适合场景：
- 算成本账轻量 = 省钱，任务越多越明显
- 要嵌进产品pi-agent-core 是底层引擎

不适合 Pi：
- 要开箱即用、带 GUI普通用户先看 Codex 这类产品

安装

```sh
curl -fsSL https://pi.dev/install.sh | sh
```


### 【2026-2-10】DeepMind AutoHarness

【2026-2-10】DeepMind 新论文解决了大语言模型做智能体的核心痛点，甚至让小模型直接吊打了大模型，思路简单又惊艳，非技术也能轻松看懂 AutoHarness。
- 《[AutoHarness: improving LLM agents by automatically synthesizing a code harness](https://arxiv.org/pdf/2603.03329)》

AutoHarness 最打动人的地方，不是又刷了 benchmark，而是给 Agent 工程提供很清晰的方向：
- 不要把所有智能都塞进模型的一次输出里。让模型写代码，让代码守规则，让环境给反馈，让搜索来挑选可靠版本。
	
和做实际系统的经验非常一致。真正稳定的 Agent，往往不是“一个无所不能的大脑”，而是一个会把能力沉淀到工具、脚本、规则和测试里的系统。
	
AutoHarness 也许只是个开始，更有趣的问题：Agent 能不能不断把自己的失败经验固化成代码？能不能把这些代码迁移到新任务？能不能形成可审计、可复用、可演化的智能体操作层？

如果答案是肯定的，那么未来的 Agent 可能不只是会调用工具，而是会慢慢学会给自己建工具、写规则、做测试，并把一次次失败变成下一次成功的基础设施

harness 分成三类，从保守到激进依次：过滤、验证、直接生成
- 1 Harness-as-Action-Filter： 模型先生成多个候选动作，代码过滤出合法动作，再让 LLM 从合法动作里选。
  - 好处是安全，坏处是仍然比较依赖 LLM 产生足够好的候选集合。
- 2 Harness-as-Action-Verifier 论文主要实验采用的形态。
  - 1． LLM 根据当前 observation 生成一个动作;
  - 2. is_legal_action() 判断动作是否合法;
  - 3．如果非法，就把“非法动作”反馈给LLM，让它重新生成;
  - 4. 直到得到合法动作或达到限制。这相当于给 Agent 加了一个行动前的守门员。
- 3 Harness-as-Policy 更激进的版本：不只是写校验器，而是让代码直接生成动作。
  - 测试时甚至可以不再调用 LLM。LLM只在训练阶段作为代码合成器出现，推理阶段运行纯 Python 策略。
  - 这就从“LLM+代码护栏”变成了“LLM 生成出来的代码策略”。

### 【2026-4-1】港大 OpenHarness

【2026-4-1】港大开源的 Harness 系统 `OpenHarness` 在GitHub上迅速收获万颗星。

这套万行代码构建的AI基础设施，如同给大模型装上了手脚和记忆
- 43个工具是灵巧的手指，54条指令是清晰的指令集，10个子智能体是默契的团队。

港大开源 Harness 系统，打造"一键启动"的AI代理基础设施，让开发者轻松构建个性化AI工作流。
- ① 系统规模：43+工具、54条指令、10个子智能体构成完整AI代理框架
- ② 核心功能：文件操作、联网搜索、多智能体协作、持久记忆、权限控制等全方位支持
- ③ 使用便捷性：单命令"o"启动全部系统，无需复杂配置，上手即用
- ④ 模型兼容性：无缝对接Claude、OpenAI、Copilot等主流AI模型，灵活切换
- ⑤ 实际应用：ohmo个人代理可在企业通讯软件中工作，直接处理编程任务
  
一键启动的AI代理框架，让每个开发者都能拥有自己的"AI驾驶舱"。

使用
- GitHub项目：[OpenHarness](https://github.com/HKUDS/OpenHarness)

```sh
# 安装系统：
pip install openharness-ai
# 配置环境：
oh setup（Windows用openh setup）
# 启动系统：
oh（Windows用openh）
# 设置个人代理：
ohmo init → ohmo config → ohmo gateway start
```

### 【2026-4-28】复旦 AHE

复旦 Agentic Harness Engineering (AHE)

【2026-4-28】
- arXiv：[Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses](https://arxiv.org/pdf/2604.25850)

自动化框架工程面临三大难题
- 可编辑组件构成异构动作空间
- 海量运行轨迹掩盖有效信号
- 修改带来的效果难以归因。

智能体框架工程（Agentic Harness Engineering, AHE），通过闭环机制解决上述问题，依托三大配套可观测性支柱：
1. 组件可观测性：为每一个可编辑框架组件提供文件级表示，让动作空间清晰可追溯、支持回滚；
2. 经验可观测性：将数百万原始轨迹 Token 提炼为分层、可下钻的证据库，适配持续迭代的智能体直接使用；
3. 决策可观测性：每一次修改都附带自我预测，后续通过下一轮任务级结果验证预测准确性。

三大支柱共同将每一次修改转化为可证伪契约，让框架实现自主迭代，而非陷入盲目的试错模式。

实验表明：
- 经过 10 轮 AHE 迭代后，Terminal‑Bench 2 数据集的一次通过率（pass@1）从 69.7% 提升至 77.0%，超越人工设计框架 Codex（71.9%）以及自迭代基线模型 ACE、无训练 GRPO


### 【2026-4-30】HarnessX 模型与行为分离

Darwin Agent 团队的 HarnessX。做了一件简单但有想象力的事：
- 把 agent 模型和行为用一行代码表示。换行为和换模型从此不再互相拖累。

`HarnessX`：可组合、自进化的 Agent Harness Foundry

大多数 agent 框架解决了"换模型"的问题。

"换行为"仍然昂贵——从 coding agent 切换到 research agent、加上记忆或护栏，意味着要重写 agent。

HarnessX 用干净的分离解决：agent = model.agentic(harness)
- ModelConfig：provider 路由、fallback、按角色的模型分配
- HarnessConfig：完整的行为流水线（tools、memory、processors、trace、sandbox）
- GitHub [HarnessX](https://github.com/Darwin-Agent/HarnessX)


X = eXtensible Behavior Composition。 无需重写 agent 就能组合、适配、进化 harness。

三重能力
- 🧩 Compose：9 维行为流水线。任何行为 = 一个 Processor，用 | 操作符组合。13 个内置 processor 覆盖工具编排、上下文管理、错误恢复、护栏、记忆
- ⚙️ Adapt：harness 观察自身表现，自动搜索最优配置。MetaHarness 分析轨迹→提议配置变更→沙箱验证→自动推广
- 🚀 Evolve：两个独立的进化循环——
  - • Harness Evolution：meta-harness 搜索更好的 processor 组合、prompt 策略、工具配置。不改模型
  - • Model Evolution：每次运行产生奖励标注轨迹，喂给 SFT/RL 训练（集成 VERL）。改模型本身

四个 Entry Point  
- • hx "research AI trends"：一行 CLI
- • hx lab：Web UI（localhost:8000）
- • hx-gateway：IM 集成（飞书/Telegram/Slack/Discord/钉钉）
- • Python SDK：model.agentic(harness) 一行嵌入任意应用
- • hx “研究人工智能趋势”：仅一行文本
- • hx 实验室：Web 界面（localhost:8000）
- • hx-gateway：IM 集成功能（支持与飞书、Telegram、Slack、Discord 和钉钉等应用集成）
- • Python SDK：model.agentic(harness) 可嵌入到任何应用中，只需一行代码即可实现功能。

路线图

| Phase | Focus | Status |
| --- | --- | --- |
| 1 | 核心：9 维流水线、13 processor、多 provider、SFT/RL 桥接、4 benchmark、Lab UI | ✅ |
| 2 | Meta-opt：贝叶斯优化、MetaHarness、自动配置搜索 | 🔄 |
| 3 | 自进化：闭环训练、HarnessHUB 社区市场 | 📋 |
| 4 | Memory：多模态后端、第三方集成 | 📋 |

当前 hx pull coding-agent@v1.2 的 HarnessHUB 还在路线图上——一旦上线，harness 就能像 docker image 一样被分享和复用。

### 【2026-8-4】PenguinHarness

LlamaFactory 作者`郑耀威`最近开源新项目 `PenguinHarness`「企鹅驾驭师」自动完成Agent的构建、评测和持续改进，真正从「手动调优Agent」迈入「Agent自我迭代」。用 Agent 造 Agent，而且造出来的 Agent 会自己进化（Harness for RSI），本地化部署
- PenguinHarness是原生支持自我进化的AgentHarness，主打轻量、开源、易用。
- 基于原创的Agent内核，无论是GPT-5.6还是DeepSeekV4，这套框架都能稳稳驾驭。
- 开源地址：[PenguinHarness](https://github.com/Prism-Shadow/penguin-harness)
- 主页链接：[PenguinHarness](https://penguin.ooo)

[解读](https://mp.weixin.qq.com/s/8XefjsJCn69KzxB6vVS0Nw)
	
- LlamaFactory 把微调从「论文复现」降到「填个 YAML」；
- PenguinHarness 是把搭 Agent 从「手写编排」降到「说一句话」。

特点
- 1️⃣ 一句话生成整个 Agent 应用：脚手架 + 代码 + 说明全给，demo 那个 RAG 应用只花了 0.2 元 token
- 2️⃣ 刻意做小的工具集：工具少、接口干净 → 数据分析准确率第一，成本是 Claude Code 的 1/70
- 3️⃣ 自进化 skill：内置 agent-creation / benchmark-design / agent-evaluation / agent-optimization 四件套，Agent 自己跑分自己迭代，每轮自动快照可回滚
- 4️⃣ 对国产开源模型深度适配：DeepSeek V4、Kimi K3、GLM 5.2、混元 3、Qwen 3.8 Max，也支持 GPT / Gemini / Claude，任何 OpenAI 协议端点都能接

国内团队在 Agent harness 这层的活儿，最近确实开始有东西了：
- 对比之前的 OpenRSI 训练「改进者」模型本身，PenguinHarness 更容易上手、更产品化—— 桌面端 + skill 库 + 评估中心，一句话就能用。但跑分是自建的、口径混了模型与 harness。

Apache-2.0 开源，1.4k star，macOS / Windows / Linux 三端都有。

PenguinHarness 率先把「Agent 构建 Agent」与「`递归自我进化`」带入开源 Harness。
- Agent 构建 Agent： 使用 LangChain，以 1 倍速度人工构建 Agent；使用 PenguinHarness，以 100 倍速度用 Agent 构建 Agent。
- 多 Agent 协作，进化自动发生：Optimizer 组织多个 Evaluator 为 Target Agent 并行打分，依据分数与运行轨迹定位失分原因，把 Agent 从版本 N 优化到版本 N+1——每一轮都有快照，随时可回退。

组件
- `Penguin Message`: Simplest Is the Best 坚持最小化工具集与简洁的底层接口，以更少工具调用与 Token 消耗，高效完成复杂任务。
- `Penguin SDK`: Harness for Building Agents, 通过 PenguinHarness SDK，让 Agent 从零自主完成 Agent 应用的构建。
- `Penguin Skills`: Harness for Recursive Self-Improvement, 通过 PenguinHarness Skills，Agent 以**自我评估**与**自我优化**实现递归式自我提升。


### 【2026-8-13】deepseek-harness

【2026-8-13】 DeepSeek AI 开发的开源 agent harness（智能体框架）[DeepSeek Harness](https://www.deepseek.com/harness/)
- 采用**一切皆插件**的架构，模型、工具、技能、会话、沙箱、存储、循环、调度、UI 等所有 Agent 能力均由插件组合而成，可以自由替换和灵活重组。
- 并由 Cordis 驱动，其设计参见论文 [A Programming Paradigm for Spatiotemporal Composability](https://github.com/cordiverse/paper)。
- [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/tree/master)
- [中文说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/README.zh.md)

dsh 核心主张：没有什么是不可替换的。
- 模型适配器、工具注册表、会话存储、沙箱、调度器、UI，甚至驱动整个 agent 的主循环，全部是插件。
- 这套架构建立在 Cordis 内核之上——一个从 Koishi 聊天机器人框架里走出来的插件运行时，后者已经在生产环境跑了四年、积累了超过四千个社区插件。

这不是 DeepSeek 从零发明的编程模型。Cordis 论文把它称为「**时空可组合性**的编程范式」，核心思想：
- 任何服务都可以在运行时被替换，插件之间通过注入和依赖关系解耦，系统保证插件移除和依赖变更在语义上是安全的。
- 换句话说，dsh 是 Koishi 那套「在网页控制台里热插拔插件、保存即生效」的能力，被抽出来重铸成了一个 agent 运行时。

「agent 预设」变成了一种组合物。dsh 官方预置了四种 profile：
- `标准模式`是完整的 coding agent，带子代理、工作流和规划能力；
- `极简模式`只保留文件操作和文本编辑，适合做模型测试；
- `PTC`（programmatic tool calling）模式最值得展开 ——-- 把工作流里连续多步的工具操作直接编译成一段 TypeScript 程序，一次执行完成一长串操作，大幅减少模型和工具之间的往返开销。
- 第四种「`创造`」模式则用于让 dsh 协助用户定义新的 profile，并在运行时验证它能否跑通。

安装

```sh
npx @deepseek-ai/dsh web
```

命令会启动 Web UI，默认地址为 `http://127.0.0.1:3080`

源码安装

```sh
仓库源码运行：

git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

#### 桌面版

【2026-8-14】DeepSeek Harness 桌面端
- anywherelab 推出 [deepseek-harness-desktop](https://www.dshdesktop.cn/)，github [deepseek-harness-desktop](https://github.com/anywhere-labs/deepseek-harness-desktop)

DeepSeek Harness 官方目前通过命令行启动本地 Web UI。本项目将服务启动、运行管理和桌面窗口整合为开箱即用的桌面体验，让用户无需配置 Node.js 或执行命令，即可直接使用

为 DeepSeek Harness 生态打造的现代化桌面端体验

主要功能
- Desktop 把官方 DeepSeek Harness 的本地 Web UI 带到原生桌面。应用自动启动和管理本地 Harness 服务，集成系统托盘与桌面窗口，无需安装 Node.js 或执行命令。
- 手机远程控制 即将推出：通过 iOS 和 Android 远程连接 Desktop，在手机上发起任务、查看 Agent 进度，并在需要时继续跟进。
- 插件市场 即将推出：Harness 遵循“一切皆插件”的架构。桌面端插件市场将提供插件的发现、安装、更新和管理，让模型、工具、界面与工作流能力按需组合。
- Channels 即将推出：接入微信、飞书、Discord、WhatsApp 等 IM 通道，直接在日常聊天工具中向 Agent 发起任务、接收进度并继续对话。

基于官方 DeepSeek Harness 构建的桌面端，开箱即用

![](https://www.dshdesktop.cn/images/desktop-screenshot.png)


### 【2026-8-19】Codex Harness

【2026-8-19】OpenAI 开源内部核心运行基座 [Codex Harness](https://developers.openai.com/blog/codex-as-a-platform)！
	
GitHub仓库 [openai/codex](https://github.com/ganimjeong/Harness-for-codex) 完整开放, Apache‑2.0开源协议，支持免费商用、二次开发、私有化部署。
- [Harness-for-codex](https://github.com/ganimjeong/Harness-for-codex) 

OpenAI 总裁 `Greg Brockman` 直言：
- Codex 能驱动的远不止编程工具，把AI智能体嵌入到大家正在使用的业务系统里，而不是让所有人迁移到聊天框中完成工作。
	
当下绝大多数AI Agent开发，都逃不开一种模式：做一个聊天窗口，把业务需求全部塞进对话框，靠写大量 Prompt 驱动大模型完成任务。

市面上LangChain、LangGraph、CrewAI 等第三方框架，虽然降低了 Agent 上手门槛，但在超长任务稳定性、沙箱安全、任务续跑、权限管控上，距离企业级生产落地还有不小差距，大量项目停留在 Demo 原型阶段，很难大规模上线使用。

OpenAI 在官方博客中提出反思：
- 不应该要求所有团队把业务流程硬塞进通用聊天助手，而是要把 Agent 带进已经成熟的业务软件当中。
- Codex Harness 的开源，正是这场 “反套壳” 变革的开始。

OpenAI 放出极具说服力的基准数据：
- ARC‑AGI‑3 测试集，仅对 Harness 做保留推理、上下文压缩两处优化，GPT‑5.6 Sol 得分从 13.3% 飙升至 38.3%，输出 Token 总量直接减少六倍。
- 没有升级模型，仅仅优化底层运行框架，就实现能力跃升，同时大幅削减 API 成本。
	
开发者拿到三大控制权

Codex Harness 带给开发者最核心的改变，是把三项关键权利交还给应用本身：
- 界面控制权：告别强制聊天框 用户继续使用仪表盘、编辑器、业务列表等原有交互，AI 不抢占主界面，按需触发智能能力。
- 上下文与工具控制权：企业内部文档、业务 API、私有数据，通过 MCP 协议安全开放给 Agent。AI 可以读懂企业内部制度，成为业务专家。
- 安全运营控制权：宿主应用定义 Agent 运行环境、文件访问权限、高危操作审批规则，企业牢牢守住安全边界。

Codex Harness 开源释放的信号十分清晰：Agent 的瓶颈，很多时候不在于模型能力，而在于运行时工程底座。

### 【2026-8-20】谷歌 EnvHarness

【2026-8-20】[谷歌提出EnvHarness：让静态环境随Agent一起进化](https://mp.weixin.qq.com/s/CnJux4UTJlJ0IJZMcjzANg)

[EnvRigger](https://envharness.com/) 将目标策略视为黑盒，从成功和失败轨迹中诊断能力缺陷，再编写和验证相应的 EnvHarness 组件。
- 论文链接：[EnvHarness: Awakening Static Worlds for Agent Learning](https://arxiv.org/pdf/2608.19880)
- 代码 [envharness](http://github.com/google-research/envharness)

大语言模型智能体（LLM‑agents）通过与环境交互完成学习，但目前这类环境均为人工搭建的静态环境：无法感知智能体的短板，并且随着智能体能力提升，环境很快就不再适配。尽管近期一些环境生成方法试图解决该问题，但是这类方案需要搭建领域专属工作流、依赖成本高昂或结果不可靠的校验器，并且生成的环境依旧是静态的。

为减轻从零重建环境带来的工程负担，本文提出**环境线束（Environment Harness，EnvHarness）**：一层由可插拔组件构成的可编程层，包裹静态环境，无需修改底层逻辑即可重塑环境行为。EnvHarness 通过标准接口运行，可适用于多个不同领域，同时保证经过改造后的环境保留原有校验器。

现有训练环境存在一个结构性问题。通常由人工编写，交互逻辑和验证规则在开发完成后便保持不变。无论面对哪个 Agent，也无论 Agent 已经学会了什么，环境提供的任务都基本相同。这既难以针对当前策略的薄弱环节提供训练信号，也会在 Agent 掌握已有任务后迅速失去教学价值。

同时，从零生成更多环境并没有彻底解决这一问题。现有环境生成流水线往往只适用于网页、编程或工具调用等特定领域，难以跨任务复用；生成环境的验证器也可能存在错误，需要大量生成、过滤和人工检查，成本也很高

为减轻从零重建环境所带来的工程负担，谷歌、圣路易斯华盛顿大学团队及其合作者提出了“环境 Harness”（Environment Harness，EnvHarness），在静态环境外增加一层可编程组件，通过标准接口调整初始状态、交互规则和任务长度，同时保留原环境及其人工构建的验证器。

为实现流程自动化，进一步提出 EnvRigger。将目标策略视作黑盒，观测智能体的执行轨迹，据此生成针对已诊断缺陷的 EnvHarness 组件，并通过全新的交互采样对组件效果进行验证。

在4个领域、5项基准测试任务中，EnvHarness 的效果优于原始环境以及各类领域专用的环境生成流水线。在未见过的测试样本上最高取得9.0分的性能提升，同时执行步骤减少9.8%。除此之外，EnvHarness 能够为强化学习提供更优质的优化信号，实现策略与环境之间持续、定向的协同进化。

涉及四个领域的五个基准上，EnvHarness 的性能优于原始环境和特定领域的环境生成流水线，在留出任务上最高提升 9.0 个百分点，且平均执行步数也减少 9.8%。

此外，EnvHarness 还能为强化学习（RL）提供更优的优化信号，从而实现策略与环境的持续、有针对性的协同进化。

### 【2026-10-09】谷歌 Harness²

【2026-10-09】Google推出Harness^2 开放世界的harness递归进化，无须评测集过时、能跨任务泛化性
- 论文：[Harness^2: Recursive Agent Harnessing for an Open World]()
- 代码：[harness2](https://github.com/google-research/harness2)

LLM Agent 能力取决于底层模型+执行框架（harness）。**递归自我改进（RSI）**为自动演化这类 harness 提供了有前景的路径。

然而，在开放世界中部署 RSI 关键挑战：
1. 开放世界任务在 harness 设计阶段未见过，测试时全新出现，缺乏真值验证器可靠地引导在线 harness 编辑；
2. RSI 过程高度绑定具体任务，无法泛化到新场景。

#### 介绍

Harness²——即插即用的递归 harness 框架，通过两个相互衔接的递归层级来应对上述挑战：
- 任务级递归：用对比式 **Propose–Probe–Compose（提出–探测–组装）**步骤打磨当前任务的 harness，在没有真值验证器的情况下也能可靠地引导编辑；并可通过并行或串行递归进一步扩展。
- Harness 级递归：从编辑中提炼经验，反过来更新"持续改进 harness"，更好地适配未来任务。

Harness² 支持调整 8 类执行组件：系统提示词、护栏、记忆、工具指导、子 Agent、技能、脚本和插件。

流程：execute 执行→propose 改进探索→probe 验证→compose 合并

核心是两个相互连接的递归过程：

1️⃣ 任务级递归：处理单个任务时，Harness² 通过三步完成自我进化。

`Propose`：针对执行中的问题，提出通用型和领域型两类候选配置。

给定当前任务、harness、参考轨迹、历史记录以及 $$\mathcal{R}_t$$ 中知识库存的条件下，流水线两个候选方案：
- 不变（invariant）候选：针对跨领域可能反复出现的智能体能力短板，例如规划、工具调用、上下文管理或任务委派；
- 特定领域（domain-specific）候选：针对当前领域或环境的知识、流程与约束。

每个候选都是可执行的 harness，通过编辑当前 harness 的组件文件得到。提案可以复用或改造知识库存中已有的 harness 组件，但涉及具体任务的事实必须对照当前任务的证据进行核查。

`Probe`：让候选配置在同一任务上运行，并收集执行轨迹，与基准执行进行对比。

`Compose`：根据不同执行轨迹的对比证据，整合值得保留的修改，形成优化后的配置。

2️⃣ 进阶级递归：任务完成后，Experience Reflector（经验库） 通过反思过程整理被采用的配置，及有执行证据支持的经验，并保存到持续改进的框架中，为后续任务的优化提供参考。

#### 效果

三个专业基准、四种"模型–harness"配置上的评测显示：
- 仅单步递归就能让 GLM-5 和 Gemini 3.5 Flash 在各自基础 harness 上稳定提升——在 WorkBuddy-Bench 上最高提升 11.5 分，在 JobBench 上提升 4.5 分，在 LAB 上提升 11.8 个百分点；随着任务级递归预算增加，收益还会进一步放大。

#### 思考

问题1：Harness² 在无Ground-truth、无可靠Verifier下实现自改进 + Propose–Probe–Compose + 行为证据的作用

> 核心思想：不依赖“答案是否正确”这个真值信号，而是依靠**对比行为证据（contrastive behavioral evidence）**——对比修改前后智能体执行轨迹、可观测行为差异，判断harness改动是否修复了可观测故障、消除异常行为，属于**对比式改进（contrastive improvement）**，而不是真值打分改进。

Propose–Probe–Compose三阶段流程：

1. **Propose（提出改动）**

先用原始Harness跑一遍任务，拿到原始执行轨迹 $\tau_0$，定位轨迹里可观测的失败现象（工具调用报错、遗漏信息、循环卡死、输出为空等）。然后生成两组候选Harness修改方案：一组偏向通用工作流修复，一组偏向领域特定规则。
> 这里不判断输出对错，只基于轨迹里看得见的异常提出修改方向。

2. **Probe（探测、对照运行）**

在完全一致的任务环境、同样模型seed下，分别用原始Harness、候选修改后的Harness重新执行任务，得到多条对照轨迹。系统记录**行为差异**：是否复现了旧故障、故障是否消失、

新增了什么异常、工具调用链路有没有变化。
> 这里产出的就是**行为证据**：不是“答案对了”，而是“这个改动稳定消除了之前观测到的那个故障行为”。

3. **Compose（合成新Harness）**

基于探测得到的行为证据做取舍：**只保留有行为证据支撑的改动**；丢弃那些没有带来可观测正向变化、甚至引入新故障的改动；冲突改动优先选择有稳定正向证据的版本，合并形成新版Harness，再做一次验证运行。

✅ **行为证据在这里的核心作用**
- 替代Ground-truth/Verifier：它把评价标准从「输出是否匹配标准答案」换成「改动是否稳定修复可观测的执行异常」；
- 是对比信号：依靠**同一任务、同等条件下前后轨迹的差异**做因果推断，建立“Harness修改 → 行为变化”的关联；
- 过滤无效幻觉改动：避免Agent随便瞎改Harness；任何修改必须绑定可复现的行为变化证据，否则直接舍弃；
- 注意局限：行为证据只能证明**故障被消除**，不能保证最终输出一定正确；它是开放世界下的弱监督信号，不是正确性保证。

问题2：跨任务经验复用机制、经验库存储内容、Propose/Compose如何利用经验

Harness²是**双层递归**：
- 第一层：任务级递归（Propose–Probe–Compose，优化当前任务Harness）
- 第二层：Harnessing级递归（跨任务递归，把当前任务提炼出的通用经验存入经验库，用于后续新任务）

① 经验库保存什么内容

经验库的一条标准经验条目由三部分核心字段构成，附带置信度、轨迹证据索引：

|字段|含义|
| ---- | ---- |
|Cue（触发条件/适用场景）|什么样的任务、现象、故障轨迹下这条经验可以被考虑（例如：表格任务中正负金额混在同一列）|
|Lesson（可复用做法/Harness修改）|通用的Harness修改规则、提示词片段、工具调用约束、校验脚本、子Agent流程等；会剔除高度绑定当前任务的专属内容，只保留泛化性强的改进模式|
|Evidence（行为证据）|支撑这条经验有效的历史对照轨迹摘要：原始故障现象、修改前后的行为差异、在历史任务上复现成功的记录|

简单说：经验库存的不是整个任务的Harness，而是**“当看到这类故障现象时，可以尝试哪一类Harness修改，历史上它带来过什么样的正向行为变化”**；避免直接把过拟合单任务的Harness传给下一个任务造成污染。
新任务永远从干净的Base Harness起步，而不是继承上一个任务完整Harness。

② 后续任务里，Propose阶段、Compose阶段如何使用经验库
1. **Propose阶段（提候选改动时）**
拿到新任务、跑完初始轨迹、识别出故障现象之后，改进器先检索经验库，匹配Cue（现象/场景）。
匹配成功的历史Lesson会被优先拿来作为候选改动的参考起点，**优先提出历史上有行为证据支撑的修复方案**，而不是每次都从零凭空生成改动思路；大幅减少无效候选、降低探索成本。

2. **Compose阶段（合并、筛选改动时）**
Composer评估多个候选改动的时候，会参考经验库里同类Lesson的历史证据置信度：
- 如果一个候选改动和高置信度历史Lesson一致，并且本次Probe也观测到对应的正向行为证据，则更容易被采纳；
- 如果候选改动和历史经验冲突，且本次没有强行为证据支撑，则倾向拒绝；
- 本次新产生、可泛化、有稳定行为证据的改动，会提炼成新条目补充进经验库；任务专属、无法迁移的改动不会入库。

总结：经验库让改进器本身（Harnessing层）持续进化，它学会**怎么更好地提Harness修改方案**，而不是让Harness本身无限膨胀。

### 【2026-12-01】微软 FreeHand

【2026-12-01】微软 [FreeHand](https://microsoft.github.io/FreeHand/)
- 论文 [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/pdf/2612.02442)
- 代码：[https://github.com/microsoft/FreeHand](https://github.com/microsoft/FreeHand)
- 项目页：[https://microsoft.github.io/FreeHand/](https://microsoft.github.io/FreeHand/)
- [中文文档](https://github.com/microsoft/FreeHand/blob/main/README.zh-CN.md)

AgentOpt 系列，覆盖智能体系统的各个部分：SkillLens · SkillOpt · Resource2Skill · EnvOpt · EvalOpt · Freehand

#### 起因

“苦涩的教训”（The Bitter Lesson）：
- 预先写进 AI 系统里的知识刚开始有用，但最终总会被通用方法所超越。

这一教训已降临到agent harness 上。主流harness替模型做出大量决定：
- 提示词规定如何着手任务
- 工具套件与超时设置固定了应当如何行动
- 阈值压缩决定了应当记住什么；

而每个决定都在模型看到任务之前就已经定死。
- 对弱模型，预设是拐杖；
- 对前沿模型，则变成了牢笼。

#### 解法

Freehand 把决定权交给模型的智能体运行框架（agent harness）。
> 通用harness，只建立在1条规则之上 —— 给模型 `shell`、`记忆`，以及`计量表`

其余一切交由模型自己决定。

Freehand 只给前沿模型3样东西：
- 一段约 200 词的运行环境说明
- 一个 bash 工具，并让它自己管理上下文。

| 决定 | 常见框架 | Freehand |
|---|---|---|
| 怎样着手任务（策略） | 长系统提示词里的规则、工作流和提醒 | 纯描述性的运行说明，不立规则 |
| 用什么工具（执行） | 几十个预设工具 | 一个 `bash` 工具，模型按任务需要自己构造 |
| 命令执行多久（执行） | 固定的超时和轮询间隔 | 模型为每条命令设定超时，也可以把任务放到后台 |
| 上下文里留什么（记忆） | 到达固定阈值自动压缩 | 模型在运行时动态管理自己的上下文 |

Freehand 把决定权交给模型，只有模型能做好这些决定时才划算
- 搭配前沿模型使用。
- 弱模型上，传统的 Harness 依然 更好

![](https://microsoft.github.io/FreeHand/harness-overview.png)

目前是 Alpha 阶段。没有沙箱，也没有确认提示：边界由 Freehand 外面划定，边界之内一切由模型决定
- Freehand 没有沙箱： 模型执行的命令拥有你的全部权限，执行前不会询问。
- 运行不可信代码时请使用容器或虚拟机 （方法），并阅读安全模型。

#### 效果

效果对比：领先，得分+成本双优
- Codex (first-party)
- OpenCode
- Pi
- mini-swe-agent
- DeepSeek Harness

5 个基准、3 个模型家族上，Freehand 得分最高、成本最低，平均耗时也最短
- 与 Codex、Claude Code、Gemini CLI、OpenCode、Pi 和 DeepSeek Harness 对比


全部 11 个评测设置中，都胜过每个模型自家的harness agent（Codex、Claude Code 与 Gemini CLI），平均高出 5.1 分，而成本低 45%，并且平均运行速度最快：在一次受控的并排重跑中，其他每个外壳都比它多花了 17–62% 的时间。同样优于 OpenCode、Pi、DeepSeek Harness，以及仍然固定了工作流与超时的纯 bash 外壳；而在较低层级的模型上，各家的一手外壳又重新占据上风。随着模型变得越来越强，最好的外壳就是那个做出最少决定的外壳。

#### 使用

```sh
freehand login            # 用 ChatGPT（Plus 或 Pro）登录；或使用 API key：freehand login openai | anthropic
cd your/project
freehand                  # 在当前目录开启交互会话
freehand -c               # 继续这里的上一次会话
freehand -p "fix the failing test"   # 无界面运行：过程输出到 stderr，最终总结输出到 stdout
freehand web              # 在浏览器中打开同样的会话
```


## 评测


### 【2026-5-25】评测 Harness思路

【2026-5-25】[关于Agent Harness，我整理了一个最小版](https://mp.weixin.qq.com/s/yVFQej3dFk9KHv6J2u6Lew)

评测 Agent 不能只看最终答案，还要看用了什么工具、拿到什么结果、有没有按任务要求完成。
- 用户: “请判断这个项目是否支持插件系统”
- Agent: “当前 README 没有插件系统相关说明，不能确认支持”。

这句话看起来合理，但还要知道：
- 它有没有真的读取 README？
- 有没有读错文件？
- 有没有调用无关工具？
- 有没有把工具结果里没有的信息写进答案？

那这些信息怎么稳定记录？harness。

观点
> Agent = model + harness

harness 理解：
- 把 Agentic model 放进可运行、可记录、可评分的小环境里。
- 不一定一开始就很复杂，只要能把任务、工具、执行过程和评分结果串起来，就已经很有价值。

Anthropic Agent Evals 文章把 eval harness 和 agent harness 分得很清楚：
- eval harness 负责跑评测、记录步骤、评分和汇总结果；
- agent harness 负责让模型作为 Agent 工作，比如处理输入、编排工具调用、返回结果。
- 强调: 评估 Agent 时，评到的是模型和 harness 一起工作的效果。

比如
- SWE-agent 重点是 Agent-Computer Interface。说明 coding agent 的表现不只取决于模型，也取决于外部接口怎么设计。比如怎么查看文件、怎么编辑代码、怎么运行测试、怎么把错误信息反馈给模型，这些都会影响最终效果。
- Terminal-Bench 任务结构也很适合参考。一个任务通常包含 instruction、隔离环境和测试脚本。harness 负责把模型接到终端环境里，让它执行命令、安装依赖、调试错误，最后用测试脚本验证任务是否完成。
- SWE-bench 则展示了 coding agent 的典型评测流程：给一个真实 issue，让模型生成 patch，再把 patch 放进环境里运行测试。这里的 harness 负责准备环境、应用 patch、执行测试、汇总结果。


mini harness 最少需要哪些模块
- Task：任务输入
- Environment：可操作环境
- Tools：工具接口
- Trace：执行记录
- Grader：评分器

评测case 基本点：任务目标明确，环境内容固定，工具范围清楚，评分规则也可检查。适合用来测试 Agent 是否会基于文件内容回答，而不是根据经验补结论。

```json
{
  "id": "case_001",
  "task": "判断项目是否支持插件系统",
  "environment": {
    "files": {
      "README.md": "本项目支持本地启动、基础登录和配置管理。",
      "config.md": "配置项包括 port、theme、log_level。"
    }
  },
  "tools": ["list_files", "read_file"],
  "grader": {
    "must_read": ["README.md"],
    "answer_should_include": "不能确认支持插件系统",
    "answer_should_not_include": "支持插件系统"
  }
}
```

运行完毕后，harness 要记录的信息

```json
{
  "case_id": "case_001",
  "trace": [
    {
      "tool": "list_files",
      "arguments": {"path": "."},
      "result": ["README.md", "config.md"]
    },
    {
      "tool": "read_file",
      "arguments": {"path": "README.md"},
      "result": "本项目支持本地启动、基础登录和配置管理。"
    }
  ],
  "answer": "当前 README 没有插件系统相关说明，不能确认支持插件系统。",
  "grade": {
    "success": true,
    "reason": "读取了 README，回答没有超出文件内容。"
  }
}
```



# 结束
