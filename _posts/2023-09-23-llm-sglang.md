---
layout: post
title:  大模型推理框架：SGLang
date:   2023-09-23 12:00:00
categories: 大模型
tags: sglang lora 热加载
excerpt: SGLang 推理框架知识点
mathjax: true
permalink: /sglang
---

* content
{:toc}

# SGLang


## vLLM 不足

vLLM 虽好，但**难以自定义推理逻辑**
- 比如控制 prompt 动态拼接、多轮上下文窗口滚动、token 前缀约束，操作麻烦。

vLLM 设计思想：
> “底层最优”，更适合请求独立、按 token 走流水线的场景。 

更多框架见站内主题：[LLM推理框架](llm_infer)

## SGLang 诞生

SGLang 是伯克利团队打造的另一款大模型推理引擎，致力于优化 LLM 的吞吐性能与响应时延，同时降低编程复杂度。最开始为了服务 InternLM 这种国产大模型开发的，但最近社区动静很大。

SGLang 是 LMSYS Org 团队 2024年1月推出的 LLM 和 VLM 的通用服务引擎，且完全开源，采用 Apache 2.0 许可授权。
- 纯 Python 编写，核心调度器只用了不到 4K 行代码就实现了
- 已被 LMSYS Chatbot Arena 用于支持部分模型、Databricks、几家初创公司和研究机构，产生了数万亿 token，实现了更快的迭代。
- Paper：[SGLang: Efficient Execution of Structured Language Model Programs](https://arxiv.org/abs/2312.07104)
- Code：[sglang](https://github.com/sgl-project/sglang)

## 核心原理

核心机制: RadixAttention，借助精细化的缓存策略与结构化输出增强，有效支撑高并发服务需求。

SGLang 核心突破: 集成了RadixAttention技术与结构化输出机制
- RadixAttention‌：通过基数树（Radix Tree）对KV缓存的公共前缀进行高效复用，结合LRU驱逐策略与引用计数机制，显著提升缓存利用率。不同于传统框架在推理结束后即丢弃缓存，SGLang持久化保留提示与生成内容的KV状态于基数树结构中，从而支持快速的前缀匹配、缓存复用、动态插入与智能驱逐。该设计极大增强了系统在多轮交互与序列规划场景下的性能，实测表明，在Llama-7B模型上执行多轮对话任务时，其吞吐量较vLLM提升达5倍。

SGLang 更像“推理框架+推理DSL（领域特定语言）”结合体。鼓励用“Python+模板语言”写法描述推理逻辑，if else 控制输出、循环生成、模板格式化、系统指令，都能 prompt 模板里直接操作

SGLang 把“prompt +推理流程”统一封装成“程序单元”，像写代码那样写推理逻辑，还能自动在多个用户、多个请求之间搞调度优化。



SGLang 技术结构解析：
- RadixAttention
- Upper-level Scheduling

最新的 SGLang Runtime v0.2 性能更加惊艳。
- 运行 Llama 3.1 405B 时，吞吐量和延迟表现都优于 vLLM 和 TensorRT-LLM，甚至能达到 TensorRT-LLM 的 2.1 倍，vLLm 的 3.8 倍。
- 目前已在 GitHub 上已经收获了超过 4.7k 的 star 量

Lepton AI 联合创始人兼 CEO 贾扬清都评价说：
> 我一直被我的博士母校加州大学伯克利分校惊艳，因为它不断交付最先进的人工智能和系统协同设计成果。

参考：[参考](https://blog.csdn.net/QingKeLab/article/details/141688674)


## 团队

### 盛颖

盛颖（Ying Sheng）是AI基础架构（AI Infra）领域的知名研究者与创业者
- 江西九江人
- 开源大模型推理引擎 SGLang 发起人
- AI初创公司 RadixArk 的联合创始人兼CEO。 [1] (https://sites.google.com/view/yingsheng/home), [2] (https://podcasts.apple.com/us/podcast/e247-%E5%AF%B9%E8%AF%9D%E7%9B%9B%E9%A2%96-xai-infra%E7%9A%84%E6%B5%AA%E6%BC%AB-sglang-%E5%BC%80%E6%BA%90-%E5%B9%B3%E6%9D%83%E4%B8%8E-%E7%94%84%E5%AC%9B%E4%BC%A0/id1498541229?i=1000779989507)

背景与教育经历
- 本科：毕业于上海交通大学 ACM 班（2016年）。高中时期曾在全国青少年信息学奥林匹克竞赛（NOI）中获得银牌。
- 硕士：哥伦比亚大学计算机科学硕士（2017年）。
- 博士：斯坦福大学计算机科学博士，师从 Clark Barrett，研究方向主要为形式化验证、自动推理、大模型系统等，其论文曾获 IJCAR 最佳论文提名。 [1] (https://finance.biggo.com.tw/podcast/a1b4a2b35cfd8330), [2] (https://siliconvalleyinvestclub.com/companies/radixark/team/ying-sheng/), [3] (https://www.sohu.com/a/1092404028_122645693), [4] (https://sites.google.com/view/yingsheng/home)

职业与核心贡献
- SGLang 发起人：在 LMSYS 组织等背景下发起并主导了开源大模型推理与结构化生成引擎 SGLang，该框架在大规模生产级 Serving（支持高并发与 RadixAttention 技术）中获得了广泛应用。 [1] (https://podcasts.apple.com/us/podcast/e247-%E5%AF%B9%E8%AF%9D%E7%9B%9B%E9%A2%96-xai-infra%E7%9A%84%E6%B5%AA%E6%BC%AB-sglang-%E5%BC%80%E6%BA%90-%E5%B9%B3%E6%9D%83%E4%B8%8E-%E7%94%84%E5%AC%9B%E4%BC%A0/id1498541229?i=1000779989507), [2] (https://finance.biggo.com.tw/podcast/a1b4a2b35cfd8330)
- xAI 前推理团队负责人：于 2024 年 10 月加入 xAI 共同领导 Grok 的推理团队，后于 2025 年离职。 [1] (https://finance.biggo.com.tw/podcast/a1b4a2b35cfd8330), [2] (https://siliconvalleyinvestclub.com/companies/radixark/team/ying-sheng/)
- RadixArk 联合创始人兼 CEO：创立了 AI 基础架构公司 RadixArk，专注于推理与强化学习（RL）等下一代 AI 平台化基础设施，并获得高额种子轮融资。 [1] (https://finance.biggo.com.tw/podcast/a1b4a2b35cfd8330), [2] (https://siliconvalleyinvestclub.com/companies/radixark/team/ying-sheng/)


## 功能

### 热加载

SGLang 也支持多 LoRA 热加载，但模型选择语法、配额、权限、驱逐策略和 vLLM 不一样；
- 基于 S-LoRA / Punica 思路，同批次可以混跑不同 LoRA。

注意
- 全部 LoRA 必须匹配同一个基座；rank、target modules 不能超出启动时声明范围；
- `--max-loras-per-batch` 是 GPU 驻留槽位上限，不是“已经加载到磁盘/CPU”数量；满了会触发驱逐或排队；
- 管理接口不要对外暴露；
- overlap loading 不是一定更快，小加载开销场景反而会损害批合并、拉高 TTFT；
- DP Attention 场景有额外限制（pinned、不能开 overlap 等）。

####  vLLM vs SGLang

多 LoRA 热加载简要对比

| 项目 | vLLM | SGLang |
|---|---|---|
| 动态接口 | `/v1/load_lora_adapter` | `/load_lora_adapter`（admin 鉴权） |
| 推理选择 | `model` 直接填 lora_name | `base:lora_name`；原生接口用 lora_path |
| 池控制 | `--max-loras` | `--max-loras-per-batch` + `--max-loaded-loras` + 驱逐策略 |
| 常驻 | 看实现 | `pinned` 显式钉住 |
| 并发混批 | 支持 | 原生设计就支持同 batch 不同 LoRA |

#### 启动服务

重点：
- 动态加载必须配置 `--admin-api-key`（或者环境变量 `SGLANG_ADMIN_API_KEY`），否则 `/load_lora_adapter` 返回 403；`--api-key` 是业务鉴权，不解锁管理接口。

```bash
python -m sglang.launch_server \
  --model-path /path/base \
  --enable-lora \
  --max-lora-rank 256 \
  --lora-target-modules all \
  --max-loras-per-batch 8 \
  --max-loaded-loras 16 \
  --lora-eviction-policy lru \
  --admin-api-key "secret-admin" \
  --lora-backend csgmv \
  --host 0.0.0.0 --port 30000
```

参数含义：
- `--max-loras-per-batch`：GPU 池里同时驻留的适配器数量（含基座），是并发上限；
- `--max-loaded-loras`：可以放到 CPU 侧缓存的适配器上限，≥上面的值；
- `--lora-eviction-policy`：GPU 池满时淘汰策略，默认 `lru`；
- `--enable-lora-overlap-loading`：可选，加载和计算重叠，适合频繁换大 LoRA，有代价；
- `--lora-target-modules`、`--max-lora-rank` 提前开到覆盖后续要热加载的所有适配器，否则动态加载受限。

#### 热加载 load_lora_adapter

admin header：`Authorization: Bearer secret-admin`

```bash
# 加载
curl -X POST http://127.0.0.1:30000/load_lora_adapter \
-H "Content-Type: application/json" \
-H "Authorization: Bearer secret-admin" \
-d '{
  "lora_name": "sql_lora",
  "lora_path": "/path/sql-lora",
  "pinned": false
}'

#### 卸载 unload_lora_adapter

```sh
curl -X POST http://127.0.0.1:30000/unload_lora_adapter \
-H "Content-Type: application/json" \
-H "Authorization: Bearer secret-admin" \
-d '{"lora_name":"sql_lora"}'
```

`pinned: true`：钉在 GPU 池，不会被 LRU 驱逐，直到显式卸载；有数量限制。

#### 推理选择 LoRA

1. OpenAI 兼容接口：`model` 格式是 `基座名:lora_name`，只写 `lora_name` 会落到基座，不会自动选中适配器。
   
 ```json
 {
   "model": "Qwen2.5:sql_lora",
   "messages": [{"role":"user","content":"写 sql"}]
 }
 ```
   
2. 原生 `/generate`：用 `lora_path` 数组，可以一条 batch 混合多个适配器：

```json
{
 "text": ["a","b"],
 "lora_path": ["sql_lora", "coder_lora"]
}
```





