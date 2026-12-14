---
title: "0xdf 为什么还在手写代码"
author: "Neal"
date: "2026-12-14T21:30:00+08:00"
summary: "HTB 前首席靶机架构师、现 Anthropic 安全研究员 0xdf 在 Advent of Code 2026 里依然逐行手写 Python 再与 Claude 对照，背后到底看到了什么？"
cover: "https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/0xdf-why-still-hand-coding/hero.jpg"
tags: [AI, 编程, 安全, Advent of Code, Claude]
categories: [开发]
draft: false
---

![0xdf 双屏手写 Python 与 pdb 调试](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/0xdf-why-still-hand-coding/hero.jpg)

刷过 Hack The Box 的人基本都看过 `0xdf` 的博客。早年很多 HTB 题解拿到 root flag 就结束了，他的每篇后面几乎都会多写一节 `Beyond Root`，回头去拆靶机里的源码逻辑、非预期路径，或者解释某个看似可行但实际走不通的思路。

![Hack The Box 与 Beyond Root 拆解](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/0xdf-why-still-hand-coding/htb-beyond-root.jpg)

后来他进了 Hack The Box 当 Principal Lab Architect，负责审靶机和搭实验室环境。2025 年 9 月离开 HTB 时，内容团队还专门给他做了一套四题告别 CTF，叫 `0xff: One Last Address`。之后他加入 Anthropic，做大模型网络安全防护（Cybersecurity Safeguards）相关的工作。2026 年 Anthropic 发的那几篇关于 LLM 挖 0-day、评估 Claude Mythos Preview 攻防能力以及 N-day 利用影响的文章，他都是参与者，8 月还在 DEF CON 34 的 Policy Village 讲过一次。

最近翻他的 YouTube 频道，发现他在日更 Advent of Code 2026。这 12 天的题他全都是自己一行行手写 Python，还专门改了 Claude 的 skill 配置，不让它读自己已经写好的文件，一定要等自己先解完，再放 Claude 出来单独跑一遍，最后把两份代码摆在一起看。截至 12 月 13 日，12 天里他已经发了 11 期，唯一没发的 Day 9 是因为他在酒店花 40 分钟解出 Part 1 后卡在了 Part 2，也没让模型替他交差，干脆先跳过去，打算收官后再补录。

他自己在视频里聊过为什么要这么折腾。

最直接的原因在 Day 1（*Dusty Shed*）开头他就直说了：过去一年没怎么正经写代码，手生了。前几期视频里确实能看出来，Day 1 用 `collections.Counter` 取频次最高的前三项时，他一下子想不起方法名，加了个 `breakpoint()` 进 `pdb` 敲 `dir()` 翻了一遍才找到 `most_common`；到了 Day 5（*Rhythmic Factory*）写 BFS 用 `deque`，又忘了 `popleft()` 怎么调，当场自嘲真的生疏了。哪怕是写了近二十年安全分析、拿过 2025 SANS Holiday Hack 总冠军的人，一年不怎么亲手敲代码，标准库常用 API 照样会忘。

另一个原因是他在 Day 2（*Fulminating Farmland*）提到的。2025 年他做 Advent of Code 时，结尾也会跑一遍 Claude，当时大家还想知道模型到底能不能解出这些题。过了一年，模型能力涨了一截，到 2026 年再去问“Claude 能不能解”已经没什么悬念了。他保留这个环节，主要是想自己先踩一遍坑，再看两份代码到底差在哪。

把这 11 期视频拉通看下来，对照其实挺有意思的。

AI 在解题速度和简洁度上的优势非常直观。Day 4（*Perilous Pier*）要找带通配符字符串的最短重复周期，0xdf 自己的写法是先把所有分组算完存起来再查长度，Claude 直接写了个单层迭代器，碰到第一组不满足就提前退出，跑起来快了不少；Day 5 里模拟退格键，0xdf 把数字转成字符串切片再转回 `int`，Claude 直接一个 `// 10` 搞定；反差最大的是 Day 6（*Obscured Airfield*），0xdf 自己推网格坐标变换折腾了四十多分钟、写了 90 行代码，Claude 13 秒、50 行就解完了，而且 Part 1 的思路顺手就能接到 Part 2；Day 7（*Lava Flows*）的 Part 2 他卡了几个小时最后上了 Z3 求解器，Claude 没调外部工具，30 秒内自己写线性方程消元和递归就跑出了答案。

![手写清晰逻辑 vs Claude Code CLI 高度压缩解法](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/0xdf-why-still-hand-coding/hand-vs-claude.jpg)

但拉到后半程看，AI 写代码的问题也反复出现，0xdf 吐槽得最多的是可读性。Day 5 的集合推导式、Day 6 和 Day 12 乱起一气的变量名、Day 11 压成 38 行的紧凑写法，他基本每期都在说“能跑，但不好读”。Day 7 和 Day 10 他打开 Claude 的脚本想在镜头前讲一下思路，看了半天干脆放弃，直接说代码太绕、留给观众自己去仓库看。性能和逻辑也未必每次都是模型赢：Day 2 里 Claude 对单行输入多套了一层没用的循环；Day 10（*Icy Expanse*）他自己用 `heapq` 写了优先队列，跑了 3 秒，比 Claude 的 5 秒还快；收官的 Day 12（*Unfathomable Workshop*）Claude 想了 44 秒（12 天里耗时最长的一次），最后 0xdf 手写的 Dijkstra 跑 0.3 秒，又比 Claude 的 0.4 秒快一点。

他平时其实一点不排斥用 AI。2026 年 1 月他自己发帖说，用 Claude Code 花了一小时就把 `0xdf.gitlab.io` 博客顶部的 HTB 靶机信息表重构得很整齐；今年写的靶机题解里也密集覆盖了 MCP、Flowise、MLflow、PyTorch 这些 AI 组件漏洞，分析过程中也会顺手用 Claude。

看下来，他手写 Advent of Code 和早年写 `Beyond Root` 其实是同一个习惯。改博客前端、写重复脚手架交给 AI 没问题，但真想把一道题或者一个底层机制搞明白，还是得自己先写一遍。直接让模型吐个能跑通的答案，快是快了，代码写得有没有问题、换个边界条件会不会崩，自己心里很难有底。
