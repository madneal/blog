---
title: "假面试连穿币安和 1Password"
author: "Neal"
date: 2026-12-21T15:00:00+08:00
summary: "1Password 刚公布 11 月入侵复盘：研发在个人电脑跑假面试测试题，却借 SSH 和 CI/CD 规则空子 5 天打穿生产。对比 10 月币安 63.4 亿美元失窃案，真正被撕开的都是研发凭证与发布链路。"
cover: "https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/fake-interview-binance-1password/hero.jpg"
tags: ["安全", "DevSecOps", "1Password", "Binance", "CI/CD"]
categories: ["安全"]
draft: false
---

12 月 17 日，1Password 公开了 11 月后端入侵事件的完整复盘。看完时间线会发现，它的入口和 10 月底币安那起 63.4 亿美元失窃案几乎是一个模子刻出来的：都是伪装成正规招聘方，丢给研发一个带恶意代码的「面试编程题」仓库，再顺着研发手里的长效凭证一路打进生产环境。

币安那起，FBI 已归因于朝鲜黑客组织 TraderTraitor。攻击者 6 月先借篡改的 AI 编程工具 Homebrew 安装包摸清钱包团队人员名单，9 月走完 HR 视频一面和假 CEO 二面，把藏了 0-day 载荷的测试仓库送进了研发的公司电脑，随后借助内部 AI 工具横向控住钱包运维同事的机器，拿到容器部署 Token，直接拉起恶意容器调用内部签名服务。

1Password 这起官方尚未归因，节奏快得多，从 11 月 14 日中招到 19 日恶意代码上线，前后只隔了 5 天。1Password 这名研发其实还算有安全意识，是在个人电脑上跑的测试代码。但个人机和公司配发的 Linux 办公机之间留着一条 SSH 连接，而那台 Linux 机器又没装全套安全组件，攻击者顺着通道跳进去，顺手拿走了内部 GitHub 组织的 GitHub CLI OAuth Token。

![1Password 攻击链路示意](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/fake-interview-binance-1password/attack-chain.png)

拿到 Token 之后，后面两步全打在 CI/CD 的盲区上。攻击者先在未受保护的分支改写 GitHub Actions workflow，借 CI 日志直接打印出仓库级 Secrets，套出 3 把带代码和发布写权限的 GitHub App 私钥；所以哪怕后来被盗 OAuth Token 被吊销，他们手里依然握着后路。紧接着，因为 1Password 今年年中刚从 GitLab 迁移到 GitHub，Tag 保护规则是按仓库逐个配的，存在漏网之鱼。虽然合并代码要过第二人 PR 审批，但发布流水线默认只要打了 Release Tag 就当成已审核代码直接构建上线。

11 月 19 日，攻击者把未审核的恶意 commit 打上 Tag、删掉测试步骤，21 分钟内触发了 3 次生产部署。恶意版本上线 1 秒后就开始把 `users` 和 `file_references` 两张表的部分行写成文件放进客户附件桶，全程没直连数据库和存储，直接劫持现有 API 路由，用服务自带的 CDN 密钥签发 24 小时下载链接，从 CDN 把文件拉走。好在 1Password 的应急团队 24 分钟内完成回滚，加上零知识架构下主密码和 Secret Key 不落服务器，加密保险库本身没受影响，损失兜在了美国区部分账号元数据和私有源码里。

1Password 事后给了几刀很干脆的整改：技术层面直接封死对公司设备的入站远程连接，全面淘汰内部 Linux 办公机，组织级锁死只有获批自动化流程才能打 Release Tag，发布凭证也改成仅对已审核代码按单次 Job 签发。

假面试这种社工手法很难彻底防住，指望研发永远不中招不太现实。币安和 1Password 这两起事故，核心问题都是权限隔离没做到位：个人机能直接 SSH 到工作机，未审核分支能读到发布 Secrets，开发侧机器还能横向摸到容器部署和钱包签名权限，几个环境之间的边界其实没隔开。与其指望每个人都能识破假面试，不如把个人设备、研发环境和生产核心的权限切干净，至少单点出事的时候，不至于一路穿到线上。

话说回来，假面试能接连钓到币安和 1Password 的研发，说到底还是现在工作太难找了。
