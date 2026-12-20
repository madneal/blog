---
title: "A 厂又来新活：自家随便炼丹，外部直接拉闸"
author: "Neal"
date: 2026-12-20T12:30:00+09:00
summary: "Anthropic 宣布下一版 Opus 将默认拦截 LLM 预训练研究，但自家内部模型不受限，开源社区几小时内推出 MITNC-1.0 协议反击。"
cover: "https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/anthropic-pretraining-block-mitnc/hero.jpg"
tags: ["AI", "Anthropic", "Claude", "开源协议"]
categories: ["安全", "AI"]
draft: false
---

12 月 18 日，Anthropic 联合创始人兼 Responsible Scaling Officer Sam McCandlish 发了一篇公告《[Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)》，宣布从下一代 Claude Opus 开始，对外公开的模型将默认拦截 LLM 预训练相关的研究请求。

具体拦的是五块内容：预训练数据、tokenizer、模型架构、优化器和 scaling 实验，而且不区分参数规模，小模型实验也算在内。常规写代码、金融风控、推荐系统这类非 LLM 机器学习不在目标范围内，大部分强化学习和 GPU kernel 工作目前也还没拦。但 Anthropic 自己也承认误判难免，如果日常做开源模型微调或相近研究，偶尔还是会撞上拦截。在客户端里，被拦的请求会自动回退到旧版模型继续回答；走 API 的话，开发者需要自己决定是否开启回退。

除此之外，另一层限制其实早就上线了。从 11 月的 Claude Fable 5.2 开始，Anthropic 已经在训练阶段有意收窄了公开模型对预训练方法、架构和底层 kernel 的掌握，目标是让对外发布的模型在 AI 研发能力上基本停在 Claude Opus 5.5 附近。文章里还补认了一笔旧账：今年 6 月他们曾上线过一套“静默降智”机制，在不通知用户的情况下悄悄削弱回答质量，Sam McCandlish 在这篇公告里明确表示当时的做法是错的。

Anthropic 给出的理由围绕着“计算乘数（compute multipliers）”展开：芯片可以通过出口管制卡住，但算法改进一旦被廉价实验跑出来并扩散，就没法收回。他们担心三件事——失控的危险模型扩散、模型自我迭代超出人类控制，以及中国实验室绕开算力限制通过算法追上来。

真正把社区点着的是公告里的一句话：Anthropic 自家的内部研究模型不受这些限制。对外以安全为名给付费用户上锁，自家内部继续全速往前跑，加上此前 Opus 5.5 已经把部分未认证用户的安全类提示词自动路由到旧模型，不少开发者直接把它看成“用安全包装商业护城河”。这两天在 X 和 Reddit `r/LocalLLaMA` 上刷屏的那张“锯梯子”漫画，把大家的吐槽画得很直白——踩着 PyTorch、FlashAttention、Hugging Face 和开源权重爬上去，上岸后拿把写着 `AI SAFETY` 的锯子把梯子锯断。

![社区热传的锯梯子漫画（来源：r/LocalLLaMA）](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/anthropic-pretraining-block-mitnc/ladder-meme.jpg)

公告发出不到一天，GitHub 上就有人建了个 [the-shop/mitnc](https://github.com/the-shop/mitnc) 仓库，8 小时冲到 1400 多个 Star，Hacker News 上也顶到 1400 多赞。里面放的 `MIT + NO CLAUDE`（`MITNC-1.0`）协议条款干脆利落：除了 Anthropic 及其关联方、爬虫、训练评估管线和内部研究模型之外，其他人照旧按 MIT 随便用、改和商用，顺手还加了欧盟 DSM 指令里的文本与数据挖掘保留条款。

不过这东西也就图个表态。按开源定义（OSD 第 5 条），不能针对特定个人或公司设限，所以它算不上 OSI 认可的开源协议，只能叫源码可用协议；真碰到哪家拿公开代码去训模型，拿这份自定义协议去扯版权官司基本不现实。

倒是平时拿 Claude 写代码或接 API 的人，确实得留个心眼。要是手里有微调、安全测试或者偏底层的研究任务，别把整套流程绑死在一个闭源模型上——Claude 触发拦截时 API 照样返回 HTTP 200，只是 `stop_reason` 变成 `refusal`，代码里不专门处理的话，很容易无声无息就断在半路。
