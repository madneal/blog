---
title: "Claude 5.6 来了，还要继续抵制吗"
author: "Neal"
date: 2026-12-22T13:00:00+08:00
summary: "Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6，定价持平、Sonnet 5.6 成免费版默认，还推出 3D Builds 和年底双倍额度。CVE 复现率飙到 91.2%，但安全与预训练请求会被分类器自动切回旧模型。"
cover: "https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/claude-5-6-boycott-or-not/hero.jpg"
tags: ["AI", "Anthropic", "Claude", "安全", "DevSecOps"]
categories: ["安全"]
draft: false
---

12 月 21 日，Anthropic 正式发布 [Claude Opus 5.6 与 Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)，API 价格和 5.5 持平：Opus 5.6 还是每百万 Token 输入 $4、输出 $20，Sonnet 5.6 则是 $2 / $10，并且直接成了 claude.ai 免费版的默认模型。赶上年底，12 月 21 日到 1 月 3 日期间，Pro、Max、Ultra、Team 等付费计划还给了最高 2 倍的额度上限。

这次升级最显眼的两块，一个是编码与长程执行，另一个是视觉空间能力。在 Agent 编码基准 FrontierCode 2.0 上，Opus 5.6 拿到 57.6%（Opus 5.5 是 47.3%），Sonnet 5.6 也拉到 52.1%，双双压过 GPT-6.3 Astra 的 44.1% 和 Gemini 4 Neon 的 46.2%；Terminal-Bench 4.1 上 Opus 5.6 达到 73.0%。空间推理的涨幅更夸张，BenchCAD 2.1 上 Opus 5.6 从 65.3% 跳到 91.4%，RoboDojo Sim 直接从 39.4% 翻倍到 82.2%。顺着这波视觉和 3D 理解，Anthropic 同步放出了 Claude 3D Builds 测试版，用自然语言或草图就能生成 3D 模型、做受力仿真，还能直接导出给 3D 打印机。

安全圈最该看的其实是 CVE 挖掘和防护策略。在 Anthropic 内部的 CVE Rediscovery 测试（关闭防护）里，Opus 5.6 拿到 91.2%，比 Opus 5.5 高出 10 个百分点，也略高于此前专攻安全的 Claude Mythos 5.2（91.0%）。Anthropic 提到，Cyber Verification Program 里的客户用 Opus 5.6 甚至在 Mythos 5.2 已经审过的代码里又翻出了新漏洞。

也正因为能力涨得太快，Anthropic 刻意推迟了 Opus 5.6 的公开发布，用来加厚高风险领域的防护，覆盖网络安全、生物、密码学，以及 Opus 5.6 上的 LLM 预训练研究。落地方式很直接：分类器一旦判定请求落入高风险范围（比如恶意软件分析、逆向工程），应用端会自动把请求切回旧版本模型处理。Anthropic 自己也坦承，目前规则偏保守，肯定会误伤一部分正常研发和安全工作，但他们的态度是宁可先卡严，后面再慢慢降误报。

如果团队准备在生产或脚手架里切到 5.6，官方 [Changelog](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6) 里有几个实际变动需要提前改代码：Sonnet 5.6 现在强制开启 thinking、无法关闭，而且 Claude Code 默认配置下因为调用工具更积极，实测成本会比 Sonnet 5.5 高出约 10%（对成本敏感可以把 effort 降到 Low）；另外，5.6 这一代的结构化输出不再保证严格命中 Schema，thinking 摘要也不再流式返回，业务侧得自己补上校验和重试逻辑。

话说回来，5.6 来了，还要继续抵制吗？
