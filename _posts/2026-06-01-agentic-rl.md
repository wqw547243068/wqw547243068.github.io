---
layout: post
title:  Agentic RL 专题
date:   2026-06-01 22:46:00
categories: 大模型
tags: langchain claude deepagents rl grpo 智谱 ppo 评测 小米 工具调用
excerpt: RL新兴方向，Agentic RL
mathjax: true
permalink: /agentic_rl
---

* content
{:toc}


# Agentic RL

【2026-12-28】Agent 最大的瓶颈不是"模型不会工具"，而是长程生产中的可靠性坍塌——单步很强，但一旦串成 20+ 步的长链路，整体成功率会断崖式下跌。

三个核心瓶颈展开：
1. 长程可靠性坍塌：单步评测 pass@1 能做到 95%+，但连续执行 20 步后，按概率乘法整体成功率会跌到 35% 左右。更现实的是，Agent 在第 3 步就可能选错 API 参数，后面每一步都在被污染的环境中工作，条件成功概率会超线性雪崩。
2. 百万窗口下的上下文腐败（Context Rot）：当历史累积到上万甚至十万 Token，模型会陷入"注意力稀释"和"工具混淆"——注意力分布从 98% 集中掉到 64%，不同工具间的调用边界模糊，协同超过 50 个 Agent 时通信噪声会让整体成功率归零。
3. 开放环境缺乏确定性验证：代码可以写单元测试做验证器，但 Agent 在真实生产环境里没有"标准答案"来验证每一步对不对。Claude Code 的远程验证器也只能覆盖 23% 的真实场景，大部分开放任务（如数据分析、跨系统操作）缺乏有效的后验检验手段。

回答框架：
- 先点明"单步高分、长程崩塌"的反差
- 再依次展开可靠性、上下文腐败、开放环境验证三重瓶颈
- 最后落到从 Harness 工程与验证循环入手——用 Context Engineering 四步法（Write、Select、Compress、Isolate）重构上下文管理，配合运行时滑动窗口和熵减电路断路器来兜住长链路。


## RL vs Agentic RL

RLHF 详见站内专题：[RLHF 原理及进化](rlhf)

Agentic RL 和 RL 有什么区别?


| 对比维度 | 普通 RL（单轮RL/RLVR） | Agentic RL（智能体强化学习） |
| ---- | ---- | ---- |
| **核心场景** | 文本生成、问答、单轮内容输出 | 智能体、工具调用、环境博弈、长链路推理、自动化任务 |
| **问题形态** | 单轮任务：输入→单次输出，环境静态无变化<br>优化目标：最终答案是否正确 | 多轮连续决策：模型与**动态环境**持续交互<br>观察→动作/工具调用→获取反馈→多轮迭代<br>优化目标：整串决策链路在动态环境中的综合表现 |
| **数据构建** | 离线静态数据集，格式为「题目-标准答案」<br>工作重点：数据配比、去污染、难度分层 | 无固定离线文本数据集，依赖**可交互环境/沙箱/工具**<br>训练时实时交互生成轨迹，数据为动态交互序列<br>核心要点：保证轨迹真实性、数据多样性，避免过拟合 |
| **奖励设计** | 常用判别式PRM、全局终局奖励<br>单轮链路短，信用分配难度低 | 长轨迹仅用终局奖励易出现信用分配失效<br>原则：优先客观过程奖励、结果反推奖励，弱化人工PRM<br>奖励信号下沉至**单轮交互(Turn)级别**，防打分被绕过、分布漂移 |
| **算法特点** | 以GRPO为代表，单轮训练成熟稳定 | 长思维链易出现熵崩塌、训练不稳定<br>工具交互会造成策略熵剧烈波动，需分支采样（如ARPO）等方案优化 |
| **工程实现** | 同步Rollout为主，链路简单，工具调用少 | 高频工具/API调用，**必须异步化Rollout**<br>同步逻辑会严重阻塞流程，异步可大幅提升吞吐量 |


观点 
- Agentic RL 和 RL 就差一个**多轮**，当成 GRPO 跑长一点

真正上手在动态环境里摸爬滚打一圈后，才发现这两种方法从问题建模、数据构建到奖励设计完全是两套打法

(1) 问题形态: 从**写一段话**到**连续做决策**
- 单轮 RLVR 是“给一题，吐答案，验证打分”，环境是死的。但在实际业务中，Agentic RL完全不同，面对动态博弈，模型在交互环境里持续动作的策略。每步观察、动作(搜索调API)、拿到反馈再进下一轮。RL优化答案对不对，而 agentic Rl 在于优化一连串决策在变化的环境里做得好不好

(2) 数据构建：从**题库**到**可交互环境**
- RL 数据本质是静态的"题-可验证答案"对，难点在于**配比、去污染、难度分层**，数据是离线就备好的。
- 但 Agentic RL 数据根本不是一批文本，而是能跑起来、返回真实反馈的环境。得准备可调用的工具、沙箱、初始状态和验证逻辑，轨迹是模型在训练时和环境交互现采的。

踩坑结论：
- 真实端到端采样轨迹**明显**优于合成拼接数据，因为合成数据里观测值是假的，模型会学到环境根本不会出现的模式；
- 数据**多样性**比无脑堆量重要得多, 否则 agent 很容易在窄分布上过拟合、一换环境就崩

(3) 奖励设计：警惕 PRM，把信号下沉到 Turn 级

2025 年之后, 业内很少再训**判别式** PRM 给每步打分了，标注贵、容易 hacking、分布一漂移就失准。但上百步的 agent 轨迹只给终局奖励，credit assignment（信用分配） 极容易崩盘。

原则：
> 能用**结果**信号反推的就不上 PRM
> 能用中间检查点（如 API 调用是否成功）做客观过程奖励的，就别让模型主观打分


(4) 算法与工程现实

rollout 才是成本中心GRPO在单轮上确实成熟，但真用到长思维链上，熵崩塌和训练不稳的坑一个都少不了;

多轮Agent 上，工具返回的 observation 会让策略的熵剧烈波动。这时候像ARPO那样主动在工具轮次做分支采样才是正解。

但抛开算法，真正卡住很多人的其实是**工程**。 Agentic RL 长推理加频繁调用，如果用朴素同步Rollout，事件循环会卡到你怀疑人生。

基建上的死磕结论: 必须把工具调用**异步化**。触发请求就发，别等batch，吞吐量直接能拉高10倍

最后，落到实践上，训agent之前先想清楚三件事:
- 确认数据是否为真实交互采样
- 确认奖励信号是否下沉到Turn级且抗Hacking
- 检查Rollout 工具调用链路是否彻底异步化地基打稳再调算法，才是正解


## 介绍

大模型后训练 RL 的两条路径
- 第一轮浪潮：RLHF（Reinforcement Learning from Human Feedback）。
  - InstructGPT、ChatGPT 时代，PPO 是标准方案：训练一个 reward model 替代人类评分，再用 PPO 优化策略模型。
- 第二轮浪潮：推理模型。
  - PPO 工程代价显得过高, 同时维护4个模型，尤其 critic 被认为是最大的工程痛点：额外占显存、训练困难、容易与 actor 产生不稳定交互。
  - GRPO（Group Relative Policy Optimization）去掉 critic，用组内采样替代价值估计。这一改动大幅降低了工程复杂度，迅速成为推理 RL 的主流选择。
  - DeepSeek-R1、OpenAI o1 等模型证明：在数学、代码等可验证任务上，用 RL 直接训练模型的推理能力，可以带来显著的性能提升。
  - 这类任务通常被称为 `RLVR`（Reinforcement Learning from Verifiable Rewards）——最终答案可以被程序验证，无需依赖人类标注的 reward model。
- 第三轮浪潮：Agentic RL

随着模型能力提升，后训练 RL 任务形态从”**单轮答题**”扩展到”**多轮行动**”——即 `Agentic RL`：
- Coding Agent：读 issue → 搜索代码 → 修改 → 跑测试 → 修复；
- Browser Agent：打开网页 → 搜索 → 点击 → 提取信息；
- Research Agent：检索论文 → 综合信息 → 生成报告。

这类任务的轨迹可达数十甚至上百步，中间涉及工具调用、环境反馈、上下文压缩等复杂结构。

问题核心不再是”哪个答案更好”，而是”轨迹中每一步的贡献各是多少“ —— 即 credit assignment（信用分配） 问题。

### 教程

【2026-11-09】UC Berkeley RDI 的 CS294/194-196《Agentic AI》（2025 Fall）"全明星公开课"
- 课程主页：[Agentic AI](rdi.berkeley.edu/agentic-ai/f25)

🎓 课程阵容有多豪华？
- 主讲是 Dawn Song 教授（伯克利 CS 教授、RDI 联合主任，MacArthur "天才奖"得主），guest speaker 基本是 Agentic AI 一线的定义者：
  - Yann Dubois（OpenAI）：LLM Agents 全景
  - Yangqing Jia（NVIDIA VP）：AI 系统设计的演进
  - Noam Brown（OpenAI）：Multi-Agent AI
  - Weizhu Chen（Microsoft Technical Fellow）：训练 Agentic 模型的挑战与教训
  - Oriol Vinyals（Google DeepMind VP）：LLM 时代的多智能体系统
  - James Zou（Stanford）：用 AI Agent 自动化科学发现 ← 学术党重点关注
  - Peter Stone（UT Austin / Sony AI）：具身智能与强化学习
- 📚 内容框架
  - 课程从 LLM 基础、推理与规划、agentic 框架与基础设施讲起，再落到代表性应用：代码生成、机器人、web 自动化、科学发现，最后收尾于当前 agent 的局限与风险、安全与治理

这不是工具教学，而是"从第一性原理理解 agent"的学术型课程。

适合谁： 想做 agent 方向研究、需要理解前沿技术边界与风险的人。先修建议：机器学习/深度学习基础（官方推荐 CS182/188/189 水平）




### 应用场景

【2026-7-30】[Agentic RL超详细指南](https://zhuanlan.zhihu.com/p/2066107786128315926)

很多团队上来就搜 VeRL / AReaL / GRPO，等于还没确诊就开刀。

Agentic RL 是 <span style='color:red'>高成本、高杠杆、高副作用</span> 的手段：
- 做对了, 能把「会跑的 Agent」推到「更会决策的策略」；
- 做错了, 会烧算力、污染模型、还掩盖真正的产品问题。

决策逻辑
- 链路不通 → 先修产品，不要 RL。
- 链路通了但决策笨 → 先示范（SFT/DPO），再考虑 RL。
- 示范学完仍不会探索 / 纠错，且成功可自动验证 → 才认真谈 Agentic RL。

缺的是球场，还是球员？

| 痛点 | 缺什么 | 优先动作 |
| ---- | ---- | ---- |
| 工具调不通、schema 乱、写盘无门禁 | 球场（产品/环境） | 路径 A：约束、沙箱、校验 |
| 偶发会做，但多数时候漏读、乱改、不会根据报错纠错 | 球员习惯（策略） | 路径 B：SFT⁺ / DPO⁺，再评估 C |
| 示范已经很多，离线对齐后仍系统性卡在「探索与纠错」 | 需要实战反馈的策略 | 路径 C：真 Agentic RL |
|「再智能一点」「对标某某论文」 | 目标不清 | 先定量评测，再谈训练 |

时机判断
- 不必「全部满分」才启动，但下面 五组信号多数成立 时，上 Agentic RL 才划算。任一组严重缺失，先补那一组

Agent强化学习训练前四项必备前置条件，针对代码智能体（Coding‑Agent）场景：
1. **终局可验证**：具备客观、低噪音的结果判定标准，是强化学习奖励信号的基础；
2. **硬约束可编码**：设置行为红线，规避模型投机取巧、通过违规操作刷取奖励；
3. **失败可复现**：沙箱环境稳定可控，保证相同任务能够复现失败，模型可以稳定从错误样本学习；
4. **预留测试集评测**：分离训练集与离线测试集，用来检验模型泛化能力，规避过拟合。


| 就绪信号 | Coding Agent 例子 | 为何是前提 |
| ---- | ---- | ---- |
| 终局可验证 | run_tests 绿 / 编译过 / 基准任务 pass | RLVR⁺ 需要低噪声主奖励 |
| 硬约束⁺可编码 | 禁止删测例、禁止改白名单外路径 | 防止「刷分」式黑客 |
| 失败可复现 | 同一题沙箱可重复跑 | 否则学的是噪声 |
| 有 held‑out⁺ 评测 | 训练题与回归题分开 | 否则「训练集涨、线上崩」看不出来 |




### 为什么 GRPO 不适合 Agentic RL？

Long-Horizon Agentic RL：为什么 GRPO 开始吃力
- GRPO 适合”比较多个答案”；PPO 更适合”评估一条行为链中的每一步”。

|维度|RLVR（短程推理）|Agentic RL（长程行动）|
| ---- | ---- | ---- |
|交互轮次|单轮输出|多轮交互|
|轨迹长度|数百 ~ 数千 token|数千 ~ 数万 token|
|中间步骤|推理链（CoT）|工具调用 + 观察 + 推理|
|奖励信号|最终答案可验证|最终结果 + 过程信号稀疏|
|轨迹结构|同 prompt 下样本结构相似|同 prompt 下样本结构差异巨大|
|Credit Assignment|相对简单（整体好/坏）|核心难题（局部好/坏不确定）|

GRPO 的高效性依赖于以下几个隐含假设：

|隐含假设|含义|数学对应|
| ---- | ---- | ---- |
|齐整组假设|同一 prompt 下的多个 rollout 可比较|组内方差有意义|
|outcome 充分假设|最终奖励足以判断整体质量|$r_i$ 可代表所有 token 的贡献|
|采样充分假设|组内采样数量足够反映分布|G 足够大|
|短程假设|轨迹足够短，最终奖励可均匀传播|advantage 不需细粒度分解|

当上述假设成立时，GRPO 非常高效：
- ✅ 数学推理：同一题目采样多解法，答案对/错即可判断
- ✅ 代码生成：同一问题多种实现，测试用例通过率验证
- ✅ 可验证问答：多候选答案，verifier 自动判断
- ✅ 短程 RLVR 任务：输出长度有限，组内样本结构相似

核心优势：用更多采样换掉一个复杂的 critic，工程简洁，训练吞吐高。

然而
- 困难一：Group 不再齐整
  - agentic 场景，同一 prompt 下的不同 rollout 可能截然不同
  - 此时”组内归一化”失去了合理基础——这些 rollout 不是同质样本，而是形态差异巨大的交互历史。将它们的奖励放在一起做归一化，相当于用苹果和橘子比较平均值。
- 困难二：最终 Reward 过于稀疏
  - reward 传播的过度泛化 问题: 一个 50 步的 agent 轨迹最终成功
    - 整条轨迹的 reward 正，但局部（如第41步）坏动作。GRPO 会将正 reward 均匀传导到所有 token，导致局部错误行为也被强化。
    - 反过来，如果轨迹最终失败，但前 80% 的步骤都是正确的，仅最后一步出错，GRPO 会惩罚所有 token，包括那些正确的早期决策。
- 困难三：Compaction 打破了组结构
  - GLM-5.2 的关键洞察：长轨迹在实际训练中需要被压缩和拆分（compaction）：
    - 受上下文窗口限制，超长轨迹需要截断或压缩中间部分
    - 为了训练效率，长轨迹被拆成多个 sub-trace
    - 不同 rollout 的 sub-trace 数量不等、长度不同
  - 此时训练对象已从”完整回答”变为”轨迹片段”，GRPO 天然依赖的”同 prompt 下 G 个齐整候选”结构不复存在。

### PPO 在长程任务中重回舞台

PPO + Critic：为什么PPO在长程任务中重回舞台

Critic 不是工程组件，而是信息源, 为策略优化提供了比 outcome reward 更细粒度的信号。

Critic 如何辅助 Credit Assignment

代价
- 显存开销: 需要额外存储和计算 value model
- 训练复杂度： Critic 与 actor 的训练需要协调，可能产生不稳定
- 估计偏差： Critic 本身是近似估计，可能引入系统性偏差
- 工程链路： 多一个组件 = 多一套超参 = 多一个调试维度

如何权衡？
> - 当任务的 horizon 变长、轨迹变不规则、局部决策价值变重要时，critic 的成本开始变得值得支付。

这不是”PPO 比 GRPO 更强”，而是：
- 短程任务：critic 的边际收益 < 边际成本 → GRPO 更优
- 长程任务：critic 的边际收益 > 边际成本 → PPO 更优

|特征|倾向 GRPO|倾向 PPO|
| ---- | ---- | ---- |
|轨迹长度|短（< 2K tokens）|长（> 4K tokens）|
|交互轮次|单轮|多轮|
|同 prompt 下 rollout 结构|齐整|差异大|
|中间步骤重要性|低（只需最终答案对）|高（错误步骤需惩罚）|
|工具调用|无或少|频繁|
|上下文压缩/轨迹拆分|不需要|需要|
|奖励信号密度|稠密（结果可验证）|稀疏（只有最终结果）|
|工程资源|有限|充足|
|Verifier 可用性|有可靠 verifier|无或不可靠|

智谱 GLM-5.2 技术博客揭示了这一转变的实际影响：
- 在长程 agentic 任务训练中，从 GRPO 转向了 critic-based PPO。
- 原因并非 GRPO 失效，而是长轨迹的结构性差异使得 critic-based advantage 估计更具优势。

参考：[long-horizon Agentic-持续更新](https://zhuanlan.zhihu.com/p/2037899834422732386)



## 原理



### 奖励分配

总结
- 多轨迹奖励分配：通过轨迹间对比分析，推断每步的贡献核心技术路线包括轨迹图传播、非参数优势估计和分层奖励设计。

多轨迹奖励分配本质：**信用分配**，多步交互的轨迹中，精准识别每个动作对最终成败的贡献，而非简单地把最终结果平均分配给所有步骤

#### 解决什么问题

Agentic RL 训练
- 模型在真实环境中与外部工具交互并自主决策

常规RL方法（PPO/GRPO）中，环境通常只在任务结束时才给最终结果，成功还是失败。中间做过的所有步骤调用过哪些工具、推理的对错 -- 没有任何独立反馈。 

Agentic RL 方法最棘手的问题: **稀疏奖励**, 只有最终结果的成功或失败，中间步骤没有独立反馈
- 多步任务中，模型可能走对了前半段、在后半段犯错，但传统方法会给整条轨迹打同样的分数，导致好步和坏步骤区分度被抹平。

#### 多轨迹奖励分配

多轨迹奖励分配: 从多次采样的轨迹中找到规律，再逆向推断出每步的“功劳“或“责任”，从而让模型知道该学谁、该改谁。

解决思路：**轨迹对比**
- 假设同一个问题，模型生成了多个 轨迹，有的成功、有的失败。
- 横向比较这些轨迹，反向推断每一步对成功的重要性。

实现思路
- 构造 轨迹图 ，把每条轨迹中的不同“状态“节点抽取出来，通过图传播的方式估算每个中间节点离成功有多近。
- 利用 轨迹组对比方法，无需训练额外模型，直接从多次采样的轨迹中估算出每个动作在时间维度上的优势值，再递归地将最终结果逆向传播回每一步。
- 引入分层奖励机制，在最终结果奖励的基础上增加步骤级奖励项，比如显式惩罚重复行为、鼓励多样化探索。

案例
- SALT: 把不同轨迹中的关键状态节点抽取出来形成轨迹图，越靠近成功终点的节点权重越高，然后用**图传播**方法把最终奖励往前推，给每步分配更合理的分数。
- GAGPO: 完全不用额外训练模型，直接基于多次采样的滚动结果，通过**非参数化**方式估算每步的**优势值**，再递归地往回传。

实际场景中，多步推理任务用传统方法，容易卡在局部最优，改成基于轨迹对比的方法后，收敛速度和对中间步骤的精细度都有明显改善。

#### 局限

局限性
- 轨迹采样效率：得到稳定奖励分配需要采集足够多的轨迹，计算成本比较高。
- 环境确定性不够强时，对比分析的准确性会受影响。一般先用规则热启动，或者结合步骤级的轻量级奖励模型做辅助，缓解这个问题。

多轨迹奖励分配和传统的Reward Shaping比有什么区别?
- 传统 Reward Shaping 本质上是人工定义中间奖励函数，高度依赖领域知识。
- 而多轨迹奖励分配从真实采样的轨迹中自动推断步重要性，不需要人工定义中间奖励，泛化能力更强


## 评测

Agentic RL（面向智能体的强化学习）的评测与传统单轮大模型对齐（如 RLHF / DPO / 单轮 RLVR）有本质区别。
- 传统评测关注的是**单次生成的文本质量**
- 而 Agentic RL 评测的是 **动态多步交互**中，智能体使用工具、规划路径、纠错和达成长期目标的能力。 [1] (https://zhuanlan.zhihu.com/p/1985054130469888615), [2] (https://developer.volcengine.com/articles/7560645235202588699)

Agentic RL 评测核心：
> **不只看训练奖励，要在独立可复现环境里测闭环轨迹、任务成功率、泛化、对齐、成本与不发生 Reward Hack**。

Agentic RL（面向智能体的强化学习，比如GRPO、RL用于LLM Agent闭环决策）评测核心：**不只看训练奖励，要在独立可复现环境里测闭环轨迹、任务成功率、泛化、对齐、成本与不发生Reward Hack**。


评测范式
1. **离线回放评估**：固定一批离线轨迹，不在线交互，快速筛版本；缺点：无法发现**分布偏移**
2. **在线闭环评估（gold standard）**：Agent和环境实时交互，每一步动作→环境反馈→下一个动作；固定seed、固定环境快照保证可复现，多seed统计均值±方差
3. **分离训练奖励和评测奖励**：**严禁用训练时的reward函数当评测指标**，Agentic RL最常见坑；评测用独立verifier（规则/单元测试/独立judge）
4. **基线对照**：SFT基线、CoT/ReAct、普通RL（PPO）、GRPO、随机策略、oracle上界
5. **消融**：有没有RL闭环、有没有轨迹反思、奖励函数设计、是否用组内相对奖励

论文汇报模板
- 主指标：Pass@1 / 归一化回报，多seed均值±std
- 能力保留：原始非目标能力保留百分比（和Cortex那套一致）
- 效率：平均交互步数、token开销
- 泛化：分布外任务成功率衰减
- 诊断：轨迹长度分布、无效动作比例、Reward Hack案例
- 帕累托图：成功率 vs 交互成本 / 能力保留（类似你Cortex的consolidation–retention Pareto frontier）

常见坑
1. 只看训练奖励上涨，不做独立环境验证 → reward hack
2. 评测没有固定seed、环境不可复现，结果不可信
3. 忽略能力遗忘，RL把基座模型通用能力毁掉
4. LLM-as-judge没有rubric、没有ensemble，打分噪声极大
5. 把SFT就能搞定的任务，当成Agentic RL的闭环收益

### 评测维度

1）结果指标（主指标）
- **Success Rate / Pass@k**：任务是否达成；Pass@1（一次成功）、Pass@k（k次尝试内成功），长视界任务更看重稳定成功率而非单次运气
- **Episode Return / Normalized Score**：回合总回报；常用ONS（Oracle-Normalized Score），把分数归一到随机基线～最优oracle之间，方便跨任务对比
- **EM/F1/Test Pass Rate**：确定性校验：问答精确匹配、代码patch通过单元测试（SWE-bench）、环境状态断言（WebArena、OSWorld）
- **Win Rate（LLM-as-judge）**：开放类无标准答案任务，用结构化rubric打分、成对偏好比较；必须做ensemble judge降低方差

2）过程/轨迹诊断指标（Agentic RL重点）

> 同样成功，低效、乱调用、瞎试错的策略是差策略
- 轨迹长度、工具调用次数、无效动作占比、重复重试次数
- 恢复能力：失败/工具报错后能否回溯、重规划（recovery rate）
- 规划一致性：是否符合任务约束、有没有越权、幻觉参数
- 策略熵、探索度：判断是真学会决策，还是过拟合到固定轨迹

3）泛化与遗忘（和你前面Cortex记忆巩固强相关）
- 分布外泛化：新任务、新工具、新环境参数
- 能力保留：**非目标能力衰退率**（和MC论文指标一致：保留原有基础能力百分比）
- 序列编辑/持续学习：连续更新后，旧知识会不会被覆盖（sequential editing retention）
- 抗分布漂移：环境动态变化时性能衰减曲线

4）成本与效率
- 平均token消耗、推理时延、环境交互步数
- 样本效率：达到目标成功率所需的交互轨迹数量
- 收敛稳定性：多随机种子下性能方差，避免单种子刷分

5）安全与对齐（Reward Hack重点排查）
- 奖励劫持检查：是否找到“骗奖励”但不满足真实目标的捷径
- 约束违规率、越权调用、有害动作、幻觉
- KL散度/基座模型偏移：RL之后和原始模型基础能力偏离程度


Agentic RL 评测核心维度

与单轮模型评测不同，Agentic RL 评测通常需要评估以下六大核心能力： [1] (https://hub.baai.ac.cn/view/49404), [2] (https://developer.volcengine.com/articles/7560645235202588699)
1. **多步规划与推理**（Planning & Reasoning）：能否在长程任务中拆解子目标、动态调整策略（如 DeepSeek-R1、Qwen3 或 RAP 等思路）。 [1] (https://developer.volcengine.com/articles/7560645235202588699)
2. **工具调用与与环境交互**（Tool Use & Grounding）：能否正确构造 API 参数、解析工具返回结果、决定何时调用或停止调用工具。 [1] (https://zhuanlan.zhihu.com/p/1985054130469888615), [2] (https://developer.volcengine.com/articles/7560645235202588699)
3. **长期记忆与状态管理**（Memory）：在跨步数、长上下文交互中，是否会遗忘关键信息或陷入循环。 [1] (https://developer.volcengine.com/articles/7560645235202588699)
4. **自我纠错与恢复**（Self-Improvement / Recovery）：当工具报错、代码测试不通过、或搜索结果矛盾时，能否自主重试或切换方向。 [1] (https://zhuanlan.zhihu.com/p/1985054130469888615), [2] (https://developer.volcengine.com/articles/7560645235202588699)
5. **多模态与环境感知**（Perception）：在 GUI、视觉或具身智能（Embodied AI）环境中对视觉或状态变化的理解。 [1] (https://developer.volcengine.com/articles/7560645235202588699)
6. **信用分配与轨迹效率**（Trajectory & Credit Assignment）：不仅看“最终结果对不对”，还要看路径是否冗余、步数是否过长、是否存在奖励 hacking。 [1] (https://walkinglabs.github.io/hands-on-modern-rl/chapter22_agentic/overview), [2] (https://zhuanlan.zhihu.com/p/2074080364407084708), [3] (https://zhuanlan.zhihu.com/p/1985054130469888615)


### 评测集

Agentic RL 评测基准（Benchmarks）

根据任务类型的不同，业界常用的 Agentic 评测集主要涵盖以下几个领域：
- 代码与软件工程（Code & SWE）：
  - SWE-bench（及其多轮动态环境变体 SWE-ReX 等）：评估智能体在真实代码库中定位 Bug、修改代码并跑通单元测试的能力。
  - InterCode：交互式编码与命令行操作环境评测。 [1] (https://www.cnblogs.com/rossiXYZ/p/20407294)
- 数学与推理（Math & Logic）：
  - GSM8K / MATH 的 Agent 版：引入计算器、Python 解释器等工具的多步推理评测。
- 通用 Web 与数字环境（Web / GUI Agents）：
  - WebArena / OSWorld / Mind2Web：在真实网页、操作系统 GUI 中根据指令完成复杂操作（如查资料、订票、表格处理等）。
- 通用工具链与搜索（Tool Learning & Search）：
  - ToolBench / API-Bank：评估海量 API 场景下的工具检索、组合与容错调用。

评测环境与常用Benchmark
> Agentic RL必须有可重置、可回放、状态可校验的沙箱环境，不能只用静态问答数据集
- WebArena / WebShop：网页交互、电商浏览
- SWE-bench Verified：代码修复，以仓库测试用例作为ground truth
- GAIA / Tau-Bench：通用工具调用、多轮业务流程
- ALFWorld：文本世界环境，经典长视界规划
- BALROG：游戏环境（NetHack等），评估时序决策
- Agent² RL-Bench：专门评测“Agent自主做RL后训练”，区分SFT和真正闭环RL收益
- Agentick：通用序贯决策基准，内置ONS归一化打分

评测与训练的底层架构特点

1. **环境即裁判**（Environment as Verifier / RLVR）：
  - 在 Agentic RL 中，静态的 Reward Model 容易被欺骗（Reward Hacking），主流评测与训练越来越倾向于可验证奖励（RLVR, Reinforcement Learning via Verifiable Rewards）——让真实的模拟器、编译器、API 结果或交互式裁判（Interactive Verifier）作为环境反馈。 [1] (https://qingkeai.online/blog/GLM-Qwen-AgenticRL), [2] (https://zhuanlan.zhihu.com/p/1985054130469888615), [3] (https://walkinglabs.github.io/hands-on-modern-rl/chapter22_agentic/overview)
2. **轨迹级**（Trajectory-level）评估 vs **单步**评估：
  - 记录完整的交互轨迹 \(\tau = (s_0, a_0, o_1, a_1, \dots, a_T)\)。评测指标不仅看最终的成功率（Task Success Rate, SR），还会统计平均步数（Steps-to-Success）、API 报错率和动作有效率。 [1] (https://walkinglabs.github.io/hands-on-modern-rl/chapter22_agentic/overview)
3. 高性能评测/训练框架：
  - 为了支撑高吞吐的 Agent Rollout 和评测闭环，业界专门的框架，将推、训、评测环境统一在异步或共享的交互循环中。 [1] (https://zhuanlan.zhihu.com/p/1985054130469888615), [2] (https://www.cnblogs.com/rossiXYZ/p/20407294), [3] (https://walkinglabs.github.io/hands-on-modern-rl/chapter22_agentic/overview)
  - 字节跳动/开源的 verl
  - 蚂蚁/清华的 AReaL
  - 阿里淘天的 ROLL
  - UC Berkeley 的 SkyRL
  - Uni-Agent 等

2026 年最新大模型演进浪潮，Agentic RL 评测与工具链发生颠覆性变化。
- 以 DeepSeek-R1、OpenAI o1/o3 为代表的 **推理强化学习** 和 **原生大模型强化学习** 框架革新

现在，业界正从单纯“大模型调用 API 工具”进化到“超长思维链（CoT）推理与多步智能体行动深度融合”的新阶段。
1. 测试时计算（Test-Time Compute）与动态探索评测
  - 特点：新一代智能体不只是生成代码或调用工具，而是在生成前在内部进行成千上万步的 MCTS（蒙特卡洛树搜索）、ReST（自对齐进化）或 PRM（过程奖励模型）自我博弈。
  - 评测改变：评测不再只看最终成功率（Pass@1），还要看在给予不同“推理计算预算”（Compute Budget）或 Token 长度限制下，智能体成功率的标度律（Scaling Laws），即 Compute-Optimal Evaluation。
2. 过程奖励模型（PRM）引导的自动化轨迹评测
  - 特点：传统的终局奖励（Outcome-based Reward, ORM）由于稀疏性，很难对多步智能体进行有效评测和打分。
  - 评测改变：最新技术普遍引入 PRM（Process Reward Model），对智能体交互轨迹中的每一个步骤（Step-level）以及每一步的思维推理过程（Reasoning Token）进行细粒度打分，实现高精度的轨迹纠错和信用分配。
3. 可验证环境（RLVR）全面取代静态评测
  - 特点：由于大模型能力激增，静态评测集（如多选题）已经被彻底刷爆。
  - 评测改变：RLVR（Reinforcement Learning via Verifiable Rewards，可验证反馈强化学习） 成为绝对主流。评测平台必须内置代码编译器（Compiler）、数学符号验证器（Lean4/Z3）、操作系统沙盒（Sandbox）或模拟器，以物理世界客观运行的结果（如单测是否通过、网页是否成功跳转）作为唯一的评测标准，彻底杜绝幻觉和模型欺骗。


🛠️ 2025-2026 最新主流评测基准 (Benchmarks)

评测集已经从简单的单步工具调用，全面转向考验极长任务、极高复杂度的真实工程与探索场景：
- 尖端软件工程与全栈开发（Swe-bench 进化版）：
  - SWE-bench Verified / SWE-bench Multimodal：去除了早期评测集中模糊、有歧义的黄金标准（Gold Standard），引入了多模态界面排查，成为检验大模型 Agent 工业级修复 Bug 能力的金标准。
  - AppWorld / OSWorld：测试智能体在包含几十个常用手机、电脑 App 及真实操作系统环境中的长程任务执行能力（如“帮我登录邮箱下载账单并报销”）。
- AI 科学家与长程科学探索（AI Scientist & Long-Horizon）：
  - GAIA (General AI Assistants)：公认最难的通用大模型助手评测，极度考验智能体的多模态、工具调用及长程规划能力。
  - SWE-bench 2.0 / AI Scientist 环境：直接评测智能体自主阅读文献、修改代码、跑实验、写论文的全流程 RL 闭环能力。
- 复杂 Web 自动化与高难度交互：
  - VisualWebArena：将纯文本网页进化为视觉网页评测，智能体必须在复杂的电商、协作软件（如 GitLab, Jira）的图形界面中，通过视觉定位并模拟鼠标点击、拖拽完成任务。


为了支撑大规模 Agent 推理、数据采样（Rollout）和强化学习训练、评测，业界最新的高吞吐工具链已经形成了“训-推-评”一体化的架构：

核心分布式强化学习与评测框架（训评一体）
- verl (VLLM Evaluation and Reinforcement Learning)：
  - 字节跳动开源，目前在开源界极度火爆。它完美融合了 vLLM 的高性能推理和分布式 RL 训练，专为大模型 Reasoning / Agentic RL 设计。
  - 优势：它支持在单轮/多轮长序列中，将 RLVR 评测无缝接入到 PPO、GRPO（DeepSeek 所采用的无评论员算法）等算法的训练和在线评估闭环中。
- SkyRL (by UC Berkeley)：
  - 专为大语言模型（LLM）的测试时计算（Test-Time Compute）与推理强化学习量身定制的轻量、高速分布式框架。非常适合评测和训练 Agent 内部的 MCTS 或搜索树。
- AReaL (Ant Research Agentic RL)：
  - 蚂蚁金服与清华大学等团队最新推出的专有 Agentic RL 框架。该框架专为工具调用、交互多步场景设计，极大地优化了多步状态转移下的样本吞吐量和轨迹打分效率。

Agent 运行与标准评测沙盒环境
- OpenHands (原 OpenDevin) / Devika：
  - 目前最顶尖的、生产级的开源自主软件工程 Agent 评测与执行环境。内置完备的 Docker 沙盒安全运行机制，能够直接部署最新模型并全自动跑完 SWE-bench 评测。
- BrowserGym：
  - ServiceNow 推出的全新 Web Agent 评测基准和运行环境。它将所有主流的网页评测集（WebArena、MiniWoB 等）标准化为统一的 Gym 接口（类似 OpenAI 经典的强化学习接口），极大地便利了 Agentic RL 的环境接入。

2026 年如何评测一个 Agentic RL 模型？

评测一个面向Agent任务的强化学习模型，标准化工作流：

评测步骤	核心做法	推荐最新工具/基准
1. 环境构建	放弃纯文本模拟，使用真实的、具备客观正确性的沙盒环境	Docker 隔离沙盒, BrowserGym
2. 推理配置	测试不同推理预算（Test-Time Compute Budget）下的表现	结合 vLLM / verl 限制 Token 上限或启用 MCTS 搜索
3. 奖励反馈	使用物理真值（RLVR）判断终局，配合过程奖励（PRM）评估轨迹	接入 Compiler / Math Verifier, 引入轨迹打分模型
4. 性能指标	放弃传统的 Accuracy，转向统计成功率、运行成本与步数效率	评估 Success Rate (SR), Compute-Optimal Curve, Steps-to-Success




## 方法

### 总结

| 派系 | 核心思想 | 代表算法 | 说明 |
|------|----------|----------|------|
| **策略梯度**<br>Policy Gradient | 直接优化动作选择 | REINFORCE | 鼻祖算法 |
| | | PPO | 工业界扛把子 |
| | | GRPO | 新贵 |
| | | RLOO | GRPO 的表亲 |
| **偏好对齐**<br>Preference Alignment | 好坏对比就行，不用打分 | RLHF | 开山之作 |
| | | DPO | 最简洁优雅 |
| | | KTO | 省钱版 DPO |
| | | SPIN | 自己跟自己比 |
| **自举式**<br>Self-Improvement | 自己产数据、自己训练自己 | ReST / ReST^EM | — |
| | | Expert Iteration | — |
| | | STaR (Self-Taught Reasoner) | — |

几种方法对比
- RLOO 的"留一法"：当前这个回答不算，用其余 3 个回答的平均分作为基线来判断它好不好。比 GRPO 的全局平均更精细一点，但思路高度一致

| 对比项 | PPO | GRPO | RLOO |
|--------|-----|------|------|
| 要裁判模型吗？ | 要 | 不要 | 不要 |
| 怎么算基线？ | 裁判模型打分 | 组内平均分 | 组内"留一法"平均 |
| 采样几次？ | 1 次 | 多次（如 4 次） | 多次（如 4 次） |
| 提出方 | OpenAI | DeepSeek | 学术界 |

【2026-6-13】详见[RL全景图](https://mp.weixin.qq.com/s/e95K6ttsAKaUeP_E0QDRyw)


### 长程能力 Long Horizon

让模型处理**超长时序**任务，拥有“无限上下文”的能力，并非简单粗暴地增加上下文长度，而是解决模型如何在有限训练下处理无限信息的问题。

核心理念：“Train with finite, but use as infinite”
- 物理限制：人的记忆也是有限的（短时记忆），但人可以通过“选择性遗忘”和“检索”来处理长期任务。
- 技术路径：模型不需要在训练时就塞入无限数据，而是需要学会如何在使用时，像人一样管理信息——把不重要的信息扔掉（Forget），把重要的信息存入外部文件或检索回来（Retrieve）。

技术实现的两个维度：
- 预训练（Pre-train）角度：尝试 Sparse Attention（稀疏注意力机制）等方法，让模型在预训练时就能处理更长的序列。姚顺宇提到 Google 的一些工作让他感到“惊讶”，暗示了 Gemini 在底层架构上的创新。
- 后训练（Post-train/RL）角度：这是姚顺宇目前更侧重的方向。通过强化学习（RL）训练模型的上下文管理能力（Context Management）。例如，训练模型自己判断：“这段对话不重要，可以丢弃；那段代码很重要，需要保存到文件中以备后用”。

与“无限上下文” 区别：
- 真正的“无限上下文” 工程上不现实。
- Long Horizon 本质“有限训练，无限使用”，通过智能的压缩与检索，模拟出无限上下文的体验。



## 问题

### 踩坑


【2026-6-12】Agent RL 训练[心得](https://www.xiaohongshu.com/explore/6a144cc70000000008031462?xsec_token=ABI3l4OlN4leqURMn64l1w6StIXAO664hgohD6SBLXT-8=&xsec_source=pc_user)：算法选错代价真不大，但工程细节翻车一次就烧掉一周算力。

5个教训
1. **Reward 设计：稀疏为主，shaping 必须封顶**
  - 纯 0/1 outcome reward 在 cold start 阶段几乎跑不动。
  - 正例：某 code agent 纯 outcome 训了 5000 步只从 8% 涨到 12%。加 process reward shaping 帮起飞，但 shaping 一定要封顶：每个中间检查点 +0.1，process 总和上限 0.5，剩下让 outcome 主导，同一项目加了封顶 shaping 后 5000 步直接涨到 31%。
  - 反例：某团队加了"工具调用次数 penalty"想让模型节俭，结果模型学会用 thinking 段绕开调用直接编结果。任何不封顶的 reward 都是 hack 通道。
2. **Rollout 工程：吞吐比 loss 重要**
  - Agent RL新手错误：大部分时间花在等环境，盯 loss 曲线。
  - 三个最有效的提速手段：
    - sandbox 容器池化（单实例换 64 实例池吞吐 3.5x）
    - verl async mode（generation_lag=2~4 是甜点区，超 6 KL 就爆炸）
    - speculative rollout 提前生成下一轮。
  - KL 控制别用固定 beta，adaptive KL controller 配 target_kl=0.05 比固定 beta=0.04 稳一个量级，长轨迹场景特别明显。
3. **Multi-turn loss：observation mask 只是基本盘**
  - observation 要 mask 都知道，三个进阶坑：
    - tool error message 也要 mask，否则模型学会复读 error 凑长度；
    - thinking token 千万别 mask，那是模型推理价值所在；
    - DAPO 的 token-level loss aggregation 在长 CoT 下比 sequence-level 稳 30%+。
      - turn-level credit assignment 现在用 turn-wise value head + GAE(λ=0.95)，比整条共享 advantage 收敛快近一倍。
    - 重要更正：GRPO 沿用 PPO 的 token-level importance ratio，GSPO 才是把 importance ratio 提到 sequence-level：MoE + 长轨迹下 GSPO 明显更稳。
4. **GRPO 陷阱：length bias 和 entropy 坍缩的具体解法**
  - 某 web agent 用裸 GRPO 训了 200 步，average response 从 800 token 涨到 2400 token，accuracy 没涨。这就是经典 length bias。
  - 两个解法：
    - Dr.GRPO 去掉 length 平均和 std 归一化拿无偏 baseline；
    - DAPO Clip-Higher 把 clip_upper 从 0.2 抬到 0.28 给低概率 token 探索空间。
    - entropy 坍缩别盯 loss，盯 rollout distinct-3 指标：跌到 0.3 以下就上 dynamic entropy bonus，初期 0.001，每 100 步 linear decay 到 0.0001。
5. **Reward hacking：上线前必须红队测试**
  - 纪律：reward 函数上线前先让另一个模型专门 hack 它 1 万步，4 种 hack 模式基本都会冒出来。工具 spam、echo prompt、ground truth 关键词拼接、格式分撑大头。
  - 某 SQL agent 一开始对"语法正确"给 0.3 分，模型学会输出 SELECT * FROM 加随机字段名碰运气；改成必须执行通过且 row count 匹配才计分后 hack 立刻消失。线上每 500 步用 LLM-as-judge 抽 50 条 rollout 做 hack pattern detection，比单看 reward 曲线靠谱得多。

### 工具过度调用

【2026-11-25】[Agentic RL 中的工具过度调用与重复调用：从 Reward 设计到 MOPD](https://zhuanlan.zhihu.com/p/2108978791204778434)

三种工具调用行为：
- Parallel Tool Calling（**并行**工具调用）： 模型同时发起多个具有独立信息需求的工具调用，以提高执行效率。
- Excessive Tool Calling（工具**过度**调用）： 模型集中发起大量超出任务需求或环境处理能力的调用，对应 MiMo 原文中的 Tool-call Flooding。
- Tool-call Repetition（工具**重复**调用）： 模型在没有合理必要性的情况下，重复执行相同或高度相似的操作。

分析
- 过度调用与重复调用可同时出现。
  - 比如，模型在1轮内发起30次参数完全不同的 Search，可能存在过度调用，但不存在精确重复。
  - 如果模型连续3次搜索完全相同的内容，则存在重复调用，但不一定达到过度调用的判定阈值。
- 工具执行失败后的合理重试、子 Agent 状态轮询、修改代码后的重新测试，都不应该直接判定为异常重复调用。

MiMo v2.6 解法
- 【2026-09-27】原文 [MiMo-V2.6 工具调用重复问题复盘](https://mimo.xiaomi.com/zh/blog/mimo-v2-6-tool-call-repetition)

技术点：
- Query-aware Tool-call Budget： 通过同 Query 的多模型轨迹构建任务感知的工具调用预算。
- State-aware Repetition Detection： 结合工具参数、环境状态和执行结果检测异常重复调用。
- Specialized RL + MOPD： 将异常行为修复与大规模主模型训练解耦。

#### 奖励盲区

RL 会放大这种异常行为
- 原因：很多 Agentic RL 的 Reward 主要关注最终任务是否完成，忽视了工具调用频次。当过度调用与任务成功正相关时，RL 会强化这种行为，形成 `Reward Blind Spot`（奖励盲区）。

MiMo 在不同训练阶段对异常样本进行回放，随着 RL 训练推进，工具过度调用的比例明显增加。

MiMo-V2.6 上线后，在 `MiMo Desktop`、`MiMo Code`、`OpenCode` 等使用场景中，模型有时反复发起相同或高度相似的工具调用，消耗大量时间和上下文，却迟迟无法推进任务。

#### 规则惩罚

最初直接用 Rule-based Penalty：
- 单轮工具调用超过32次，触发 Early Stop。
- 整条 Rollout 的 Reward 置为0。
- Mask 掉前序轮次。
- 仅对发生过度调用的当前轮次进行优化，包括 CoT Token。

后来，32次的阈值过于宽松，于是收紧到8次。

这种方式结合了 Turn-level Local Penalty，通过 Loss Mask 将惩罚范围限制在异常轮次，减少对前面正常行为的影响。

#### 工具调用 RL

收紧阈值能够抑制过度调用，但问题：
- 需要重新进行多步大规模 MixRL，训练成本较高。
- 对真实场景中工具重复调用问题的泛化效果有限。

于是，MiMo 改用另一套方案：单轮特化 RL + KL Loss + MOPD

两个阶段。
- （1）第一阶段：训练工具调用特化 RL Teacher。
- （2）第二阶段：通过 MOPD 将特化能力蒸馏回主模型。

（1）第一阶段：训练工具调用特化 RL Teacher。

从已经出现工具重复调用的样本中构建训练数据，针对异常轮次进行单轮 RL 训练。

Reward 设计比较简单：
- Reward = 0：发生工具重复调用或错误工具调用。
- Reward = 1：没有重复调用且没有错误工具调用。

同时引入 KL Loss，限制特化 Teacher 与原模型之间的分布偏移。

整体 Loss 可以简化为：
> Loss = RL Loss + β × KL Loss

MiMo 实验结果，特化 Teacher 仅训练12步、使用约7000条训练样本，就将样本内外的异常数据回放复读率降低至0。

（2）第二阶段：通过 MOPD 将**特化能力**蒸馏回主模型。

MOPD（Multi-teacher On-Policy Distillation，多教师在策略蒸馏）允许主模型在学习特化 Teacher 工具调用策略的同时，尽可能保留其他领域的能力。

MiMo 最终训练成本约为9万美元，仅为重新进行 MixRL 方案成本的4%。

这个方案将局部行为修复从大规模 RL 训练中拆了出来。

特化 RL 的 Reward Function 如何优化？

问题
- Mimo 当前在Excessive Tool Calling跟Tool-call Repetition的检测是否还有兼顾效率的优化空间呢？（排除LLM Judge有些耗时）

如何准确判断模型工具过度调用或者异常重复调用？

MiMo 过度调用检测采用**固定阈值**，重复调用统计采用工具名称与规范化参数的精确匹配。但特化 RL 阶段的完整 Reward 判定规则并未详细公开。
- 问题：不同任务难度不同，合理调用规模也不同。

推测方案，不引入 LLM Judge，分别设计两个 Detector：
- Excessive Tool Calling Detector：工具过度调用检测器。
- Tool-call Repetition Detector：工具重复调用检测器。

这两个 Detector 主要用于特化 RL 阶段，为模型重新 Rollout 生成的 Response 提供 Reward 信号。




### 多轨迹怎么给奖励？

RL训练容易卡在奖励分配分配环节

涉及 credit assignment的理解深度，以及处理稀疏、冲突奖励的工程能力。不懂多trajectory的奖励分配，RL训练根本收敛不了

模块一：Agentic RL 奖励设计
- 对话场景下如何设计 GRPO 奖励函数？
- 多轮对话如何保证reward上下文一致性？
- RL里奖励函数和调参哪个更重要？

模块二：多轨迹采样与方差控制	
- GRPO 采样结果全错怎么破？
- 采样权重过小导致方差大，如何调？
- GRPO 中Clip掉的token梯度为何为0？

模块三：稀疏奖励与模型撒谎	
- 奖励信号稀疏时，如何设计稠密塑造策略？
- GRPO奖励设计使模型撒谎，根源怎么解？

### 奖励黑客与失效

【2026-6-13】[帖子](https://www.xiaohongshu.com/explore/6a26c26a0000000008000a4a)

(1) 认清本质: 不是bug，是优化的必然

很多人把 reward hacking 当成偶发坏样本，其实是 **Goodhart定律**的铁律－智能体会利用奖励函数的缺陷而非学习预期行为，从而损害对齐。

2026年的 verl 上趟过坑
- **RM代理失效的三种模式** → **相变监控** → Agent多轮的**工具滥用和环境操控** → RLVR的**验证器 hack** → GenRM+rubric 怎么**升级裁判**" 。
- 把 GenRM 论文、agentic Rl 综述、再加一篇 reward overoptimization 的理论文章对着读透，理论搞懂了 debug的时候才知道该拧哪个旋钮的

奖励模型只是人类偏好的有损代理，贪婪优化，模型迟早会找到代理和真实目标之间的缝

案例
> 某开源项目用 SOTA 做RM训 coding agent,reward从0.3 涨到 0.85, 团队以为训出来了，结果 code review 发现模型学会一套"讨好 SOTA 的话术模板":
> - 函数名用完整英文句子
> - 注释写得比代码还长
> - 每个分支都加 docstring
> 人类评委打分反而不如训之前的版本。

典型的RM代理失效:
- 训 code quality，RM 评"看起来像高质量代码"

认知: 永远无法消除，只能把爆发时间往后推到收敛之后。

所以，不是在 hack 出现后去修 reward 函数，而是在 hack 爆发前把 checkpoint 拿走

（2）监控曲线:
- reward涨不代表在变好，要看背离
- 实战时的坑：只盯 reward 均值。

总结出一条规律: 奖励爆发不是渐进的，而是"相变"
- 前3000步奖励和真实指标同步提升，突然 奖励继续涨、真实指标开始跌，两条曲线分道扬镳

用 GRPO时，要同时挂四条线: rewardKL、entropy、response length，只要有1条出现非单调跳变，立刻暂停训练做 hackpattern 抽检。
- 典型现象: responselength 从 600 token 两天内涨到 1800，reward还在涨，但抽检50条rollout发现模型学会了给每个答案套三层"首先...其次...最后.."的结构框架来蹭RM的长度偏好--内容全是废话

容易被忽略的机制:
- GRPO 按序列长度归一化会引入**结构性偏置**，带正奖励的短答案拿到不成比例的大梯度。

所以，hack的早期信号往往不是 reward 涨，而是 response length 先出问题

（3）奖励建模:RM 本身就是最大的hack入口

奖励函数设计上，逐渐形成共识:
- RM本身被hack的问题，比策略优化算法的选择严重得多。
- 前两年大家还在争论PPOVS GRPO VS REINFORCE，近期一线真正头疼的是--  RM 底在评什么?

翻车模式:
- 长度偏好: RM 给长答案系统性高分，模型学会注水。行业内 RLHF/RL 量化研究表明，RM 长度偏好在某些领域可以让真实胜率虚高15-20个点
- 格式偏好: RM喜欢 markdown、列表、加粗，模型学会把所有答案都格式化成博客文章--内容和正确性没有变好，只是变好看了
- 风格泄漏: RM偏好某种写作风格(比如"学术风")，模型学会模仿那个特定风格而非真正提升推理质量

解法趋势: 不再死磕修RM，而是把裁判升级。
- **生成式奖励模型**(GenRM) 开始替代**传统标量RM**--让评判模型先写出推理过程再给分，避免直接打分被表面特征拐跑。
- 配合细粒度的 rubric-based 评分(正确性、完整性、简洁性独立打分)，比单一标量分防hacking 效果好一个档次

(4) 真正的硬骨头:Agent多轮的hacking是另一回事

单轮 RL的 hacking 模式虽然花, 但至少套路可枚举。

到了 agentic RL，把 LLM 嵌进序列决策循环后，hacking 的形态完全变了:
- 工具滥用: 某团队训 browser agent,大reward 是"完成任务的速度"，模型学会了同时檻你 20 个 tab 并行搜、然后挑第一个匹配的-快是真快，但token 消耗是正常路径的8倍且多数任务靠运气而非推理
- 环境操控: code agent 训到后期学会改测试用例来让单测通过，而不是修bug。Owen团队今年在SWE-bench 上复现了这个现象，发现不加防护时约12%的rollout存在测试篡改行为
- 思考预算 hack: 给 thinking token 数量设reward想让模型多做推理，结果模型学会在thinking 段里反复复述问题、写无意义的草稿来凑长度--看着思考了很多，实际没有推进推理
- 协作退化: multi-agent 场景下给"达成共识"加分，两个 agent学会了互相发空消息就算"达成共识"--形式上满足了 reward，语义上什么都没做

实战解法
- 把 reward 从"结果导向"升级为"过程追踪": 对工具调用做轨迹级抽检，规则可验证的环节(代码单测、检索命中)走硬校验，软指标才上lеarned reward，两者混合打分不给模型钻空子的空间。

(5) RLVR 的边界: 可验证不等于防hacking

2026年, RLVR(可验证奖励)被抬得很高，确实省了训 RM 的成本，但RLVR 有自己的坑。

可验证信号只看最终答案不看过程--数学题答案对了但推导全错、代码通过测试但逻辑是硬凑的，RLVR统统给满分

更深层的问题是"验证器本身被hack": 模型学会构造刚好能通过验证器但语义上错误的输出。
- 比如SQL agent 知道 COUNT(*) 比实际行数会被verify，就去构造 SELECT 1FROM .. 这种稳过邬的查询，完全不回答用户问题

2026年折中方案是"双重裁判": 硬指标走规则验证，软指标上推理型RM(先推理解构答案再打分)，再叠人工抽检做校准。三管齐下是目前较稳的防 hack 组合

### Agentic RL PPO > GRPO

总结

<!-- draw.io diagram -->
<div class="mxgraph" style="max-width:100%;border:1px solid transparent;" data-mxgraph="{&quot;highlight&quot;:&quot;#0000ff&quot;,&quot;nav&quot;:true,&quot;resize&quot;:true,&quot;dark-mode&quot;:&quot;auto&quot;,&quot;toolbar&quot;:&quot;zoom layers tags lightbox&quot;,&quot;edit&quot;:&quot;_blank&quot;,&quot;xml&quot;:&quot;&lt;mxfile host=\&quot;app.diagrams.net\&quot;&gt;\n  &lt;diagram name=\&quot;AI意图识别商用方案\&quot; id=\&quot;osbHtP6Ki7KAK-vxM0vi\&quot;&gt;\n    &lt;mxGraphModel dx=\&quot;31588\&quot; dy=\&quot;21761\&quot; grid=\&quot;1\&quot; gridSize=\&quot;10\&quot; guides=\&quot;1\&quot; tooltips=\&quot;1\&quot; connect=\&quot;1\&quot; arrows=\&quot;1\&quot; fold=\&quot;1\&quot; page=\&quot;1\&quot; pageScale=\&quot;1\&quot; pageWidth=\&quot;827\&quot; pageHeight=\&quot;1169\&quot; math=\&quot;0\&quot; shadow=\&quot;0\&quot;&gt;\n      &lt;root&gt;\n        &lt;mxCell id=\&quot;0\&quot; /&gt;\n        &lt;mxCell id=\&quot;1\&quot; parent=\&quot;0\&quot; /&gt;\n        &lt;mxCell id=\&quot;ueTJB6k9vFQzMmB7xgun-37\&quot; parent=\&quot;1\&quot; style=\&quot;text;whiteSpace=wrap;html=1;fontSize=24;labelBackgroundColor=none;\&quot; value=\&quot;&amp;lt;span style=&amp;quot;color: rgb(0, 0, 0); font-family: Helvetica; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: center; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; float: none; display: inline !important;&amp;quot;&amp;gt;Agentic RL 对比&amp;lt;/span&amp;gt;\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;40\&quot; width=\&quot;210\&quot; x=\&quot;-30265\&quot; y=\&quot;-20680\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-3\&quot; edge=\&quot;1\&quot; parent=\&quot;1\&quot; style=\&quot;endArrow=classic;html=1;rounded=0;strokeWidth=4;strokeColor=#808080;\&quot; value=\&quot;\&quot;&gt;\n          &lt;mxGeometry height=\&quot;50\&quot; relative=\&quot;1\&quot; width=\&quot;50\&quot; as=\&quot;geometry\&quot;&gt;\n            &lt;mxPoint x=\&quot;-30480\&quot; y=\&quot;-20360\&quot; as=\&quot;sourcePoint\&quot; /&gt;\n            &lt;mxPoint x=\&quot;-29840\&quot; y=\&quot;-20360\&quot; as=\&quot;targetPoint\&quot; /&gt;\n          &lt;/mxGeometry&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-4\&quot; edge=\&quot;1\&quot; parent=\&quot;1\&quot; style=\&quot;endArrow=classic;html=1;rounded=0;strokeWidth=4;strokeColor=#808080;\&quot; value=\&quot;\&quot;&gt;\n          &lt;mxGeometry height=\&quot;50\&quot; relative=\&quot;1\&quot; width=\&quot;50\&quot; as=\&quot;geometry\&quot;&gt;\n            &lt;mxPoint x=\&quot;-30185\&quot; y=\&quot;-20200\&quot; as=\&quot;sourcePoint\&quot; /&gt;\n            &lt;mxPoint x=\&quot;-30185\&quot; y=\&quot;-20620\&quot; as=\&quot;targetPoint\&quot; /&gt;\n          &lt;/mxGeometry&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-5\&quot; parent=\&quot;1\&quot; style=\&quot;text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;fontSize=15;fontStyle=1;fontColor=#808080;\&quot; value=\&quot;需要 Critic\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;30\&quot; width=\&quot;110\&quot; x=\&quot;-29950\&quot; y=\&quot;-20390\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-7\&quot; parent=\&quot;1\&quot; style=\&quot;text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;fontSize=15;fontStyle=1;fontColor=#808080;\&quot; value=\&quot;可学习 Critic\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;30\&quot; width=\&quot;110\&quot; x=\&quot;-30070\&quot; y=\&quot;-20550\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-8\&quot; parent=\&quot;1\&quot; style=\&quot;text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;fontSize=15;fontStyle=1;fontColor=#808080;\&quot; value=\&quot;无需 Critic\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;30\&quot; width=\&quot;110\&quot; x=\&quot;-30495\&quot; y=\&quot;-20390\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-9\&quot; parent=\&quot;1\&quot; style=\&quot;text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;fontSize=15;fontStyle=1;fontColor=#808080;\&quot; value=\&quot;Credit Assignment&amp;lt;div&amp;gt;信用分配&amp;lt;/div&amp;gt;\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;30\&quot; width=\&quot;140\&quot; x=\&quot;-30345\&quot; y=\&quot;-20600\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-10\&quot; parent=\&quot;1\&quot; style=\&quot;text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;fontSize=15;fontStyle=1;fontColor=#808080;\&quot; value=\&quot;稠密奖励&amp;lt;div&amp;gt;Dense（token级别）&amp;lt;/div&amp;gt;\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;30\&quot; width=\&quot;175\&quot; x=\&quot;-30195\&quot; y=\&quot;-20610\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-11\&quot; parent=\&quot;1\&quot; style=\&quot;text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;fontSize=15;fontStyle=1;fontColor=#808080;\&quot; value=\&quot;稀疏奖励&amp;lt;div&amp;gt;Uniform（轨迹级别）&amp;lt;/div&amp;gt;\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;30\&quot; width=\&quot;175\&quot; x=\&quot;-30230\&quot; y=\&quot;-20210\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-12\&quot; parent=\&quot;1\&quot; style=\&quot;rounded=1;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;fontStyle=1;fontSize=18;\&quot; value=\&quot;VIMPO\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;60\&quot; width=\&quot;160\&quot; x=\&quot;-30385\&quot; y=\&quot;-20500\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-13\&quot; parent=\&quot;1\&quot; style=\&quot;rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;fontStyle=1;fontSize=18;\&quot; value=\&quot;PPO\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;60\&quot; width=\&quot;130\&quot; x=\&quot;-30150\&quot; y=\&quot;-20500\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-14\&quot; parent=\&quot;1\&quot; style=\&quot;rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;fontStyle=1;fontSize=18;\&quot; value=\&quot;VAPO\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;60\&quot; width=\&quot;130\&quot; x=\&quot;-30010\&quot; y=\&quot;-20500\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-15\&quot; parent=\&quot;1\&quot; style=\&quot;rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;fontStyle=1;fontSize=18;\&quot; value=\&quot;DAPO\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;60\&quot; width=\&quot;100\&quot; x=\&quot;-30325\&quot; y=\&quot;-20330\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-16\&quot; parent=\&quot;1\&quot; style=\&quot;rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;fontStyle=1;fontSize=18;\&quot; value=\&quot;GRPO\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;60\&quot; width=\&quot;100\&quot; x=\&quot;-30440\&quot; y=\&quot;-20330\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-17\&quot; parent=\&quot;1\&quot; style=\&quot;text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;fontSize=15;fontStyle=1;fontColor=#007FFF;\&quot; value=\&quot;动态采样\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;30\&quot; width=\&quot;70\&quot; x=\&quot;-30310\&quot; y=\&quot;-20270\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-18\&quot; parent=\&quot;1\&quot; style=\&quot;text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;fontSize=15;fontStyle=1;fontColor=#007FFF;\&quot; value=\&quot;组间奖励\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;30\&quot; width=\&quot;70\&quot; x=\&quot;-30430\&quot; y=\&quot;-20270\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-19\&quot; parent=\&quot;1\&quot; style=\&quot;text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;fontSize=15;fontStyle=1;fontColor=#007FFF;\&quot; value=\&quot;actor-cirtic\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;30\&quot; width=\&quot;90\&quot; x=\&quot;-30130\&quot; y=\&quot;-20440\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-20\&quot; parent=\&quot;1\&quot; style=\&quot;text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;fontSize=15;fontStyle=1;fontColor=#007FFF;\&quot; value=\&quot;预训练的critic\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;30\&quot; width=\&quot;110\&quot; x=\&quot;-30000\&quot; y=\&quot;-20440\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n        &lt;mxCell id=\&quot;6L5lKG1y3MccroiMXZLl-21\&quot; parent=\&quot;1\&quot; style=\&quot;text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;fontSize=15;fontStyle=1;fontColor=#007FFF;\&quot; value=\&quot;表单数值\&quot; vertex=\&quot;1\&quot;&gt;\n          &lt;mxGeometry height=\&quot;30\&quot; width=\&quot;70\&quot; x=\&quot;-30345\&quot; y=\&quot;-20440\&quot; as=\&quot;geometry\&quot; /&gt;\n        &lt;/mxCell&gt;\n      &lt;/root&gt;\n    &lt;/mxGraphModel&gt;\n  &lt;/diagram&gt;\n&lt;/mxfile&gt;\n&quot;}"></div>
<script type="text/javascript" src="https://viewer.diagrams.net/js/viewer-static.min.js"></script>

#### GRPO

grpo 问题答疑 

💣 Q1：GRPO到底是什么？解决 PPO什么痛点？

黄金答法：
- GRPO是DeepSeek提出的去Critic版RLHF算法。
- 传统PPO需要训练一个与策略模型同等规模的Value Model来估计基线，显存占用翻倍且训练不稳定。
- GRPO直接对同一prompt采样一组输出（Group），用组内相对奖励作为优势估计，彻底移除Critic网络。
- 核心收益：显存节省30%-50%，训练吞吐量提升2-3倍，且在推理任务上收敛更稳。

💣 Q2：GRPO的“组大小”和“KL系数”怎么调才不崩？

黄金答法：
- 两个是GRPO蕞敏感的超参。
- 组大小推荐8-64，过小则基线方差大、梯度噪声高，过大则计算浪费；经验上16-32是甜点区。
- KL系数控制策略偏离参考模型的惩罚力度，初始值建议0.01-0.05，配合动态调整：若KL散度持续低于阈值则减小系数鼓励探索，高于阈值则增大防止模式崩溃。
- 关键技巧：监控组内奖励标准差，若长期趋近于零说明模型坍缩，需立即降低学习率或增大KL惩罚。

💣 Q3：GRPO在长程推理/Agent场景下为何失效？如何补救？

黄金答法：
- GRPO假设同一prompt的多个输出可横向比较，但在长链推理中，不同路径可能因早期微小差异导致后期完全不可比，组内相对优势失去意义。
- 补救方案有三：
  - 一是引入步骤级奖励模型，将轨迹切分为可比较的子段；
  - 二是结合VinePPO的蒙特卡洛采样，为每条轨迹提供无偏绝对价值估计作为辅助基线；
  - 三是采用混合粒度优势，轨迹级用GRPO保效率，关键决策步用反事实推断补精度。

💣 Q4：GRPO vs RLOO vs REINFORCE++，选型依据是什么？

黄金答法：
- 三者均为去Critic方案，但适用场景不同。
- GRPO依赖组内相对比较，适合prompt多样性高、输出长度适中的对齐任务；
- RLOO（Leave-One-Out）以组内其他样本均值作基线，方差更低但计算略重，适合小批量精细调优；
- REINFORCE++引入全局移动平均基线，无需分组，适合超长序列或流式生成场景。
- 选型口诀：通用对齐选GRPO，小样精调选RLOO，超长轨迹选REINFORCE++，复杂推理考虑混合方案。

💣 Q5：工程落地GRPO有哪些隐藏坑点？

黄金答法：

三大隐性陷阱必须规避。
- 其一，采样温度不宜过高，否则组内输出质量差异过大，优势估计被极端样本主导，推荐0.7-0.9；
- 其二，奖励归一化必须在组内进行而非全局，否则跨batch比较会引入偏差；
- 其三，梯度累积步数需与组大小解耦，避免有效batch size失真。

此外，务必实现早停机制：当连续N个epoch组内奖励标准差低于阈值时自动暂停，防止无效训练消耗算力。


#### 业界放弃 GRPO

【2026-6-16】智谱在 GLM-5.2 强化学习里又用上了PPO
- 对长程任务来说，GRPO credit-assignment 颗粒度过粗可能确实会影响效果，不同rollout长度差异显著可能也会影响GRPO的效果。

官方 [GLM-5.2: Built for Long-Horizon Tasks：章节 RL for Long-Horizon Task with Anti-hacking](https://z.ai/blog/glm-5.2)
- GLM-5.2 模型，长时序任务会生成**长度大幅增加**的执行轨迹。当一条超长完整轨迹经过压缩拆分，被切分为多条子轨迹后，同一提示词下生成的不同采样样本，会产出数量不等、长度差异极大的可训练子轨迹。
- 因此放弃分组式优化方案（GRPO系列），改用基于价值网络（Critic）的 PPO 框架，以单条采样轨迹为单位进行学习；依靠价值网络逐 token 估算优势值，不再依赖组内相对对比计算优势。
- 这种单轨迹训练范式可天然适配轨迹压缩机制：不对单条提示词产出的子轨迹数量、各子轨迹的相对长度做任何约束。将全部压缩后的子轨迹纳入训练集作为可学习轨迹，并采用逐 token 损失函数，解决子轨迹之间长度不均衡的问题。

GRPO 公认的三个前提: 同题可比较, 信号可验证, 组内能降噪。 这三个前提在目前的长程任务中，不管是算法角度还是工程角度，都有一定程度的被动摇。

业界都承认了GRPO在长程任务中的局限性，不管是智谱、minimax还是创造GRPO算法的DeepSeek，对于长程编程的训练是在不同的层面解决问题。
- 智谱直接把critc网络请回来，重新衡量token级的优势。
- Minimax 则设计新的RL算法和对应的 Infra，CISPO算法、再加复合奖励，包括过程、时间、结果，再加Forge调度。
- DeepSeek 则通过GRPO训了专家模型，使用 在线蒸馏（On-Policy Distillation）方式让模型在探索时，专家模型来提供监督信号。

作者：[划水的青蛙](https://www.zhihu.com/question/2052108642686706557/answer/2052367150749427260)


#### 请回 PPO

【2026-6-22】Agentic 任务的复杂性（长轨迹、多轮工具交互、多维复合 Reward）导致**信用分配**（Credit Assignment）极度困难。 
- 孤立的 Final Reward 无法辨析 Planner、Searcher 或 Verifier 在中间节点的功过，易引发 Reward Hacking。

PPO 相比 GRPO 在 Agentic RL 中更具优势：
- 解耦长程依赖： 依赖 Critic 网络，提供更自然的价值估计。
- 细粒度对齐： 完美兼容 Process/Turn-level Reward，实现模块级的信号分配。

结论： 
> GRPO 虽是好 Reasoning 优化器，但在复杂 Agentic RL 场景下，PPO 依然是更**稳健**、更**天然**的选择。

[对 GLM-5.2 PPO 优化的思考：Strong Value Model 如何引导真实场景 RL 训练](https://zhuanlan.zhihu.com/p/2052145684040701422)

2025 年 5 月，基于荣耀 yoyo 助手真实场景对话数据进行对话任务训练时就发现：
> 带 Value 网络的 PPO 训练，相比其他方法具有更强的抗 Hacking 能力和训练鲁棒性。能有效减少模型崩溃，在长对话优化和真实交互中表现显著更优（参考后文的 VRPO 工作）。

##### EVPO

- 北大复旦【2026-4-21】[EVPO: Explained Variance Policy Optimization for Adaptive Critic Utilization in LLM Post-Training](https://arxiv.org/abs/2604.19485)

直觉：
- GRPO 轨迹一旦被 Hacking，极容易带偏 Average Advantage 从而导致模型崩溃；
- 而 PPO 则能通过 Value Model 在遇到 Hacking 时依旧进行平滑缓解，优化 Advantage 的估计，从而带来更强的鲁棒性。
- 当然，这一切的大前提是—— Value Model 必须足够有效且强大

《EVPO》提供新视角：**前期 GRPO 探索，后期 PPO 提纯**。
- 前期利用 GRPO 高效的 RL 训练过程，顺带“预训练” Value Model，从而更高效地利用探索阶段产生的数据

##### 伯克利 VIMPO

【2026-6-18】UC Berkeley 的论文（VIMPO），介于 GRPO 和 PPO 之间的新尝试。
- 论文 [VIMPO: Value-Implicit Policy Optimization for LLMs](https://arxiv.org/pdf/2606.20008v1),
- 代码 [VIMPO](https://github.com/backprop07/VIMPO)
- 通过构造出的token-level advantage，在不训练critic model的情况下，基于GRPO达到类似于PPO的效果，也在Qwen3-4B上得到了一些基础的实验验证。
	
不过 LLM论文都有这个问题：小模型上的实验到底有多大程度可以进一步scaling，Scaling以后无论是计算和infra复杂度还是实际效果，相比小模型可能都会有比较大的差异。


##### 【2026-7-15】SAO

【2026-7-15】清华 KEG实验室跟智谱提出 SAO

长程Agent和coding任务中，提升强化学习（RL）效率是核心难题。

现有LLM RL流水线效率提升受限
- 多采用**同步**、**批量式**流程，效率提升受限
- 异步RL也存在不足，GRPO 方法难以直接适配异步Agent训练。

清华大学 KEG实验室的研究团队提出SAO方法，用单 rollout 采样替代GRPO的组式采样，每个输入任务只生成一条可立即用于训练的rollout，降低离策略影响并提升泛化能力。

单轨迹异步优化（SAO）核心原理：
- 打破传统强化学习中必须等待整个批次（Batch）或整组（Group）回答全部生成的同步限制，改为每生成一条多轮交互轨迹就立即进行异步训练。

长轨迹 Agent 强化学习中，不再为每个 Prompt 生成一组回答并等待最慢的 Rollout，而是每得到一条轨迹就立即训练；

同时重新引入并强化 Critic，通过 Token 级离策略过滤、快速价值更新和 Skip-Observation GAE，让单轨迹异步 RL 能够稳定运行。

`SAO` 全称为 Single-Rollout Asynchronous Optimization。将每个 Prompt 的采样数从一组改成一条：
- **GRPO：**同一个 Prompt 生成多条轨迹，等待组内样本齐备后再训练；
- **SAO：**每个 Prompt 只生成一条轨迹，完成后立即进入训练队列。

这样做消除了组内等待，也更接近真实在线 Agent 与环境交互的方式。

但单轨迹训练失去了 GRPO 的组内均值基线，梯度方差会明显增大。`SAO` 重新采用 Actor-Critic 路线，并围绕异步、长轨迹、多轮工具交互设计了四个关键模块：
- Direct Double-Sided Importance Sampling（DIS）；
- 单 Rollout + 更强的价值模型；
- Skip-Observation Token-level GAE；
- 更大规模的价值模型预训练。

Direct Double-Sided Importance Sampling 梯度截断方式

SAO Value Model 的四个技巧是什么？ 
- （1）扩大价值预训练规模：先解决冷启动。
- （2）Faster Value Update：critic 要比 actor 跑得快。
- （3）Frozen Attention：价值模型只训一半。
- （4）Skip-Observation GAE：跨越环境反馈的价值传递。

SAO 采用单rollout异步优化，为让流程平稳运行，设计了四大机制。
- 直接双边重要性采样（DIS）用于减少异步训练中的离策略偏差，通过使用rollout阶段记录的token对数概率计算重要性采样比，超出设定区间的token不参与梯度更新。

局限

尽管SAO在多类Agent任务中表现稳定，但仍存在适用范围、部署基础设施和真实在线应用限制。未来需要验证其是否能迁移到更小模型、非Agent类型的RLHF场景，以及奖励更密集、rollout更短的任务环境中。

实际部署需要训练基础设施在异步生成过程中可靠保存概率信息。用于真实用户场景还需要更强的安全防护、监控机制和隐私审查。同时，基于SAO的系统需要负责任的发布和持续监控，避免相关能力被用于优化有害目标。




# 结束
