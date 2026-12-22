---
title: "从全栈工程师到全天许愿师"
author: "Neal"
date: "2026-12-22T22:08:00+08:00"
summary: "写博客十年，从纯手工填满 GitHub 绿格子到成为全天许愿师，当 AI 把生产内容和扫洞的成本打到近乎为零，我们到底省下了什么，又失去了什么？"
cover: "https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/is-knowledge-sharing-cheap-now/hero.jpg"
tags: [AI, 博客, 安全, 思考]
categories: [随笔]
draft: false
---

![从全栈工程师到全天许愿师](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/is-knowledge-sharing-cheap-now/hero.jpg)

毕业快十年了。从 2015 年开始写博客，最早在 [CSDN](https://blog.csdn.net/neal1991?type=blog)，后来搬到 [SegmentFault](https://segmentfault.com/u/neal/articles)，也在[博客园](https://www.cnblogs.com/madneal/)、[掘金](https://juejin.cn/user/289926798387224)和 FreeBuf 发过不少，再后来折腾自建博客 [madneal.com](https://madneal.com)、开微信公众号。拉了一下自建博客这十二年的发文热力图，一共 210 篇（早年部分老文迁了进来，但 CSDN、SegmentFault、博客园、掘金、FreeBuf 以及公众号上还有些没迁全的没算在内），2023 到 2025 年明显掉到了谷底，2024 年一整年只写了 3 篇——有了 AI 之后，写文章的灵感越来越少，越来越懒，越来越忙。断断续续写了这么多年，最近越来越觉得，知识传播好像变得太廉价了。

![madneal.com 博客发文热力图（2015–2026）](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/is-knowledge-sharing-cheap-now/blog-heatmap-2015-2026.png)

早些年写博客顶多算自娱自乐，主要用来记录问题和 bug，方便日后直接翻。查资料也费劲，遇到问题得去 Google（绝不能用百度），再去论坛里问、翻邮件列表、刷 Stack Overflow。那时候我一直觉得，对一个程序员来说，学好英语比学好数学可能重要得多。碰上一个难缠的 bug，改来改去折腾好几天甚至一个礼拜，最后搞定时的那种快感真的无法形容。

那几年折腾 [GitHub](https://github.com/madneal) 也一样，恨不得每天都把绿格子填满，全是纯手工提交。2018、2019 两年几乎 365 天一天没断，到了这两三年直接掉进谷底，跟博客热力图的走势几乎一模一样；直到今年靠着各种 AI 工具折腾，绿格子才又重新密了起来。

![madneal 2015–2026 GitHub Contributions](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/is-knowledge-sharing-cheap-now/github-contributions-2015-2026.gif)

如今 Stack Overflow 已经成了时代的眼泪，碰到报错直接打开 Codex：「帮我看看这个问题怎么修复」，连自己过去的博客都懒得翻，那种解决 bug 的快感这两年也再没出现过。写代码原本得会 Java、JavaScript、Python、Golang，现在只要会自然语言就行；看文章也一样，看到什么都一股脑丢给 AI，让它「帮我总结一下」，阅读能力和分析能力跟着大大退化了。

不只是查资料，写东西本身也越来越廉价。当年写安全分析能拿稿费，帮人翻译文章也能赚点外快，我以前帮人翻过文学论文，特别麻烦，很多地方根本看不懂，翻得头大。现在同样的活丢给 AI，可能 10 块钱的 Token 都花不到。

后来发微信公众号，早些年标题党决定流量，我自己写得一直很普通，文笔一般，深度也一般般。现在倒好，随便给点提示词就能吐出几千字，又快又方便。可 AI 味的文字看多了总让人反感，就像转基因大豆油，便宜、方便，吃着总觉得不健康。这么一比，现在还能看到的手搓文章，简直和有机食品一样珍贵。

![AI 流水线大豆油与有机手搓文章对比](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/is-knowledge-sharing-cheap-now/ai-oil-vs-organic.jpg)

按理说效率这么高，人应该轻松了才对，可这两年自己的变化反而挺讽刺的：过去立志成为一名全栈工程师，现在成了一名全天许愿师。AI 现在给人的错觉是，天才就是 1% 的灵感加上 99% 的 Token，给我一个 Codex，我能给你造出火箭。可真用起来，AI 让人烦躁又兴奋，每个人过得都很矛盾，也很累。每天涌过来的知识密度太高，AI 根本没给大家减负，只是让人在固定的时间里必须有更多的产出。

放到安全行业里也一样。发现漏洞的成本越来越低，找问题交给 AI 哐哐一顿扫就行，但后面的漏洞运营、确认、修复、核对逻辑、做回归测试，哪一步都省不了——告警一多、误报满天飞，研发天天被烦得直接指责安全。修复成本已经远远高于发现成本，安全从业者也需要思考。

![研发被安全告警烦死吐槽误报太多](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/is-knowledge-sharing-cheap-now/dev-security-false-positive.jpg)

所以有时候会想，既然什么都能交给 AI，懂知识、攒经验、保持学习能力到底还重不重要，还是干脆践行「大睡理论」，躺着等更强的 AI 出现就行了？真让你挑人，一个只会用 AI 的人，和一个经验丰富还懂 AI 的人，你会选哪一个？我前几天写过一篇[《0xdf 为什么还在手写代码》](https://madneal.com/post/0xdf-why-still-hand-coding/)，连在 Anthropic 做安全研究的 `0xdf`，刷 Advent of Code 2026 都要坚持自己一行行手写 Python，写完再放 Claude 出来对照，原因很实在——一年没正经写代码，手真的会生。

何况我一直有个顾虑：如果哪天 AI 不可用了怎么办？别人都说这种情况不存在，但真的不存在吗？A 厂的垄断行为还少吗，模型霸权真的不存在吗？强者愈强这件事，在 AI 时代只会愈演愈烈。

话说回来，哪天真断了 API，全天许愿师大概是最先失业的。

> `Co-authored-by: madneal + Gemini`
>
> 写了一整篇嫌弃转基因大豆油的文章，最后自己还是往里兑了点。
