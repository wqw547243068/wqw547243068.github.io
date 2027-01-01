---
layout: post
title:  大模型知识库构建
date:   2026-04-02 19:10:00
categories: 大模型
tags: 知识库 知识图谱 rag ak47 本体
excerpt: 大模型如何构建个人知识库？
mathjax: true
permalink: /llm_kgbase
---

* content
{:toc}

# 大模型知识库

## RAG 问题

传统 RAG 本质是“临时查资料”工具：
- 要么依赖**关键词匹配**，容易漏掉真正语义相关的内容；
- 要么只靠**向量相似度**，又常常抓不住精准的规则和关键字段。

况且，只是把零散的文本片段临时拼进上下文，既没有形成**结构化**的知识沉淀，也没有留下**可追溯**的证据链。

Agent 每次都像“临时翻书”，而不是真正把知识“记住”。

再加上向量检索本身的不稳定、上下文窗口的硬性限制、历史信息无法长期累积。

Agent用得越久，反而越乱，始终停留在“一次性工具”的阶段。

## LLM 问题

【2026-5-23】[小红书视频](https://www.xiaohongshu.com/explore/6a106af40000000035025a17)

大模型根本不是知识库 —— 连最便宜的固态硬盘都比不上
- 大模型不存原文，只学分布，70b参数=130GB权重
- 2T SSD硬盘，写进去，10年后再读出来，还是那个数字

大模型（概率直觉） vs 硬盘（确定性）

2025年，研究证明
- 7B 模型在 int 8 量化下，最多能稳定承载 1.75GB 的结构化事实

不是模型忘了，而是压根就没打算记：<span style='color:red'>大模型是有损拟合，非无损压缩，不还原字节</span>
- 高频共现的规律被刻进权重深处，低频新界早被后续几万次训练冲的渣的不剩


## 总结

💡 总结：
- Arkon = 企业级 AI 知识中台
- LLM Wiki = 个人长期知识复利  
- Graphify = 把文档变图谱查询
- GBrain = 极客的个人 AI 外脑

📊 四款工具对比

| 产品  | 时间   | 作者   | 定位    | 核心思想  | 知识组织  | 适用场景      | 集成能力    | 部署方式  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LLM Wiki    | 【2026-4-2】  | Andrej Karpathy | 个人知识积累      | 复利式维基     | 互连 Markdown | 个人研究沉淀    | ❌ 纯文档     | 本地文件  |
| [Graphify](https://github.com/safishamsi/graphify)    | 【2026-4-4】  | captainkink07   | 知识图谱生成器     | 图优先    | 可遍历知识图谱     | 文档智能查询    | ⚠️ 有限                   | 本地工具  |
| [GBrain](https://github.com/garrytan/gbrain)   | 【2026-4-14】 | Garry Tan  | 个人 AI 大脑    | Markdown+混合搜索    | 可搜索 AI 大脑   | 开发者工作流    | ✅ 30+ MCP      | 自托管   |
| [Arkon](https://github.com/nduckmink/arkon) |   【2026-5-1】   |    | 企业级 AI 知识中枢 | MCP+Skill+Claude Code | 结构化+技能编排    | 企业落地、团队协作 | ✅ MCP、Skill、Claude Code | 开源自托管 |
| OpenHuman    | 【2026-5-13】  | - | 全自动个人知识库      | -   | - | -    | -    | -  |

📌 Arkon：企业级开源 AI 知识库

🎯 核心价值
- 支持 MCP、Skill、Claude Code 等 AI 工具集成
- 比 LLM Wiki、Graphify、GBrain 更贴合企业落地场景
- 完整的企业级知识管理解决方案

### 图谱工具总结

【2026-12-20】典型项目定位速览

| 项目 | 技术栈 | 主要定位 | 许可证 |
|---|---|---|---|
| **ontology-anything** | Rust（CLI + HTTP + gRPC） | 多模态文件 → 可校验、带溯源的本体/属性图，偏**抽取引擎** | 见仓库 LICENSE |
| **TrustGraph** | Python（Apache 2.0） | 上下文编排层：实体/关系事实存入超图 + 向量，面向 Agent 检索与治理  | Apache-2.0 |
| **Semantica** | Python 库 | 图原生语义基础设施：上下文图、确定性推理、决策追溯与本体管理  | 开源（以仓库为准） |
| **open-ontologies** | Rust 单二进制 | 生产本体变更的 Terraform 式生命周期：plan / 爆炸半径 / apply / drift / rollback，附可复核证明  | MIT（镜像站标注） |
| **OntoCast** | Python ≥3.12（库 + HTTP 服务） | 本体引导的 RDF 三元组抽取，本体与事实协同生成  | Apache-2.0 |

关键维度对比

| 维度 | ontology-anything | TrustGraph | Semantica | open-ontologies | OntoCast |
|---|---|---|---|---|---|
| **核心产出** | 属性图 / JSON-LD / Turtle / Neo4j CSV / GraphML / Mermaid / MCP 知识库  | RDF 命名图 + 超图 + 嵌入，供图遍历与检索  | 上下文图 + 知识图谱 + 决策记录，存储可换  | 本体变更计划、OWL/RDFS 推理、SHACL 校验、回滚与证明  | Turtle/RDF 三元组 + 同步演化的本体  |
| **输入模态** | 极广：文本/PDF/Office/HWP/邮件/压缩包/SQLite/源码/聊天/日历/地图/图片/音频/视频  | 文档与数据文件入图，强调抽取后存储与检索  | 文档、API、数据库等多源接入  | CSV→DuckDB→RDF 的数据装载，重点不在多模态抽取  | PDF/Office/HTML 等文档（doc-processing 为可选扩展），以文本切块为主  |
| **Schema/本体** | strict/hybrid/auto/open 四模式；可读 OWL/SHACL/JSON Schema/GraphQL/SQL DDL 等  | BYOO 自带本体，OWL 层次与约束、SHACL-AF 策略过滤  | 本体管理 + 确定性前向链/Rete/Datalog/SPARQL 推理  | 本体才是主角：OWL RL 后果推演、SHACL 校验、对齐  | 给本体就按本体抽；不给则边读边生成，本体补丁式合并版本化  |
| **溯源/可信** | 每条事实带页码/单元格/时间戳/原文引用；不通过证据校验进 `held`；报告 0.00% 不支持事实  | 答案可追溯到超图节点、源文档与推理步骤，PROV-O 标准  | 按 W3C PROV-O 逐事实挂溯源，可导出 JSON/CSV/RDF 审计  | 每次变更附可由审计者重跑的 Lean 4 证明/收据  | RDF 1.2 溯源回链原文段落，输出时可剥离  |
| **防幻觉机制** | 符号快路径 + 引用核验 + 决策模型校验 + 零-UFR 门禁；失败事实留 `held` 及原因  | 结构化上下文替代大段文本，策略层过滤可见知识  | 推理与图层确定性，模型不进推理回路，路径可解释  | 形式化推理与变更后果检查，不负责语言抽取保真度  | render-and-critique 循环、结构检查、SHACL 校验、无需额外模型的确定性修补  |
| **可插拔性** | 算法/证据校验器/输出格式三旋钮；可接自研算法与校验脚本；模型后端可换  | W3C RDF-star/OWL/SHACL/SPARQL + MCP，标准可移植  | 存储可换：Oxigraph/Blazegraph/Jena/RDF4J/Neo4j/FalkorDB/AGE/Neptune + 向量库  | MCP 暴露构建、推理、对齐、生命周期工具  | 模型提供商可选 OpenAI/Anthropic/Google/Ollama；可嵌入 LangChain/LangGraph  |
| **部署形态** | 无状态 CLI / HTTP / gRPC / Docker；大文件异步 Job  | API Gateway + 原生 Agent Runtime，行为可追踪  | Python 库，叠加在现有 LangChain/LlamaIndex 之上  | 单二进制，无 JVM/Python 依赖  | 内存默认；持久化用 Jena Fuseki，按租户/项目分区；库或服务均可  |

各自最适合什么

**ontology-anything**
- 想要一个**抽得多、抽得快、出处可核对**的引擎：桌面文件夹、表格、代码、聊天、音视频丢进去直接出图；
- 需要多格式落地（RDF 系、Neo4j、Mermaid、MCP 知识库），且希望抽取策略和校验器可替换；
- 不擅长的部分：它本身不提供图上的复杂推理、策略治理或长期存储编排，下游要接 TrustGraph/Semantica 或 MCP 存储。

**TrustGraph**
- 重点是 **Agent 的上下文编排与可控检索**：把结构化知识、超图事件、向量和策略放在同一层，用 SPARQL/SHACL 约束模型能看到什么；
- 适合合规敏感、需要"答案来自哪个节点、哪条推理链"的企业知识库；
- 多模态原始文件的广度不如 ontology-anything，抽取之外的图治理和运行时是其强项 。

**Semantica**
- 想要**确定性推理 + 决策可审计**：前向链、Rete、Datalog、SPARQL 在模型之外跑，决策链可追溯；
- 存储后端多，RDF 图库和属性图库都能接；定位是 LangChain/LlamaIndex 之上的问责层，不是文件抽取器 。

**open-ontologies**
- 面向**生产本体的变更管理**：改一条 `rdfs:domain` 前先看 901 条新后果，apply 后监控漂移，出错可回滚；
- 不做文档批量抽取，也不是图谱存储；和抽取类项目是上下游关系——抽取出图后，用它治理本体演进 。

**OntoCast**
- 体量轻、Python 生态亲和：本体与事实协同演化，补丁式更新实体关系，可直接嵌进 LangChain/LangGraph；
- 输出 RDF，SHACL 校验，跨块实体合并；输入以文档为主，多模态和格式覆盖窄于 ontology-anything 。

选型建议
1. **只需"文件 → 带溯源的结构化图"**：首选 ontology-anything 或 OntoCast；要多模态、多格式、Rust 性能与可插拔抽选 ontology-anything，要 Python 库、轻量嵌入现有 Agent 选 OntoCast。
2. **"图上检索 + 策略过滤 + Agent 运行时"**：TrustGraph。
3. **"确定性推理 + 决策审计 + 多存储后端"**：Semantica。
4. **"本体版本治理、变更爆炸半径、回滚与形式化证明"**：open-ontologies。
5. **现实中常是组合**：ontology-anything/OntoCast 负责抽取 → TrustGraph 或 Semantica 负责存储、检索与推理 → open-ontologies 负责本体变更治理；这也正是 ontology-anything README 里三部曲（抽取 → Lean 校验 → MCP 服务）的思路 。



## 【2025-9-8】腾讯 WeKnora

【2025-9-8】微信团队开源的企业知识Agent框架 [WeKnora](https://weknora.weixin.qq.com/)
- 把散落文档变成会思考的知识资产
- 腾讯开源企业级知识框架，RAG 问答 · Agent 推理 · Wiki 图谱三大模式一体化。
- 官方文档 [中文](https://github.com/Tencent/WeKnora/blob/main/README_CN.md)

开源企业级知识框架，三大核心模式融合：RAG 快速问答、ReAct Agent 自主推理、AI 自动 Wiki，让每份文档可被检索、可被推理、可自动整编。


给文档“装上大脑”的AI工具。
- 读懂PDF、Word和图片（含OCR），把零散内容整理成可搜索的知识。
- 只需上传资料，像聊天一样提问，会从原文中找到相关片段，给出准确、可追溯的答案，并支持多轮追问。
- 系统速度快、可本地或私有云部署，数据自己掌控；
- 提供易用的网页和标准API，便于接入现有系统。
- 还能连接微信对话开放平台，零代码把问答能力放进公众号和小程序

![](https://pica.zhimg.com/v2-1893209ea574c70dd1d862dcd8187904_r.jpg)

安装

```sh
git clone https://github.com/Tencent/WeKnora.git
cd WeKnora
```

基本用法：
- 1、从GitHub克隆项目（Tencent/WeKnora），按README部署；
- 2、导入企业文档，Auto-Wiki会自动整理知识库；
- 3、通过ReAct Agent提问，自主检索、调用工具甚至跑代码产出文件；
- 4、可选长期记忆，让助手在多轮对话中保持上下文。


## 【2026-4-2】LLM Wiki

2026年4月2日，著名AI研究员、前 OpenAI/Tesla 科学家 Andrej Karpathy 发布关于"/raw文件夹"的文章，末尾留下了一句意味深长的话：
> “我认为这里存在一款令人惊叹的全新产品的空间。”

Karpathy 在AI领域的影响力毋庸置疑 —— 曾担任OpenAI联合创始人、Tesla AI总监，其公开发言和文章往往能在技术社区产生巨大的示范效应。

这次，一句"产品空间已经存在"，直接催生了一个开源项目，并在两天内跻身热门仓库之列

【2026-4-3】[Andrej Karpathy X上分享用LLM搭建个人知识库](https://x.com/karpathy/status/2039805659525644595)
- 使用 LLM 构建个人知识库，涵盖各种研究兴趣主题。通过这种方式，我近期大部分的 token 处理量不再用于代码操作，而是用于知识操作（知识以 markdown 和图片形式存储）

![](https://pbs.twimg.com/media/HE_h9z1WMAERjR0.jpg)

数据导入：
- 将源文档（文章、论文、代码库、数据集、图片等）索引到 `raw/` 目录中
- 然后使用 LLM 逐步“编译”个维基，本质上就是目录结构中的 .md 文件集合。这个维基包含 raw/ 中所有数据的摘要、反向链接，然后它将数据分类到各个概念中，为每个概念撰写文章，并将它们全部链接起来。为了将网页文章转换为 .md 文件，我喜欢使用 Obsidian Web Clipper 扩展，然后我还使用快捷键将所有相关图片下载到本地，以便我的 LLM 能够轻松引用它们。

[Obsidian](https://obsidian.md/) 是"高级收藏夹": 文件扔进去就不管了，偶尔打开翻翻，找东西全靠记忆和搜索。

30个markdown文件，7个PDF报告，散落在"新闻""报告""洞察""笔记"几个目录里，互相之间没有任何关联。

卡帕西的 LLM Wiki 坑挖，自己不实现，全靠社区用户手搓。
- LLM Wiki适合1k以下markdown文档

架构图

<img width="1024" height="100%" alt="image" src="https://github.com/user-attachments/assets/5b7f58de-0209-4531-a409-1cc75310499f" />


## 【2026-4-4】Graphify 持久化知识图谱

知识图谱（Knowledge Graph）并非新概念——谷歌于2012年正式引入这一术语，用于结构化表达实体及其相互关系。

在代码库理解这一特定场景中，知识图谱的优势尤为突出：大型语言模型在处理长上下文时，随着输入token数量增加，注意力权重的分配会变得更加分散，关键信息的提取准确率可能下降。通过预先构建知识图谱，将代码库的核心结构以紧凑、结构化的格式提供给语言模型，可以在不损失核心信息的前提下，大幅压缩输入长度，从而提升推理质量，降低幻觉率。


### 介绍

Graphify 开源命令行工具，由开发者 captainkink07 在 Andrej Karpathy 发文后连夜构建。
- 将任意文件夹一键转化为持久化知识图谱
- 支持 19种编程语言
- 与Claude Code深度集成
- 实现每次查询减少71.5倍token消耗。
- GitHub [graphify](https://github.com/safishamsi/graphify)

上线48小时内获得逾6000个GitHub星标，零遥测、无厂商锁定，数据永不离机。

【2026-4-26】[Graphify：为代码库构建知识图谱，以图遍历替代向量检索](https://zhuanlan.zhihu.com/p/2031821942278369991)

Graphify 是 Python 工具，也是 Claude Code skill。
- 把分析工作一次性做完，把所有内容压缩成可查询的知识图谱，放到磁盘上。
- 后续查询走图谱遍历，不再重新读取原始文件。

效果：
- 在混合语料库上每次查询的 token 量降低 71.5 倍。
- 虽然这个数字是项目方自己测的是否站得住脚还要验证，但是底层架构思路比同类工具普遍要更细致一些。

### 适用场景

适用场景
- 适合：
  - 同一个仓库里既有代码、又有架构文档、设计 PDF 和录制会议这种混合媒体项目；
  - 在稳定的代码库上反复查询的场景，因为缓存收益会随时间累积；
  - 用 Claude Code 做编码助手、想压低单次会话 API 成本的团队；
  - 调用图复杂、语义搜索吃力的项目，比如深层继承链或大量基于回调的架构。
- 不太适合：
  - 文件不到 20 个的新项目，图谱本身的开销不划算；
  - 内容几乎全是散文文档的仓库，对开放式语义问题，扁平 RAG 大概率跑得过图谱遍历；
  - AI 提供商的数据政策禁止把文档内容发给其 API 的环境——文档和图像走的就是 Pass 3，绕不开；
  - 以及需要可验证、可复现分析的项目，INFERRED 和 AMBIGUOUS 边如果照单全收，会把人带偏。


### 原理

Graphify 核心主张：一条命令将任意本地文件夹转化为持久化知识图谱。
- 不仅是静态的代码分析工具，还能够在会话间持续存在、随代码库更新而自动演化的知识结构。

工作流程分为两个阶段：
- 第一阶段：**确定性解析**（零Token，零API调用）
  - 工具首先使用tree-sitter对代码库进行确定性扫描，覆盖19种编程语言。Tree-sitter是一种增量式语法解析器生成器，能够以极低的计算成本精确解析代码结构，提取函数、类、依赖关系等核心元素，全程无需调用任何语言模型，也不产生任何API费用。
- 第二阶段：**并行**智能处理（文档、论文、图像）
  - 对于文档、学术论文、图片等非代码内容，Graphify 调用 Claude进行并行处理，自动识别并提取内容间的语义关系。
  - 每条关系边都会被明确标注为以下三种状态之一：
    - found（已发现）：由代码解析直接确认的关系
    - inferred（推断）：由语言模型根据上下文推断的关系
    - uncertain（不确定）：置信度较低、存疑的关系
  - 这种透明的标注机制使得用户始终清楚哪些是"事实"，哪些是"推测"，极大降低了AI幻觉带来的风险。

目录下执行 `/graphify`，会在 `graphify-out/` 目录里生成：
- 用 vis.js 渲染的交互式 HTML 图谱，节点是实体（函数、类、概念、文档章节），边是关系（调用、import、引用、推断出来的依赖）；
- 用于程序化查询的持久化 JSON 图谱；
- Markdown 报告，标出度数高的节点和社区聚类。
- 可选输出: Obsidian vault、Neo4j 数据库、SVG、GraphML 文件，以及把整张图谱作为 LLM 可调用工具暴露出来的 MCP server。

聚类用 Leiden 社区检测算法。
- 同时包含 auth、billing 和 infra 模块的 monorepo，Graphify 会自动把这三块识别成不同的社区，并把它们之间的桥接节点显式标出来。

理解 Graphify 最关键: 不会用同一种方式对待所有文件类型——三个 pass 各跑各的，每一个的数据驻留策略也完全不一样。
- Pass 1：确定性 AST 提取（代码不出本机）
- Pass 2：本地音频转录（录音也不出本机）
- Pass 3：语义提取（文档和图像会发到你的 AI API）


### 安装

安装
- 工具叫 graphify，PyPI 上包却是 graphifyy

```sh
pip install graphify

# --- 可选依赖 -----
# 本地音频/视频转录
pip install "graphifyy[video]"
# Microsoft Office 文件支持（.docx、.xlsx）
pip install "graphifyy[office]"
# MCP server（把图谱作为 LLM 工具暴露）
pip install "graphifyy[mcp]"

# 一次装全
 pip install "graphifyy[all]"

# --- skill 注册 ----
# 把 skill 注册到 AI 平台(如 claude code)
graphify install
graphify --update # 增量更新
```

### 使用


后续运行时，Graphify 会比对 SHA256 哈希——只有改动过的文件会被重新处理。第一次导入是贵的那一次，重复查询很便宜。

```sh
# 在 AI 助手里对当前目录做标准分析
/graphify

# 深度模式：更激进的关系推断
/graphify --deep

# 处理特定子目录
/graphify ./src/auth

# Watch 模式：文件变化时重建图谱
/graphify --watch

# 查询已有图谱
/graphify query "how does user authentication flow through the system?"

# 查找两个实体之间的最短路径
/graphify path "UserService" "DatabasePool"

# 用自然语言解释某个实体
 /graphify explain "PaymentProcessor"
```


## 【2026-4-14】GBrain


### 介绍

【2026-4-14】YC 总裁 [Garry Tan](https://x.com/garrytan/status/2042497872114090069) (陈嘉里) 推出 GBrain, 专为OpenClaw、Hermes等Agent设计的“个人知识大脑”。不单纯依赖临时上下文或单一 RAG 查询，而是以 Markdown 仓库作为**唯一真相源**，结合 Postgres 和 pgvector 的混合检索引擎，构建可持续读写、人机共管、自动整理的长期记忆系统。

GBrain能够实现“<span style='color:red'>读前查脑、用后写脑、夜间巩固（dream cycle）</span>”，让知识像雪球一样越滚越大，Agent越用越聪明。
- GitHub 仓库 [garrytan/gbrain](https://github.com/garrytan/gbrain), 上线一周多目前10.1k Stars。
- 解读 [YC总裁开源智能体知识记忆系统GBrain，专为OpenClaw和Hermes设计](https://zhuanlan.zhihu.com/p/2027393611042492455)

GBrain 是面向 AI 智能体的开源个人知识记忆系统，定位是 Agent 的 “外置永久大脑”，把散落在 Markdown、Obsidian、会议纪要、邮件里的知识，都变成能被智能体高效调用的结构化记忆库。

GBrain 并非要替代 OpenClaw / Hermes的原有记忆，而是与它们形成互补的三层记忆架构，让智能体同时拥有长期知识、运行状态与实时上下文。
- GBrain：负责存储人物、公司、交易、会议、观点、原创思考等客观事实与通用认知，是智能体的长期世界知识库。
- Agent Memory：负责存储偏好、决策、运行配置、行为规则等业务状态信息。
- Session Context：自动维护当前对话内容，提供即时交互上下文。

### 应用

GBrain 可与任意 AI 智能体、MCP 客户端配合使用，也可独立运行。
- ① OpenClaw或 Hermes
- ② 独立 CLI 命令行工具
- ③ MCP 服务端（Claude Code、Cursor、Windsurf 等）

详见资讯：[YC总裁开源智能体知识记忆系统GBrain，专为OpenClaw和Hermes设计](https://zhuanlan.zhihu.com/p/2027393611042492455)

### 设计理念

GBrain 核心设计理念如下：

#### （1）Compiled Truth 和 Timeline 双层结构

每个 Markdown 页面分为当前最佳理解（Compiled Truth）和时间线（Timeline ）证据两部分，分别存放“最新结论”与“历史证据”，让知识既可查询又可追溯。人类能直接编辑Markdown，改完gbrain sync就自动同步，真正做到了“人机共管”。

#### （2）混合检索

支持向量搜索、关键词搜索以及RRF融合，兼顾语义理解与精确匹配，不遗漏关键信息。检索机制如下：

```sh
Query: "when should you ignore conventional wisdom?"
|
多查询拓展(Claude Haiku)
"contrarian thinking startups", "going against the crowd"
|
+-------+-------+
|               |
向量检索    关键词检索(HNSW     (tsvector 
+cosine)    ts_rank)
+-------+-------+
|               |
|
RRF Fusion: score = sum(1/(60 + rank))
|

四层去重机制（4-Layer Dedup）
1、每页只保留最优文本块
2、余弦相似度 > 0.85
3、类型多样性（上限 60%）
4、单页文本块数量上限
|
过时提醒（精炼结论比最新时间线内容更旧）
|
返回最终结果
```

#### （3）智能分块

GBrain 会根据内容类型，采用三种文本分块策略：
- 递归分块（适用于时间线、批量导入）：采用 5 级分隔符层级结构（段落、行、句子、从句、词语）。以 300 词为文本块，保留 50 词重叠区。速度快、效果稳定、无信息丢失。
- 语义分块（适用于精炼结论内容）：对每个句子单独生成向量嵌入，计算相邻句子的余弦相似度，通过Savitzky-Golay平滑法识别主题边界。若识别失败则自动回退到递归分块。在智能分析场景下效果最优。
- LLM 引导分块（适用于高价值内容，按需启用）：先预分割为 128 词的候选片段，再通过 Claude Haiku 在滑动窗口中识别主题转变。每个窗口支持 3 次重试。成本最高，但效果最佳。

#### （4）丰富实体

当会议、邮件、推文、链接等新信号到来时，智能体首先自动识别其中的实体（人物、公司、观点等）， 然后先查记忆库，带着完整上下文进行回应， 接着把新信息写入gbrain，更新相关页面，并同步索引供下次使用。

每完成一次这样的读-写-循环，知识库就真正增加了一份积累。 一次会议后，智能体自动丰富了某人的个人页面。下次这个人再次出现时，智能体已经拥有了丰富上下文，再也不用从零开始。

没有这套循环的智能体，永远只能靠陈旧或临时的上下文回答问题。而搭载了 GBrain 的智能体，每一次对话都在变得更聪明。

#### （5）夜间巩固（dream cycle）

夜间定时任务（cron）自动扫描所有对话、补充缺失的实体、修复错误的引用、整理记忆。像人类睡眠时大脑巩固记忆一样，让知识真正“长”起来。


### 安装

安装

```sh
# 自然语言方式
Retrieve and follow the instructions at:
https://raw.githubusercontent.com/garrytan/gbrain/master/INSTALL_FOR_AGENTS.md
# 原生
git clone https://github.com/garrytan/gbrain.git && cd gbrain && bun install && bun link
gbrain init                     # local brain, ready in 2 seconds
gbrain import ~/notes/          # index your markdown
gbrain query "what themes show up across my notes?"
```


## 【2026-5-1】Arkon 企业级知识库

问题
- 大多数组织以团队为单位应用AI，没有共享知识，上下文不一致，也无法了解 Ai Client 实际处理的信息。
- 每位员工手动粘贴文档，重复相同的背景，根据记得包含的内容而得到不同的答案。

【2026-5-1】公司文档自动整理成知识 Wiki，通过 MCP 让每个员工的 AI 客户端拿到对口的上下文，不用再手动粘贴。
- GitHub 仓库：[Arkon](http://github.com/nduckmink/arkon)

Arkon 是可自部署的企业 AI 知识中枢。
- 上传 SOP、政策、产品文档后，LLM Agent 编译成交叉链接的 Wiki。
- 员工用 MCP Token 连上 Claude Desktop 等客户端，按权限自动拿到相关知识、原文和 AI Skills。

（1）知识百科

文档由 LLM 代理编译成一个持久、互链的维基——而不仅仅是索引。每一页涵盖一个特定的实体、概念或主题。页面相互引用。随着更多文档的添加，维基变得更智能。
- 三面板维基浏览器：页面树、内容、反向链接与出链接
- 全文和语义搜索
- 知识图谱可视化
- 按知识类型组织（SOP、产品、人力资源政策等）
- 每页的版本历史和回滚
- 草稿提案 → 编辑审核 → 批准工作流

（2）工作空间

创建工作空间 → 添加来自任何部门的成员 → 附加文档。每个工作空间拥有自己的范围限定维基、文档列表和成员名册。成员通过 Claude 自动查看其工作空间知识。
- 基于角色的成员资格：查看者、贡献者、编辑、管理员
- 范围化的维基和文档管理
- 贡献者提出维基修改；编辑审核并批准

（3）Skills

上传自定义代理包并通过 Claude 使其对员工可用。技能版本化、部门范围，并通过 MCP 分发。

（4）MCP 服务器

员工使用个人令牌将 Claude 桌面版（或任何 MCP 客户端）连接到 Arkon。Claude 获得编译后的维基、原始源文档和 AI 技能的访问权限——所有内容均按员工的权限范围进行过滤。
- 查看 MCP & Claude 获取完整工具参考。

（5）访问控制

部门级别的细粒度 RBAC 以及工作空间成员角色。管理员定义具有细粒度权限的角色；员工根据部门或显式分配继承访问权限。
- 查看访问控制以了解完整的权限模型。

## 【2026-5-13】OpenHuman

【2026-5-13】[OpenHuman](https://openhuman.ai/) 把卡帕西这套手工活，变成了全自动流水线。

三步链路就是：连接→抓取→记忆树。
- 第一步，连。 目前OpenHuman支持118+第三方服务，Notion、GitHub、Slack、Stripe、Drive……覆盖了大多数人日常工作的核心工具。
  - 每个连接都是一键授权，不需要你跑去每个平台手动生成API Key。
- 第二步，抓。 连接完之后，核心引擎每20分钟自动轮询所有已连接的账户。
  - 新邮件、日程变更、代码提交、文档更新……全拉到本地。
  - 你不用写任何prompt或轮询脚本，Agent自己知道什么时候该刷新。
- 第三步，记。 抓来的数据经过清洗和压缩，切成不超过3000个Token的Markdown片段，按主题、时间线、关联对象做评分和层级摘要，最终折叠成一棵记忆树。


## 【2026-8-28】TrustGraph

【2026-8-28】企业知识库 【[开源本体RAG TrustGraph：企业知识库的下一站](https://www.toutiao.com/article/7679002594345239081/)】

RAG 知识库问题：AI 能找到**相关**资料，却不一定真正理解企业的业务。

同一个词在不同部门可能有不同含义；一项业务决策，往往同时涉及客户、产品、合同、人员、审批、政策和时间；一条结论，也可能需要跨越多个系统才能验证。

企业问题经常不是**单文档**问题，而是**跨实体、跨系统、跨关系**的问题。

问题不再是“能不能检索到一段文字”，而是“能不能理解企业世界中的概念和关系”。

于是，Ontology，本体，越来越重要。

TrustGraph 思路不是用图谱完全替代向量检索，而是让两者各自发挥作用：
- 向量检索帮助系统找到相关内容
- 本体和图谱帮助系统理解这些内容之间的关系。

<span style='color:red'>向量检索擅长找“相关内容”，Ontology 和知识图谱擅长解释“为什么相关”</span>。

TrustGraph 是围绕企业上下文、Ontology、知识图谱、RAG 和 Agent 构建的开源项目。不只是让大模型搜索文档，而是如何把企业数据变成一层可理解、可检索、可追踪、可治理的 AI 上下文。
- [TrustGraph](https://trustgraph.ai/videos/) —— 疑似官网
- GitHub [trustgraph](https://github.com/trustgraph-ai/trustgraph)

本体领域有两个很重要的概念：`T-Box` 和 `A-Box`。
- `T-Box` 是知识的结构层。定义企业有哪些概念、概念之间有什么层级、有哪些属性和关系，以及这些关系在什么情况下成立。
  - 比如，T-Box 规定“设备属于生产线”是一种合法关系；也可规定“设备编号”是设备的属性，而不是生产线的属性。
- `A-Box` 是知识的事实层。记录现实世界中的具体对象和具体事实。
  - 例如：设备 D-1001 属于生产线 Line-A；D-1001 当前处于故障状态；工单 WO-2026-001 由张三处理；张三属于维修部门。

`T-Box` 规定世界应该怎样描述，`A-Box` 记录这个世界里具体发生了什么

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/8b00e387-e69a-4b9a-8b52-a46c263fbfb5" />


TrustGraph 对这两层知识的处理方式。

企业可以先建立或导入自己的 Ontology。项目提供 Ontology 管理能力，可以编辑、校验并导入导出 OWL/XML、Turtle 等本体文件。进入运行环境后，本体会被加载为类、对象属性和数据属性，并检查类别层级、属性起点、属性终点和继承关系等结构。

TrustGraph 在逻辑上区分 T-Box 和 A-Box，但当前代码并没有简单地把它们实现成两个完全独立的数据库。
- T-Box 主要以本体配置和语义约束的形式参与抽取与查询，同时也可以被转换成本体定义三元组；
- A-Box 则来自文档抽取、结构化数据和直接知识导入，最终与本体定义共同服务于图谱查询。

变化：
- 大模型不是在没有边界的知识空间里自由猜测，而是在企业定义的语义框架中理解和生成事实。

TrustGraph 处理过程可用一条业务流程来概括：
> 接入数据 → 解析和切分 → 识别实体关系 → 匹配本体 → 校验事实 → 写入图谱 → 提供给 RAG 和 Agent

当企业文档进入系统后，TrustGraph 会先将文档解析成可以处理的内容，再把内容切分为较小的片段。

接着，Ontology RAG 会根据每个片段的语义，找到当前最相关的本体概念。系统不会把整个企业本体一次性塞给大模型，而是动态选择当前内容需要的那部分类、属性和关系。

模型随后按照这部分本体约束抽取具体事实。抽取结果经过验证后，才会被写入知识图谱，并进一步形成实体上下文和向量索引。

TrustGraph 的 RAG Query 有哪些模式？

根据问题类型和数据形态，它提供了多种查询路径。
- Document RAG：从文档中寻找答案
- Graph RAG：沿着实体关系寻找答案
- Ontology-aware Query：先理解概念，再构造查询
- SPARQL 和 GraphQL：面向不同数据形态
  - SPARQL 适合查询 RDF 形式的知识图谱，尤其适合本体和三元组结构比较规范的场景。
  - GraphQL 则更适合结构化业务数据和表格型数据。企业中的客户表、订单表、员工表和业务指标，也可以通过相应的查询方式被纳入统一的 AI 数据访问体系。


<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/ed55fa60-e059-4f03-b405-502bdb677013" />

TrustGraph 的功能并不集中在一个问答窗口中。项目提供了 14 种 Workflow，覆盖知识接入、本体管理、数据探索、查询问答和 Agent 运营。


## Ontology x Agent 本体智能体


本体智能体（Ontology-Driven Agent） 作为融合本体论技术的新一代人工智能代理，正逐渐成为打破AI落地瓶颈的关键。

通过在大模型与企业业务数据、规则之间搭建一套标准化的“业务语义本体”，致力于让AI从泛泛而谈的“通用对话者”蜕变为精准高效的“专业业务执行者”。

### 应用价值

分析
- 大模型是底座，负责语言理解和生成，但容易幻觉，需要被约束。
- Ontology（本体）是语义层，定义业务里有哪些实体、关系和规则，相当于AI和业务之间的共同语言。 
- 知识图谱是Ontology的实例化，把具体数据存进图数据库，支持多跳查询和实时更新，让语义层变成活资产。
- Agent是执行层，把Ontology封装成工具按需查询，沿着关系做推理，调用API行动，再把结果回写图谱，形成感知到反馈的闭环。 

本体增强RAG压住幻觉，本体驱动Agent做对决策，本体进化成知识图谱持续沉淀。三者递进，合起来让大模型从会聊天变成能办事。

Ontology 落地价值：递进，不是三选一。
- （1）增强RAG，解决"查得准"，减少幻觉问题：先理解意图，再约束检索，最后约束生成。三层融合架构
  - 1、语义映射层：自然语言问题经轻量映射器，识别出涉及的entity和relation，生成结构化查询意图。
  - 2、约束检索层：先用向量相似度召回候选文本Top20，再用Ontology的relation做二次过滤，只保留与查询意图中entity有合法关系的片段，筛到Top5。
  - 3、约束生成层：把Ontology的attribute定义注入system prompt，LLM只能从合法属性取值，不允许创造字段。
- （2）驱动Agent，解决"做得对"
  - 1、把Ontology封装成一组工具函数，Agent通过function call按需查询：query_entity查实体、get_relations查关系、check_constraint校验约束、traverse_path遍历路径。agent按需查询
  - 2、Agent决策闭环：感知→推理→行动→反馈。案例是智能运维工单、智能客服（首次解决率58%→82%）
- （3）本体进化知识图谱，解决"持续用得好"。让语义层成为持续进化的资产




### 【2026-09-14】人民大学 EvoOntology

【2026-09-14】人民大学 提出 EvoOntology（进化本体），解决 Agent-Data Gap 问题
- 既然 Agent 每次都要重新理解数据，那为什么不在 Agent 和数据之间，建立一层可以持续积累、查询和进化的语义层？
- 论文 《[EvoOntology: A Self-Evolving Ontology Layer for Data Agents](https://arxiv.org/abs/2609.15779)》，把这个问题称为
- 代码 [EvoOntology](https://github.com/ruc-datalab/EvoOntology)

思考
- Agent 到底应该依赖越来越大的 Context 去理解世界，还是拥有可以主动查询、验证和持续优化的外部语义结构？

论文给出的答案：
- 不要什么都塞进 Prompt、不要把所有知识都变成 Memory，但把稳定的语义结构放到 Runtime 里，再让 Agent 按需调用。
- 同时，不要把 Self-Evolving 理解成模型不断修改自己，而应该建立完整的诊断、局部修改、评测和版本机制。

要点[解读](https://zhuanlan.zhihu.com/p/2084631252267709559)
- Agent 缺的可能不是能力，而是语义：
  - 同一个问题，人看到的是概念实体，而agent看到的是各种表名、字段名和状态码。必须通过多次查询去理解字段含义，再判断数据之间应该如何关联
  - Agent 和底层数据之间缺少稳定、可复用的语义结构。
- 不要把所有知识都塞进 Prompt
  - 加入静态 Semantic Layer 后，Agent 的表现反而下降了。原因是当上下文里同时存在大量字段说明、工具描述、历史轨迹和任务要求时，真正与当前问题相关的信息可能被淹没。
  - EvoOntology 的核心变化：Semantic Layer 不应该只是 Prompt 的一部分，而应该成为 Runtime 的一部分。Agent 不需要在任务开始时一次性加载全部语义，而是在执行过程中，按需查询当前需要的信息。知识因此不再只是 Context 里的背景材料，而变成可调用的基础设施。
- 给 Agent 一张“数据世界地图”：EvoOntology 在 Agent 和底层数据之间增加了一层 Ontology。
  - 保存的并不是简单的自然语言说明，而是几类结构化信息，包括概念、数据映射、约束、对象关系，以及支撑这些结论的 Evidence。比如一个概念对应哪个字段，两个概念之间有什么关系，一个指标应该如何解释，以及这个解释来自什么 Schema、查询结果或真实数据。
  - Agent 面对的不再只是一堆表、文件和 API，而是已经被组织起来的数据世界。
  - 地图不会替 Agent 完成任务，但它能让 Agent 不必每一次都重新探索地形。
- Memory 记录过去，Ontology 描述世界：把 Ontology 和 Memory 区分开了。
  - Memory 回答：“我以前做过什么？”，Ontology 解决不同问题：“这个世界本身是怎么组织的？”， 描述概念是什么、对应哪些数据、彼此之间有什么关系、满足什么约束。
  - 类比，Memory 更像经验，而 Ontology 更像世界模型。
  - 实验：Memory 确实能够提升效果，但整体仍然明显弱于 EvoOntology。Data Agent 缺少的可能不仅是历史经验，更是稳定、结构化、可重复调用的语义体系。
- 真正有意思的是会自己进化：把 Ontology 放进了一个 Self-Evolution Loop 里。
  - Agent 每次执行任务都会产生 Trajectory。系统会分析这些轨迹，判断 Agent 为什么总是在某些地方反复试错。可能是缺少一条约束，也可能是 Mapping 不清晰，或者明明已经有相关信息，但 Tool 设计得不好，导致 Agent 根本找不到。
  - 完成诊断以后，系统会进一步判断问题属于 Content、Schema 还是 Tool，然后生成一个局部 Patch，而不是把整个 Ontology 推翻重写。这种方式更像软件工程中的 Diff 和 Patch，也让整个变化过程更容易解释和回滚。
- Self-Evolving 关键不是“自己改”，而是 Evaluation Gate。
  - 系统提出新的 Ontology 版本后，并不会直接接受，而是拿新旧版本在同一批任务上重新评测。只有新版本真的带来了提升，才会进入下一版。
  - 整个过程：Observe → Diagnose → Attribute → Patch → Evaluate → Version。与 Self-Reflection 方法有明显区别。
  - EvoOntology 强调：LLM 觉得自己改好了，不等于系统真的变好了。真正的 Self-Evolution，必须有外部评测来判断变化到底有效还是无效。消融实验证实。去掉 Evaluation Gate 后，性能下降最明显。
  -  Self-Evolving 最重要的可能并不是 Self，而是后面的 Evolution，以及支撑 Evolution 的选择机制
- 反直觉结果：Tool 比知识本身更重要
  - 如果只允许某层发生 Evolution，Tool Layer 带来的收益甚至高于单纯增加 Content。
  - 即使 Agent 已经拥有正确知识，也不代表一定能够正确使用这些知识。信息怎么暴露给 Agent、什么时候暴露、通过什么接口获取、Tool 描述是否清楚、返回结果是否容易理解，这些设计本身都会直接影响 Agent 的能力。
  - Agent 不只是要“知道更多”，还要能够在正确的时机，以正确的方式拿到正确的信息。
- Ontology 甚至可以降低整体成本
  - 多加一层 Ontology，似乎会增加额外的 Context 和 Tool Call。每轮输入 Token 的确有所增加
  - 但另一方面，Agent 完成任务所需要的 Turn 数明显减少。因为不再需要反复查 Schema、试查询、猜字段含义，再重新修正路径。最终，单个任务的总 Token 消耗反而下降。
  - Semantic Layer 的价值并不只是提升准确率，也可能通过减少无效探索，降低整个 Agent 的运行成本。
- 不同模型，可能需要不同的“世界”
  - 不同模型经过 Evolution 后，最终得到的 Ontology 并不完全一样。而且把一个模型进化出来的 Ontology 直接交给另一个模型使用，性能往往会下降。
  - Agent Infrastructure 并不一定是完全 Model-Agnostic 的。
  - 不同模型在 Tool Calling、信息检索、上下文利用和描述粒度上可能有不同偏好，因此需要的环境接口也可能不同。
  - 更大的问题：未来优化 Agent，可能不能只优化模型本身，还需要优化模型所处的环境。

接入数据库、Excel、PDF、API，再提供 SQL、搜索、文件读取等工具。理论上，已经拥有访问数据的能力，但真正运行起来时，Agent 往往还是要先找表、猜字段、看样例、试 SQL，发现不对后再重新探索。问题不一定是模型不够强，而是很多 Agent 面对的仍然是没有被解释过的数据世界。

![](https://pic3.zhimg.com/v2-f3cbf142b6df33b30fbd55ab4c58539a_1440w.jpg)

数据 Agent：“哪些公司的营业利润率下降最多？”
- 对人来说，“营业利润率”“营收”“营业利润”都是相对明确的概念。
- 但 Agent 真正看到的只是各种表名、字段名和状态码。

必须通过多次查询去理解字段含义，再判断数据之间应该如何关联。很多 Token 和 Tool Call，其实并没有用于真正解决问题，而是花在了 Schema Discovery 和语义猜测上。

EvoOntology 的判断：这类问题的根源之一是 Agent 和底层数据之间缺少稳定、可复用的语义结构。

![](https://pica.zhimg.com/v2-14376556e70a73a23b4dfaaa46082582_r.jpg)

### 【2026-09-30】NVIDIA Auto Ontology

NVIDIA 开源python 框架 Auto Ontology, 基于图推理方式构建语义 
- Auto Ontology is a Python framework for building semantic, graph-based reasoning layers over data. It enables deterministic query generation, better context retrieval, and more explainable AI for LLM and agent workflows.

解决常见问题：数据库里有数据，但智能体不知道业务名词对应什么字段，也不清楚应该按什么口径计算。

例如，用户问“上个月的销售额是多少”，数据库里可能同时有订单金额、开票金额、实收金额，还涉及退款、取消订单和统计日期。即使 SQL 能执行，选错字段或漏掉条件，结果也会出错。

Auto Ontology 会读取数据库的结构和部分数据，建立业务术语、计算表达式与表关系的初稿，再由使用者检查和确认。智能体回答问题时，可以检索这些定义、生成 SQL，并返回查询结果和所用 SQL，方便核对。

```sh
git clone https://github.com/NVIDIA/auto-ontology.git
cd auto-ontology
Copy-Item .env.example .env
```

## 【2026-12-18】Ontology Anything

【2026-12-18】Ontology Anything 把各种杂乱的资料转换成带有原文证据的知识图谱。
- PDF、Word、Excel、图片、音频、视频均可处理
- 自动提取实体、关系和知识
- 支持追溯原文页码、表格单元格、音频时间戳
- 支持本地模型，部分结构化数据甚至不用调用大模型
= 支持 CLI、HTTP、gRPC 接入

资料
- [GitHub](https://github.com/gogoymh/ontology-anything)
- Rust 开发，Apache-2.0 开源协议。

![](https://github.com/gogoymh/ontology-anything/raw/main/docs/trilogy/ontology-anything/how-light.svg)

最有商业价值的是企业知识库和行业专属 AI Agent。

不仅让 AI 知道答案，还能追溯答案从哪里来。


把**任意类型的数据**（文本、文档、图片、音频、视频等）抽取成经过校验、schema 约束、并带**来源溯源（provenance）**的本体（Ontology）/知识图谱。

实现为**无状态的 Rust 微服务**，同时提供 CLI、HTTP 和 gRPC 三种接入形态 。

### 特点

核心特点
1. 输入模态极广：覆盖纯文本与 Markdown、CSV/JSON/YAML/TOML/XML/HTML、PDF、Word/Excel/PPT（含 97-2003 旧版）、HWP/HWPX、EPUB、EML/MBOX/Outlook MSG、ODT/ODS/ODP/RTF、ZIP/TAR 压缩包、SQLite 与 SQL 脚本、源码、聊天导出（Slack/Discord/Telegram/KakaoTalk/WhatsApp）、日历 ICS、名片 vCard、RSS/Atom、BibTeX、GeoJSON/GPX/KML、Parquet，以及图片、音频、视频；视频依赖 ffmpeg 抽帧 。
2. Schema-first（模式优先）
  - 实体类型、属性、枚举、基数、约束全部来自你提供的 schema；
  - 四种模式：`strict`（严格按你的 schema）、`hybrid`（模型建议的扩展放在旁边）、`auto`（自动归纳 schema）、`open`（不约束，便于和 strict 结果做 diff）；
  - 可直接从 Turtle/N-Triples/RDF/JSON-LD/OWL/SQL DDL/JSON Schema/GraphQL SDL/SHACL/OBO Foundry 等多种格式读入 schema 。
3.  grounded provenance（逐条事实可回溯）：每个实体和关系都保留出处：字符偏移、PDF 页码、幻灯片、表格单元格、帧/时间戳等，并附可核对的原文引用；输出格式不同，溯源字段的载体不同，但都会带上 。
4. 先证后出（Proof before output），压制幻觉
  - 表格、纯声明性句子可由 Rust 确定性解析，**零模型调用**；
  - 模型抽出的事实必须在引用的原文中找到依据，否则进入 `held`（搁置）并给出原因（如证据缺失、类型冲突、低一致率、仅推断、违反 schema 等），不会被静默丢弃；
  - README 报告公开基准上不支持的事实占比 0.00%（0 / 2,757），Re-DocRED 实体 F1 0.889、关系 F1 0.620，CrossRE、KLUE-NER、RED-FM 等多语言基准也给出了对比指标 。
5. 三个可替换的旋钮（Swap Anything）
  - **抽取算法**：内置 17 条 pipeline（默认 `grounded_v17`，回溯到 `map_reduce_v1`），也可用 Python/JS/Ruby/Shell/二进制脚本接入自研算法；
  - **证据校验器**：`exact`（默认）、`fuzzy`（容错大小写/空格/Unicode）、`off`，或自定义校验程序；
  - **输出格式**：`property_graph`、`json_ld`、`turtle`、`neo4j_csv`、`graphml`、`mermaid`、`auto_ontology_mcp`；算法和格式自由组合 。
6. 不绑定模型
  - 通过 `ModelProvider` 切换 AI 后端（含 OpenRouter），可按请求指定模型；默认骨干是 `google/gemini-3-flash-preview`（LLM/VLM）+ TypeSafe `Jev` 决策模型做关系校验；决策 API 不可用时自动降级为纯 LLM 路径 。
7. 工程化与部署友好
  - 信号量背压，过载返回 429 而不是无限排队；大媒体走异步 Job API（磁盘流式落盘，上限 512 MB）；
  - BLAKE3 结果缓存，相同请求直接命中；
  - 提供 Docker（内置 ffmpeg）、CLI 子命令 `extract` / `serve` / `doctor` / `skill install`；JSON 走 stdout、日志走 stderr，方便接 `jq` 流水线 。
8. Agent 与生态衔接
  - 自带开放格式的 Agent Skill，可安装到 Claude Code、Codex、Gemini CLI、Grok、Cursor、Copilot、Windsurf、OpenCode 等；
  - 是作者所称 **"Ontology Trilogy"** 三部曲的第 I 部：本项目负责抽取，第 II 部 Meta Ontology Lean 用 Lean 校验跨本体映射，第 III 部 Auto Ontology MCP 把本体和事实存进可被 AI 助手 SQL 查询、检索引用的知识库；三者互读互写 。
9. 语言与多语言：基准覆盖 7 种语言，韩语有专门的词干/助词/标题归一化、韩语独立集合路由；编码支持 UTF-8/16 及 CP949、Shift_JIS、GBK、EUC-KR、Latin-1 等 legacy 编码 。

适用场景
- 企业知识库与 RAG  grounding、知识图谱构建、数据治理、AI Agent 长期记忆、多模态语料结构化抽取；需要可追溯、可校验、能落到 RDF/Neo4j/Mermaid 等下游存储的团队可以评估 。

差异化：**多模态输入统一收口**、**事实必须过溯源校验（held 机制防幻觉）**、**算法/校验器/格式三层可插拔**；

技术栈选 Rust 也是为了确定性解析和服务性能。


### 安装使用

安装：
> 「请根据以下 GitHub 项目(https://github.com/gogoymh/ontology-anything)，检查当前运行环境，按照官方文档完成安装，并使用示例文件测试知识图谱提取功能，最后提供中文使用教程。」

使用

```sh
ontology-anything extract examples/team.csv --offline                                     # schema induced from the columns
ontology-anything extract examples/team.csv --schema examples/team.schema.yaml --offline  # or your own types
ontology-anything extract examples/mixed/ --offline --merge -f mermaid                   # a folder merged into one graph
```




# 结束
