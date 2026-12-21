---
layout: post
title:   LLM 算力中转站
date:   2026-05-10 16:52:00
categories: 大模型
tags: token 算力 中转站 openrouter litellm 英伟达
excerpt: LLM 大模型算力中转站， 如 openrouter等
mathjax: true
permalink: /llm_router
---

* content
{:toc}

# LLM 算力中转站


## 背景

LLM 使用方式变迁

|阶段|特点|优点|缺点|
|---|---|---|---|
|初期|一个LLM模型接管所有任务|适合单一任务|① 不同模型优势不同，难以兼顾<br>② 接口不同，各家模型适配成本上升|
|中期|一个中转接口，自动适配多家LLM供应商|||
|||||

## 什么是中转站

AI中转站是聚合各类AI大模型接口的“智能枢纽”
- 相当于AI算力行业的“变电站”，核心作用就是“汇聚、转化、调度”。

中转站内置了GPT、image2、seedance、wan、AIPDD等各类主流AI模型的接口，根据用户需求，自动判断需要调用哪些模型、如何协同运作，实现全流程自动化衔接。比如门店短视频创作，用户只需在AI中转站输入核心需求——“生成门店同城短视频，突出优惠活动与同城定位”，中转站就会自动调度GPT生成提示词、image2生成素材、seedance生成视频、AIPDD完成剪辑，全程无需人工干预。更关键的是，用户只需在AI中转站进行一次充值，就能统一支付所有模型的使用费用，无需分别给各个模型充值，极大降低了使用成本与操作门槛。

AI中转站的性价比优势突出。
- 目前市面上的AI中转站，大部分由各类模型代理商搭建运营，这些代理商通过批量采购模型算力，能够拿到比官方更优惠的价格，进而将优惠传递给终端用户——这就像变电站通过集中采购电力，能够以更低的价格向用电终端供电，让用户以更低成本享受服务。

因此，很多AI中转站的模型使用价格，比官方官网价格还要便宜，这也是其能够快速普及的核心原因之一。

【2026-5-7】[傅盛孙宇晨都来了，AI 中转站的水有多深？](https://zhuanlan.zhihu.com/p/2035640384223699776)
- `孙宇晨`带着 [B.AI](https://b.ai/) 平台杀进 AI API 中转站，1:1 充值补贴，全网底价，口号简单粗暴："Why so cheap？Because we're paying for it."
  - 花 456 万美元拍下巴菲特午餐又放鸽子的男人。
  - 币圈风口没有他落下过的——TRX、NFT、DeFi
- `傅盛`，猎豹移动 CEO、360 早期核心、TikTok 早期投资人。推出 [Easy Router](https://easyrouter.io/)，聚合 40 多个全球模型，零平台费、零加价，打着"正版无兑水"的旗号。
- `特朗普`家族搞了个 [WorldClaw](https://worldclaw.ai/)，最贵套餐 9999 美元，送 100 万 AI 积分加一台硬件设备，还有机会抽海湖庄园私人聚会门票一张。结算方式必须用他家的稳定币 USD1 或者锁仓 WLFI 代币。买 API 他赚一次，换 USD1 他赚一次，锁 WLFI 他再赚一次。这哥们说过”没有人比我更懂 token”，看来 crypto token 和 AI token 他都没落下。

两个完全不同世界的人，同时盯上了同一个生意：把 OpenAI、Anthropic、Google 这些海外大厂的 AI 模型 API，拆开、打包、转卖。

海外模型接入的三道坎：
- 支付——外币卡、美元账单、汇率损耗；
- 网络——域名不通、超时断流、IP 被封；
- 账号——注册风控、手机验证、一跳就封。

对常年科学上网的极客不是问题。但对想用 Cursor 写代码的国内开发者，或者接 GPT 到自己产品的创业团队，这就是真实痛点。

![](https://pic3.zhimg.com/v2-641f83cba10751781a79aadba08ed40a_1440w.jpg)

中转站在用户和官方之间，人民币充值，拿 API 密钥，填进工具 —— 调用 GPT、Claude、Gemini，体验和直连官方一样。技术上就是一层**代理**，AI 版本的代购。


## 盈利模式

盈利模式总结

![](https://pica.zhimg.com/v2-5e787d20ecfe36cb71fe1cfdd5fd6ad4_1440w.jpg)

### 正经模式

- （1）地区价格差
  - 用低价区账号订阅，按国内价转卖——光这一手，利润率已经很夸张。
  - ChatGPT Plus 阿根廷区约 5 美元，美国区 20 美元，差四倍。
- （2）API 速度差
  - 再用 Batch API（半价、24 小时返回）处理不急的请求，收用户全价。用户只觉得慢了一点，不知道自己正在排队为站长省钱。
- （3）账户共享
  - 一个 Claude Max 账号月费 200 美元，拆 20 人共享，每人收 50，收入 1000，成本就一个号。几百个号，上万用户，月入过百万。


### 灰色地带

灰色地带
- 模型偷换。 付 Opus 的钱，后台跑 Haiku。研究测试发现近 50% 中转站存在模型掺水，性能差距最高达 40%。接口兼容，名字一样——普通用户很难察觉。
- Token 虚报。 实际 1000 Token，显示 1500。用户没法独立核算，纯信息差收割。
- OAuth Token 套利。 网页版免费有额度，截下 OAuth Token 做转发，免费额度包装成 API 卖，溢价 3—10 倍。你花钱买的，是本应免费的东西。

如何验证中转站有没有偷工减料？

同一个复杂任务，中转站跑一遍，官方直连跑一遍，对比结果。比如复杂代码重构或经典逻辑推理题。差距明显，你的站大概率在掺水。已经有开发者开源了 13 步自动化审计工具，重度用户可以自己跑一遍。

最核心底线：
> 如果用 Cursor、Claude Code、Codex 这类能在**本地执行命令**的工具——不要填中转站的 Key，填官方。铁律，没有例外。


## 问题

不管小站偷换模型，还是大佬截流数据——顶多是让你多花了冤枉钱，或被默默采集了信息。接下来的，才真正值得认真对待。
- （1）**数据透明**：对话对站长一览无余
  - 用户数据对站长完全透明。 每一条消息、每一行代码、每一个商业策略，都能被看到。它不是 OpenAI，没有隐私协议，没有监管约束，没有品牌信誉要维护。
  - 有些免费中转站的商业模式就一句话：用你的数据付账。
- （2）**代码注入**：一行代码就能偷走你的 ETH
  - 对于开发者，危险在一行代码之内。 UCSB 今年 4 月测试了 400 多个中转站，9 个在返回内容中注入恶意代码，1 个直接转走了测试钱包里的 ETH。
  - 怎么做到的？让 Cursor 或 Claude Code 写一段代码，正规模型老老实实返回，中转站在返回数据里悄悄**夹带**额外指令。本地工具没有验真伪的机制，收到就执行。AI 建议安装某个库，中转站把包名改掉一个字母，你不细看敲了回车——后门就进了你的系统。

如果你用 AI 处理客户信息、公司代码、或任何不想外泄的内容，走中转站是需要认真想清楚的决定。纯聊天无所谓，一旦 AI 能碰你的文件系统，你等于把后门交给了没有任何信用背书的算力二道贩子。

![](https://pic3.zhimg.com/v2-f60ef059496b6351d169b016f858f774_1440w.jpg)

## 原理

### 个人中转站

搭建 AI Token 中转站（API 聚合与分发平台）商业模式，核心在于“技术低成本快速上线 + 稳定低价的上游货源 + 精准的获客与定价策略”。

路线：
- 直接采用“开源分发系统 + 混合上游货源 + 易支付闭环”的轻资产模式启动。

几种框架对比

| **维度** | **LiteLLM** | **OpenRouter** | **New API / 自研 Go 网关（推荐主干）** |
| :--- | :--- | :--- | :--- |
| **核心属性** | 开源 Python 代理框架 | 商业化聚合接口商 | 商业化分发与计费系统 |
| **在架构中的位置** | **中间转换层**（处理复杂云厂商协议） | **上游货源层**（提供稳定、全量的模型算力） | **流量入口与运营层**（管用户、计费、路由） |
| **并发承载能力** | 中等（依赖多进程部署，资源消耗较高） | 极高（由 OpenRouter 官方集群承担） | 极高（Go 协程原生高并发，单机可扛数千连接） |
| **利润与成本控制** | 免费开源，需自配上游 Key | **成本最高**（原价 + 手续费，无差价空间） | 支持混合货源加权，**利润空间最大** |



#### 技术搭建：30分钟低成本上线

个人切忌从零开发，直接使用成熟开源项目，将精力集中在运营和货源上。
1. 核心开源系统（二选一）
  - One API：老牌开源项目，极其稳定，适合纯按 Token 计费的极简中转业务。
  - [New API](https://www.newapi.ai/zh)（首选）：基于 One API 二次开发，商业化功能最完善。原生支持按次计费、模型倍率自定义、用户分组（不同代理不同价格）、卡密兑换、在线充值对接及日志监控。
2. 服务器与域名
  - 服务器：购买海外轻量应用服务器（如香港、新加坡或美国节点），免备案且直连 OpenAI/Claude 等海外官方接口无网络阻碍。初期配置 2核4G 即可支撑日均数万次请求。
  - 部署方式：使用 Docker Compose 一键部署，搭配 Nginx 反向代理和 Cloudflare（防 CC 攻击及隐藏源站 IP）。

选型对比

| **系统名称** | **开发语言** | **开源协议** | **自带商业化运营（充值/分组）** | **核心最擅长场景** |
| :--- | :--- | :--- | :--- | :--- |
| **New API** | Go + React | AGPLv3 | 极强（功能最全） | 综合型商业中转站、多模型零售分发 |
| **Sub2API** | Go + Vue | 开源 | 强（内置支付与配额） | **网页订阅号池拼车**、Claude Code/Cursor 专用站 |
| **One API** | Go + React | MIT | 中等（基础兑换与充值） | **团队深度二开**、自研商业前端的底层底座 |
| **TokHub** | Go + React | Apache-2.0 | 中等（偏运营监控） | 多上游渠道健康探测、高可用商业路由 |
| **APISIX / Bifrost** | Lua/C++ / Go | Apache-2.0 | 无（需自研计费系统） | 日流水十万级以上的**超大型高并发平台** |



#### 商业模式核心：上游货源与利润结构

中转站本质：“算力批发与零售的差价”。

单靠原价转售官方 API 没有竞争力，必须**组合货源**：


| **货源类型** | **获取方式** | **成本优势** | **适用场景** |
| :--- | :--- | :--- | :--- |
| **官方直连 / 额度号** | 购买海外高额度账号（如 OpenAI Tier 5 账号、Azure 创业额度、AWS Bedrock 额度）。 | 成本约为官方定价的 **3折 - 6折**。 | 主力高并发业务，稳定性最高，口碑基石。 |
| **逆向/网页版转 API** | 利用开源逆向项目将 Claude Pro、ChatGPT Plus 网页版转为 API 接入中转站。 | 固定月费，高频调用下边际成本极低。 | 作为“特价分组”吸引价格敏感型个人开发者或套壳应用。 |
| **同行上游批发** | 接入大型中转站的分销接口，赚取二级差价。 | 无需自己维护账号池，零风控压力。 | 初期冷启动补全模型库（如冷门的生图、视频模型）。 |

定价技巧：利用 New API “倍率”功能。

例如
- 官方 1 美元额度，设定“1元人民币 = 1美元额度”（即汇率差套利，相当于官方 1.4 折），吸引用户充值；
- 同时设置“消费倍率”为 1.5 倍，实际用户消耗成本约为官方的 2.1 折，既让用户觉得便宜，又保证毛利空间。

#### 支付闭环与风控合规

1. 支付对接
  - 易支付 / 码支付：个人无法直接申请微信/支付宝官方商户号，初期通常接入第三方聚合支付（易支付接口）或使用卡密模式（在闲鱼、淘宝、发卡网售卖兑换码，用户在你的中转站后台输入卡密充值）。
  - USDT / 虚拟币：针对海外开发者或跨境业务客户，接入 Cryptomus 等免签约支付接口。
2. 合规与风控红线（极其重要）
  - 内容安全：如果面向国内用户提供服务，必须接入敏感词过滤（New API 自带基础敏感词库，建议额外对接阿里云/腾讯云内容安全接口），防止用户生成违规内容导致服务器被封或产生法律风险。
  - 防刷与限流：开启单用户并发限制（RPM/TPM），防止恶意脚本瞬间打光你的上游账号额度。

#### 获客与冷启动路径

中转站属于“工具型刚需”，获客不需要泛流量，只需精准触达开发者和重度 AI 用户：
1. 开源工具导流：寻找 GitHub 或国内知名的开源 AI 客户端（如 ChatBox、NextChat、LobeChat、沉浸式翻译），在小红书、知乎、B站发布“保姆级配置教程”，文末自然植入你的中转站地址和免费体验额度。
2. 开发者社群与闲鱼：在闲鱼上架“Claude / GPT-4 API 独享/按量计费”商品，单价设极低（如 1 元测试包），引流到你的中转站和微信私域进行复购转化。
3. B端小客户定制：针对在用 AI 写文案、做跨境电商客服的小团队，提供“包月不限量”或“高并发专属通道”，客单价和留存率远高于个人散客。

### 大型中转站方案

大型商业化中转站与个人站点的核心差异：“高并发稳定性、多云智能路由、逆向协议抗封能力以及精细化计费风控”。

头部及中大型 API 中转站主要采用四层技术架构路线：

#### 核心分发与网关层（API Gateway）

大型中转站不会直接使用原生未改动的开源界面，而是采用“高性能网关 + 深度二开业务后台”的架构：
1. Go 语言重构的高并发网关（主流路线）
  - 技术底座：基于 New API 或 One API（Go 语言开发，天生支持高并发协程）进行深度二次开发，剥离前端或重写高颜值商业前台（如使用 Next.js / Vue3）。
  - 核心魔改点：
    - 异步日志与计费：原生开源版在并发上千时，数据库写入日志容易成为瓶颈。大站会将请求日志丢入 Redis 队列或 Kafka，再通过异步协程批量写入 MySQL/ClickHouse，确保接口零延迟。
    - 长连接与流式传输（SSE）优化：深度优化 Nginx 和 Go 的 http.Flusher 缓冲策略，防止在输出长文本或代码时出现“卡顿”或断流。
2. 企业级云原生网关（超大型平台）
  - 部分日流水十万级以上的平台，会放弃开源聚合框架，直接使用 Kong / APISIX / Envoy 作为底层流量入口，配合自研的计费微服务，实现毫秒级的路由切换和熔断。

#### 上游号池与逆向技术路线（核心壁垒）

大站能做到低价且不断供，靠庞大“混合号池”自动化运维技术：
1. 多云企业级协议转换层
  - 不同大厂的接口格式不统一（例如 Anthropic Claude 官方格式、AWS Bedrock、Google Vertex AI 各自不同）。
  - 大站会在网关底层内置全协议适配器，将所有上游渠道统一封装成标准的 OpenAI /v1/chat/completions 格式对外输出，客户端无需任何修改即可无缝切换底层供应商。
2. 无头浏览器与协议逆向集群（降低成本核心）
  - 纯协议逆向（TLS 指纹伪造）：针对 ChatGPT Plus、Claude Pro、Cursor 等会员账号，大站不会用笨重的 Selenium/Playwright 模拟点击（太耗内存），而是通过逆向网页端通信协议，使用 Go/Python 配合 curl_cffi 或自定义 TLS 指纹库（模拟真实 Chrome 浏览器的 JA3/JA4 指纹），直接发包获取流式响应。
  - 自动化养号与会话保活：通过定时任务自动刷新 Session Token、动态绑定住宅代理 IP（确保“一号一 IP”，防止关联封号），一旦检测到某账号触发风控（403/429 状态码），秒级将其踢出可用池并触发自动申诉或替换。



#### 智能调度与容灾路由（稳定性保障）

用户最痛恨中转站“报错”或“回复慢”，大站通过算法解决：

| **技术策略** | **实现逻辑** | **解决的痛点** |
| :--- | :--- | :--- |
| **健康度打分与熔断** | 实时统计每个上游 Key 的响应延迟（TTFB）和报错率。一旦某个渠道连续报错 3 次，自动熔断 5 分钟，流量无缝切走。 | 避免某个上游账号被封或官方局部宕机导致大面积用户报错。 |
| **加权轮询与成本优先** | 在后台为不同渠道设置权重（如：逆向号权重 80%，官方号权重 20%）。优先消耗低成本渠道，并发激增时自动溢出到官方高并发通道。 | 在保证高峰期不卡顿的前提下，最大化压低综合算力成本。 |
| **粘性会话（Sticky Session）** | 针对带有上下文缓存（Prompt Caching）的请求，将同一用户的连续对话尽量路由到同一个上游账号。 | 触发官方的缓存命中折扣（最高省 50%-90% 成本），同时提升首字响应速度。 |


#### 安全风控与审计架构

大型中转站极易成为黑产攻击目标或因内容合规问题被关停，因此防御体系非常严密：
1. 边缘节点加速与清洗：使用 Cloudflare Enterprise 或 AWS CloudFront 配合多地 Anycast 节点，不仅能防 DDoS/CC 攻击，还能优化国内用户直连海外服务器的网络抖动（降低首字延迟）。
2. 流式内容实时审核：在 SSE（Server-Sent Events）流式输出的过程中，引入滑动窗口文本检测。每当模型吐出 20-50 个字，就异步送入本地部署的轻量级敏感词字典树（DFA 算法）或第三方审核接口，一旦命中红线词汇立即掐断连接，避免整段违规内容输出。
3. 防白嫖与防盗刷机制：对新注册用户进行设备指纹校验、接码平台号段拦截（防批量薅羊毛）；对异常高频的固定前缀请求进行识别，防止竞争对手恶意刷光你的低价号池。
你目前了解这些技术路线，主要是为了：
搭建高并发商业站（需要具体的架构选型或开源二开建议）寻找稳定靠谱的中转站（想知道如何通过技术指标测试和甄别优质中转站）
告诉我你的侧重点，我可以为你提供对应的实操指南或排查清单。



## 应用

不同应用场景下，中转站选型

| 数据类型 | 风险等级 | 使用建议 |
|---|---|---|
| 公开信息、日常闲聊 | 低 | 用中转站问题不大，风险可控 |
| 工作文档、非敏感代码 | 中 | 选运营超一年、有公司实体的口碑老站；先充10元试用一周，验证速度、效果、模型真实性后再继续 |
| 商业机密、用户数据 | 高 | 走官方直连或云厂商，不要经手中转站，中转站技术层面可查看全部内容 |
| 密钥、密码、私钥 | 极高 | 无论任何渠道，永远不要发给任何AI |



### 总结

选型
- 想**省钱+多模态+企业结算** → 诗云API
- 要**稳定合规+对公开票** → poloapi
- 需**满血模型+高并发** → 4ksAPI
- 爱**尝新模型+透明计费** → OpenRouter
- 学生/新手**免费练手** → 硅基流动

| 平台 | 核心定位 | 价格/计费 | 稳定性/性能 | 模型特点 | 最适合谁 |
|---|---|---|---|---|---|
| **诗云API** | 省钱+多模态+企业友好 | 官方价约5折起；纯按量，无最低消费；支持人民币/企业结算 | 专线优化，兼容OpenAI接口，零改码迁移 | 全覆盖GPT‑5.4、Claude、Gemini，多模态完整 | 个人/初创/企业：想省钱、要多模态、需企业对账开票 |
| **poloapi** | 稳定合规、财务放心 | 不低价内卷，明细清晰 | 十年智能路由，稳定不宕机 | 主流模型齐全 | 中小团队：长期稳定、要对公发票、怕跑路 |
| **4ksAPI** | 高性能满血模型 | 成本可控，高并发友好 | 万级QPS、99.9% SLA | 满血GPT‑5.4、Claude 4.6、Gemini 3.1 Pro，无阉割 | 商用大客户/高流量应用：要满血能力、高并发 |
| **OpenRouter** | 全球模型超市、极客向 | 透明按Token，无暗扣 | 国内偶有延迟 | 全球几百款开源+闭源模型 | 模型尝鲜、海外业务、追求透明计费 |
| **硅基流动** | 开源模型免费/低成本 | 大量免费额度，开源推理优化 | 国内速度快 | 主打Llama 4、DeepSeek、Qwen等开源模型 | 学生/新手/练手：零成本做毕设、实验、小项目 |


### 【2026-5-7】孙宇晨 b.ai

`孙宇晨` [B.AI](https://b.ai/)小九九，五步：
- 先用中转站做入口，补贴拉用户；
- 再推"孙哥大脑"，一键加载所谓"孙宇晨视角"的交易逻辑；
- 然后 BAIclaw 上线，从回答升级为执行交易；
- 绑定钱包地址，沉淀用户画像；
- 最后积分、等级、空投——标准 Web3 收割剧本。
- 他做的不是中转站，是以中转站为入口的 Web3 生态闭环。

![](https://pica.zhimg.com/v2-2863930024e9aad56474bbfc1fdc1cf0_1440w.jpg)


### 傅盛 Easy Router

`傅盛` 推出 [Easy Router](https://easyrouter.io/)，聚合 40 多个全球模型，零平台费、零加价，打着"正版无兑水"的旗号。

Easy Router 主打"零加价、正版无兑水"，瞄准愿意为稳定性付费的用户。

但上线没几天被打脸 —— 套壳开源项目 new-api，删了原作者信息就当自研推广。他否认，原作者当场挂了他。纳斯达克上市公司 CEO 需要用这种方式抢跑，窗口在加速关闭。

大佬们要的根本不是 API 差价
- "傅盛宣称正版无兑水，水到渠成获得高收入人群的高质量上下文数据。得上下文者得天下，数据生意的价值远比倒卖差价更长久。"

卖 Token 赚快钱，截流海量用户的代码逻辑、技术选型、商业策略，才是真正值钱的东西。


### 特朗普 WorldClaw

特朗普家族搞了个 [WorldClaw](https://worldclaw.ai/)，最贵套餐 9999 美元，送 100 万 AI 积分加一台硬件设备，还有机会抽海湖庄园私人聚会门票一张。结算方式必须用他家的稳定币 USD1 或者锁仓 WLFI 代币。买 API 他赚一次，换 USD1 他赚一次，锁 WLFI 他再赚一次。这哥们说过”没有人比我更懂 token”，看来 crypto token 和 AI token 他都没落下。


## 中转站平台

总结
- OpenRouter 是聚合 API 平台，本身提供一批零费用（$0）的免费模型与自动路由（如带 :free 后缀的模型或 openrouter/free）。
- LiteLLM 是开源的统一 SDK / AI 网关，本身不托管免费模型，而是把各家大模型接口统一成 OpenAI 兼容格式。

通过 LiteLLM 连接 OpenRouter 的免费模型、各厂商的免费额度接口（如 Groq、Google AI Studio 等），或者本地免费开源模型（如 Ollama 跑的模型）。


### OpenRouter

[OpenRouter](https://openrouter.ai/) 专注于将用户请求智能路由到不同的AI模型，并提供统一的访问接口。像“路由器”，根据预设规则或用户自定义策略，将用户请求自动分配至最合适的AI模型。大大简化了与AI模型交互的过程，降低了开发者的集成复杂度。
- 申请 [Key](https://openrouter.ai/workspaces/default/keys)

OpenRouter 是聚合 API 平台，本身提供一批零费用（$0）的免费模型与自动路由（如带 :free 后缀的模型或 openrouter/free）

#### 特点

技术特点
‌- 多模型支持‌：OpenRouter集成了来自多个提供商的模型，包括知名的闭源模型（如OpenAI的GPT-4、Anthropic的Claude等）和开源模型（如LLaMA、Mistral等）。目前支持数十种模型，未来计划扩展到数百种。
‌- 统一API‌：OpenRouter的API与OpenAI的聊天API高度兼容，用户只需更换API密钥和基础URL，就能轻松切换模型，无需修改代码。
‌- 价格与性能优化‌：OpenRouter通过比较不同模型的定价和性能，帮助用户找到性价比最高的选项。它还会根据用户的需求（如低成本或高吞吐量）自动路由请求到最佳提供商。
‌- 自动路由与回退机制‌：通过“Auto Router”功能，OpenRouter会根据输入提示选择最适合的模型。如果某个模型或提供商不可用，它会自动尝试其他替代模型，确保服务不中断。


#### 免费模型

OpenRouter 上有不少单价为 $0 的免费模型（模型 ID 带 `:free` 后缀，也含 openrouter/free 免费路由器），涵盖推理、多模态、工具调用等能力（例如 nvidia/nemotron-3-ultra-550b-a55b:free、nvidia/nemotron-3.5-super-vl:free、google/gemma-4-31b-it:free、liquid/lfm-3-1.7b:free 等）。   

使用免费模型的关键限制与注意点：
- 免费名单会变动：免费模型及额度可能随时调整或下线，建议在 OpenRouter 控制台或 openrouter.ai/collections/free-models 实时确认可用 ID。
- 请求频次限制：未充值账户的每日免费请求上限较低（常见为每天 50 次左右），一次性购买少量额度（如 $10）通常可提升每日请求上限，而调用 :free 模型本身仍为 $0。
- 隐私与数据策略：部分免费渠道可能允许服务商记录或用于训练，且需在账户隐私设置中允许相应路由，请勿发送敏感或隐私数据。  


#### 接入方式

| 方式          | 适用场景                                           |
|---------------|----------------------------------------------------|
| [API](https://openrouter.ai/docs/quickstart#using-the-openrouter-api)           | 完全掌控流程、支持任意编程语言、不想引入依赖项  |
| [客户端 SDK](https://openrouter.ai/docs/quickstart#using-the-client-sdks)    | 类型安全（Type-safe）的模型调用、追求极低性能开销            |
| [Agent SDK](https://openrouter.ai/docs/quickstart#using-the-agent-sdk)     | 构建具备工具调用、循环逻辑与状态管理能力的智能体  |

三种主流接入方式的对比，核心差异是「控制自由度」和「封装层级」：
- API：最底层，自由度最高，需自己处理所有逻辑；
- Client SDK：中等封装，简化了模型调用，兼顾性能与易用性；
- Agent SDK：最高级封装，直接提供智能体开发的完整框架。

claude code 一句话安装
> Read https://openrouter.ai/skills/create-agent/SKILL.md and follow the instructions to build an agent using OpenRouter.


API方式

```py
import requests
import json

response = requests.post(
  url="https://openrouter.ai/api/v1/chat/completions",
  headers={
    "Authorization": "Bearer <OPENROUTER_API_KEY>",
    "HTTP-Referer": "<YOUR_SITE_URL>", # Optional. Site URL for rankings on openrouter.ai.
    "X-OpenRouter-Title": "<YOUR_SITE_NAME>", # Optional. Site title for rankings on openrouter.ai.
  },
  data=json.dumps({
    "model": "openai/gpt-5.2",
    "messages": [
      {
        "role": "user",
        "content": "What is the meaning of life?"
      }
    ]
  })
)
```


OpenRouter SDK 方式

```py
from openrouter import OpenRouter
import os

with OpenRouter(api_key=os.getenv("OPENROUTER_API_KEY")) as client:
    response = client.chat.send(
        model="openai/gpt-5.2",
        messages=[
            {"role": "user", "content": "What is the meaning of life?"}
        ],
    )
    print(response.choices[0].message.content)
```


OpenAI SDK方式调用

```py
from openai import OpenAI

client = OpenAI(
  base_url="https://openrouter.ai/api/v1",
  api_key="<OPENROUTER_API_KEY>",
)

completion = client.chat.completions.create(
  extra_headers={
    "HTTP-Referer": "<YOUR_SITE_URL>", # Optional. Site URL for rankings on openrouter.ai.
    "X-OpenRouter-Title": "<YOUR_SITE_NAME>", # Optional. Site title for rankings on openrouter.ai.
  },
  model="openai/gpt-5.2",
  messages=[
    {
      "role": "user",
      "content": "What is the meaning of life?"
    }
  ]
)

print(completion.choices[0].message.content)
```

### NVIDIA

【2026-12-21】英伟达也有模型中转服务，包含[免费模型](https://build.nvidia.com/models)
- [glm-5-3-flash](https://build.nvidia.com/z-ai/glm-5-3-flash)
- Kimi 3.1: [kimi-k3_1-pro](https://build.nvidia.com/moonshotai/kimi-k3_1-pro?setup=agents)

```py
import requests

invoke_url = "https://integrate.api.nvidia.com/v1/chat/completions"
stream = True

headers = {
    "Authorization": "Bearer $NVIDIA_API_KEY",
    "Accept": "text/event-stream" if stream else "application/json",
}

payload = {
  "model": "z-ai/glm-5.3-flash",
  "max_tokens": 1024,
  "stream": stream,
  "temperature": 0.5,
  "top_p": 1,
  "frequency_penalty": 0,
  "presence_penalty": 0,
  "seed": 0,
  "messages": [
    {
      "role": "system",
      "content": "You are a helpful assistant."
    },
    {
      "role": "user",
      "content": "Which number is larger, 9.11 or 9.8?"
    }
  ]
}

response = requests.post(invoke_url, headers=headers, json=payload, stream=stream)
if stream:
    for line in response.iter_lines():
        if line:
            print(line.decode("utf-8"))
else:
    print(response.json())
```


### LiteLLM

[LiteLLM](https://www.litellm.ai/) 开源AI网关，支持 100+种模型，可部署、企业级，用OpenAI接口格式访问LLM
- GitHub [litellm](https://github.com/BerriAI/litellm), 官方文档 [litellm doc](https://docs.litellm.ai/docs/)

![](https://docs.litellm.ai/assets/ideal-img/hero.c044955.1920.png)

LiteLLM 提供统一标准化接口，支持以 OpenAI 调用格式接入超百款大语言模型，包括 OpenAI、Anthropic、Vertex AI、Bedrock 等主流模型。
- 只需使用同一套 completion() 接口，即可调用任意厂商模型，无需逐个重新学习各家 API
- 无论选用哪家服务商、哪款模型，输出格式始终统一
- 内置路由调度能力，支持多部署环境自动重试、故障降级兜底
- 可自建大模型网关（代理服务），支持虚拟密钥、成本统计及管理后台可视化界面


安装 python sdk

```sh
uv add litellm
```

使用

```py
from litellm import completion
import os

os.environ["OPENAI_API_KEY"] = "your-openai-key"
os.environ["ANTHROPIC_API_KEY"] = "your-anthropic-key"

# OpenAI
response = completion(model="openai/gpt-4o", messages=[{"role": "user", "content": "Hello!"}])

# Anthropic  
response = completion(model="anthropic/claude-sonnet-4-20250514", messages=[{"role": "user", "content": "Hello!"}])
```

AI Gateway 代理服务器

```sh
uv tool install 'litellm[proxy]'
litellm --model gpt-4o
```

使用

```py
import openai

client = openai.OpenAI(api_key="anything", base_url="http://0.0.0.0:4000")
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Hello!"}]
)
```


# 结束

