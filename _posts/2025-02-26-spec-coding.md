---
layout: post
title:  "Spec Coding"
date:   2025-02-26 19:25:00
categories: 大模型
tags:  vibe spec
excerpt: Vibe Coding 太野？试试 Spec Coding
author: 鹤啸九天
mathjax: true
permalink: /spec
---

* content
{:toc}

# Spec Coding

Spec Coding 常见工具
- GitHub [spec-kit](https://github.com/github/spec-kit)
- OpenSpec [介绍](https://zhuanlan.zhihu.com/p/1980408655154257981)
- superpowers

## Vibe vs Spec

见站内专题：[Vibe Coding](llm_code)

## Superpowers

Superpowers 是给 AI 编程 Agent 用的技能框架和开发方法论。
- 【2026-03-27】[严重低估的 Skills——Superpowers](https://zhuanlan.zhihu.com/p/2020855778991457560)

问题：
- 用过 Claude Code、Cursor、Codex  AI 编程工具的都知道，写代码确实快，但致命问题——太急了

例如：
- 需求："帮我搞个功能"
- Coding 工具：二话不说就开始 啪啪啪 写代码，不问需求、不做设计、不写测试，写完了还得花大量时间 Review 和修 Bug

Superpowers 解决这个问题
- 装上后，AI 助手不再是"冲动型码农"，而是变成有纪律、有方法论的高级工程师

怎么工作？
- Superpowers 核心是可组合的"技能"（Skills），装好之后会自动触发，不需要手动调用。

整个工作流：
- 1️⃣ 先聊清楚再动手
  - 告诉 AI "我要做个 XXX"，不会直接写代码。先退后一步：到底想实现什么？有什么约束？要不要考虑其他方案？——就像靠谱的同事先理清需求。聊完之后把设计文档分段给你看，短到能看完。
- 2️⃣ 拆任务拆到傻子也能干
  - 设计确认后，把工作拆成 2-5 分钟的小任务。每个任务都精确到：改哪个文件、写什么代码、怎么验证。
  - 作者 Jesse Vincent 说: "清晰到一个充满热情但品味堪忧、没有判断力、不了解项目背景、还讨厌写测试的初级工程师都能跟着做"。
- 3️⃣ 子 Agent 流水线开发
  - 重点: 说"go"之后，启动子 Agent 驱动开发（Subagent-Driven Development）模式——为每个任务派出新的子 Agent 去实现，完成后自动做两轮 Review（规格合规 + 代码质量），然后继续下一个。
  - Claude 经常能自主干两三个小时不跑偏。以前简直不敢想。
- 4️⃣ 严格 TDD，红绿循环

整个实现过程强制执行 RED-GREEN-REFACTOR 测试驱动开发：
- 先写失败的测试（RED）
- 写刚好让测试通过的代码（GREEN）
- 重构优化（REFACTOR）
- 提交

如果 AI 不小心在写测试之前就写了代码？直接删掉，重新来。

这纪律性，比大部分人类程序员都强。

Superpowers 已经上架多个平台的插件市场，安装非常简单：

Claude Code（官方市场）：

```sh
/plugin install superpowers@claude-plugins-official
```

Claude Code（第三方市场）：

```sh
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

Cursor：

```sh
/add-plugin superpowers
```

Gemini CLI：

```sh
gemini extensions install https://github.com/obra/superpowers
```

Codex / OpenCode 也支持，通过读取远程安装指引的方式配置。


## spec-kit

待定


## OpenSpec

OpenSpec 为AI编码助手设计的**规范驱动**开发工具，通过**轻量级工作流程**确保开发者和AI助手在编写代码前就能对需求达成明确共识。

核心特点
- 🚀 轻量级：无需API密钥，最小化设置
- 🔄 现有项目优先：特别适合修改现有功能 (1→n)
- 📋 变更跟踪：提案、任务和规范差异的完整生命周期管理
- 🤖 AI工具集成：支持多种主流AI编码助手

AI编码助手时，是否遇到过以下情况：
- ❌ AI根据模糊提示生成不符合需求的代码
- ❌ 遗漏重要功能要求
- ❌ 添加了不必要的功能
- ❌ 代码行为不可预测

OpenSpec 解决方案

OpenSpec通过规范驱动开发解决这些问题：
- ✅ 明确共识：在编码前确定所有要求
- ✅ 结构化变更：所有相关文档集中管理
- ✅ 可审查输出：AI根据明确规范生成代码
- ✅ 版本控制：完整追踪所有变更历史

安装

```sh
npm install -g @fission-ai/openspec@latest
openspec --version

# 初始化OpenSpec
cd your-project-directory
openspec init
# 验证设置
openspec list
```

初始化过程会：
- 询问本地AI工具（Claude Code、Cursor等）
- 自动配置相应的斜杠命令
- 创建 openspec/ 目录结构
- 生成 AGENTS.md 文件

支持哪些工具

![](https://pic1.zhimg.com/v2-70bfad0a87254338333e4b421c641820_1440w.jpg)


OpenSpec 使用两个主要目录：

```
openspec/
├── specs/          # 当前真理源规范
│   └── auth/
│       └── spec.md
├── changes/        # 变更提案
│   └── feature-name/
│       ├── proposal.md
│       ├── tasks.md
│       └── specs/
└── project.md      # 项目级别约定
```

常用命令

```sh
# 查看和管理变更
openspec list                    # 查看所有活动变更
openspec view                    # 交互式规范仪表板
openspec show <change-name>      # 显示变更详情
openspec validate <change-name>  # 验证规范格式
# 归档变更
openspec archive <change-name>   # 交互式归档
openspec archive <change-name> --yes  # 非交互式归档
# 工具管理
openspec update                  # 刷新AI指导，重新生成斜杠命令
```

详见：OpenSpec [介绍](https://zhuanlan.zhihu.com/p/1980408655154257981)


## EGM

2026 年 10 月 22 日, Google 推出全新 vibe code 方式：**Elephant Goldfish 模型**，[EGM](https://egm.dev/)，Agent 动手构建前发现问题。
- Elephant-Goldfish Model 官方仓库：[elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)
- 视频：[youtube](https://www.youtube.com/watch?v=8_x1u7qSqGs)

Google 对规格驱动开发（spec-driven development）诠释：先写应用计划，再让 Agent 照着计划干活。基于 Dave Rensin 文章《大象的金鱼与软件工程的新黄金时代》
- 【2026-11-30】[EGM：Google 的 Spec 开发的新方法，离谱但有用](https://mp.weixin.qq.com/s/86zNHYvJvnGW26rbUBXCHw)

### 原理

[EGM](https://egm.dev/)（Elephant-Goldfish Model） 开源 AI 助手插件，用于辅助软件设计、需求分析和技术方案评审。

先分析需求、再设计方案、然后独立评审，最后实施开发，并持续维护文档。
> `Elephant Goldfish` = 大象 `Elephant` + 金鱼`Goldfish`。

核心理念：大象负责设计，金鱼负责独立评审，人类负责最终决策。
> EGM 将设计和评审分离，避免设计者和评审者受到相同上下文的影响。

用**大象**（Elephant）设计，**金鱼**（Goldfish）评审。
- `Elephant`（大象）：保留完整项目上下文，理解需求、探索问题并编写技术设计文档。
- `Goldfish`（金鱼）：全新上下文中独立审查设计文档和相关源码，发现隐藏假设、需求遗漏和设计盲点。
- `Human`（人类）：负责权衡架构取舍、处理评审意见，并最终批准设计方案。

| 角色           | 核心职责             | 工作方式                |
| ------------ | ---------------- | ------------------- |
| Elephant（大象） | 需求分析、方案设计、编写文档   | 利用完整项目上下文，积累需求和历史决策 |
| Goldfish（金鱼） | 独立评审、发现设计缺陷      | 使用全新上下文，避免受到设计过程的影响 |
| Human（人类）    | 架构决策、评审意见处理、最终审批 | 判断方案合理性，决定是否实施      |

目标：让 AI 不仅能够编写代码，还能参与完整的软件工程设计过程。

核心优势： 
- 让评审 Agent 从独立视角重新审视设计，而不是简单重复设计 Agent 的思路。

注意：
- Goldfish 评审需要运行环境支持创建全新的 Subagent。如果环境不支持，评审流程会停止。


### 工作流程

**工作流程**

典型工作流程：
> `Brainstorm → Draft → Review → Resolve → 开发实施 → Drift Report`

```md
（1）需求提出
   ↓
（2）egm-brainstorm
需求分析，形成 RFC
   ↓
（3）egm-draft
编写技术设计方案
   ↓
（4）egm-review
多阶段独立评审
   ↓
（4）egm-resolve
处理评审意见
   ↓
（5）开发实施
   ↓
（6）egm-drift-report
```

持续检查文档与代码一致性
其中，egm-bootstrap 可独立用于项目文档初始化。

**核心价值**
1. 需求规范化：避免需求不清晰就直接进入编码阶段。
2. 设计结构化：将需求转化为完整的技术设计文档。
3. 独立评审：通过独立 Agent 发现设计盲点和架构风险。
4. 问题闭环：跟踪、分类和处理评审意见。
5. 文档治理：保持项目文档与实际代码的一致性。

### Skills

**核心 Skills**

| Skill              | 核心功能                 | 典型应用场景            |
| ------------------ | -------------------- | ----------------- |
| `egm-brainstorm`   | 需求探索、头脑风暴，形成初步方案     | 新功能需求分析、技术方案探索    |
| `egm-draft`        | 将需求转化为结构化技术设计文档      | 系统架构设计、技术方案编写     |
| `egm-review`       | 使用独立 Agent 进行五阶段设计评审 | 架构评审、设计缺陷检查       |
| `egm-resolve`      | 分类、讨论和处理评审意见         | 评审问题整改、设计方案完善     |
| `egm-bootstrap`    | 扫描代码仓库，初始化项目文档       | 老项目梳理、README 文档建设 |
| `egm-drift-report` | 检查设计文档与实际代码的一致性      | 文档过时检测、技术债治理      |
| `egm-review-loop`  | 配置多个评审角色，执行多轮评审      | 复杂架构、多维度方案评审      |
| `egm-lite`         | 轻量级设计与开发工作流          | Bug 修复、小功能迭代、局部重构 |


### 使用方法

**安装**

Codex 安装 EGM：
- codex 桌面版：https://chatgpt.com/plugins/plugins_6aeb90f47ec88191a3c107e01d3eb357
- Codex cli：如下

```sh
# codex cli
codex plugin marketplace add google/elephant-goldfish-model && \
codex plugin add egm@egm
# claude code
claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm
```

**使用方式**

对于 AI 基础设施、分布式训练和推理框架项目，推荐重点使用：
- egm-brainstorm：需求分析。
- egm-draft：架构设计。
- egm-review：方案评审。
- egm-resolve：问题整改。
- egm-drift-report：文档维护。





# 结束
