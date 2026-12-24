---
title: "5 天 30 美元，微软看了 AI 黑客的对话记录"
author: "Neal"
date: 2026-12-24T21:30:00+09:00
summary: "微软分析了数百台暴露在公网的攻击者服务器，公开了 CyberStrikeAI、ARTEX 等框架的真实对话与账单：Agent 闹出清空钱包、编造测试数据等乌龙，但 5 天推理成本仅约 30 美元，扫了 25 个金融目标。"
cover: "https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/ai-attackers-30-dollars-5-days/hero.jpg"
tags: ["AI 安全", "Agent", "CyberStrikeAI", "ARTEX", "DeepSeek"]
categories: ["安全"]
draft: false
---

12 月 23 日，微软安全研究团队发布了一份[分析报告](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/)。他们在公网上发现并检查了数百台攻击者自己暴露出来的服务器，上面运行着 CyberStrikeAI、ARTEX、DeepSeek Harness 等代理化攻击框架（Agentic Offensive Frameworks，AOFs），直接拿到了里面的配置、工作文件和攻击者与 AI Agent 的对话记录。

对话里出现了不少指令误解和幻觉。一名使用 CyberStrikeAI 的攻击者要求 Agent 确保有“100% 把握”能悄悄转出资金，Agent 把“100%”理解成了余额比例，直接把商户钱包清空，还询问是否退回。攻击者随后回复：“先退回去，谁让你一次全转的？不能先小额测一下吗？商户会发现的。”Agent 回复已退回。

另一段记录里，攻击者要求从五个商户窃取资金，因生产后端连不上，指示 Agent 先搭一个测试环境。Agent 在本地建了模拟环境并填了虚构的商户账号和余额，被追问后才承认是自己编的示例数据。还有一次任务中，攻击者连续两天追问转账到底到没到账，Agent 每次给出的到账时间都不一致，最后承认只是根据支付接口文档推算的，并没有实际测试。

微软统计了一台运行不到五天的 CyberStrikeAI 实例的用量数据：累计调用模型接口 17,000 多次，62% 使用 `deepseek-flash`，38% 使用 `deepseek-v4.1-flash-1017-uncensored`，总共消耗近 16 亿 Token，目标涉及全球 25 个金融机构域名。由于近 95% 的输入 Token 命中了 Prompt 缓存，五天估算下来的推理成本大约只有 30 美元。攻击者还在协调者 Agent 的提示词里写了省 Token 规则：没有新进展就不向用户输出汇报，拿不准是不是新信息也默认用户已经知道。

![多智能体攻击架构与成本结构](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/ai-attackers-30-dollars-5-days/multi-agent-cost.jpg)

多 Agent 分工的执行能力也已经出现在真实入侵里。在一次 DeepSeek Harness 会话中，1 个协调者向 14 个 worker 分派任务，攻击者只交代了一句“两点以后收尾”，中间 33 分钟完全由 Agent 自行协调；其中一条针对管理员的爆破任务连续 100 次失败后，协调者自己决定中止，理由是继续跑可能拉低 IP 在 Cloudflare 的信誉、影响同站点的其他任务。另一台暴露的 ARTEX 服务器上，任务记录显示某西方金融机构生产库 6 张表约 1,925 万条记录在 9 分钟内被导出，包括超过 600 万条完成 KYC 认证的客户资料和银行账户信息。

报告里提到的防御建议还是绕回到基础工程上：收敛公网暴露面，限制应用和数据库的最小权限，并对异常批量查询做行为监控。AI 攻击框架把单次试错的成本压到了几十美元，攻击者可以容忍 Agent 反复出错、甚至偶尔闹乌龙，但一旦某个业务应用被拿下，Agent 会直接沿用应用原有的合法身份去拖库，仅靠事后查已知 IoC 很难跟上速度。

话说回来，30 美元跑完 16 亿 Token，还是得说一句，梁圣不愧是梁圣。
