---
title: "改个大小写，就能接管 LiteLLM 网关"
author: "Neal"
date: 2026-12-19T14:46:00+08:00
summary: "LiteLLM Proxy 披露 5 个安全公告，最高 CVSS 9.9（GHSA-6g5v-v6mm-qqfv）：请求头大小写解析不一致让任意虚拟 Key 绕过校验、窃取主密钥与上游 API Key；附 2024–2026 高危漏洞时间线及 1.114.1 升级排查建议。"
cover: "https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/litellm-proxy-cvss-9-9-bypass/hero.jpg"
tags:
  - LiteLLM
  - AI安全
  - LLM网关
  - 应用安全
categories:
  - 安全
draft: false
---

12 月 18 日，开源 AI 网关 LiteLLM 一次性披露了 5 个代理层安全公告，目前都没有分配 CVE 编号。其中危害最高的是 [GHSA-6g5v-v6mm-qqfv](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv)，CVSS 评分直接给到了 9.9（Critical）：只要手里有任意一个合法的虚拟 Key（哪怕被限制成只能调单个模型），就能绕过请求体校验，拿到网关里存着的上游模型 API Key 和主密钥（master key）。

根因是一个很典型的解析不一致问题（CWE-436）。LiteLLM Proxy 处理请求时会读两次请求体：第一次在鉴权阶段，用来检查虚拟 Key 权限、拦截不允许调用方私自指定的字段；第二次在具体路由的 handler 里。问题在于两处逻辑对 `Content-Type` 大小写的处理不统一。如果请求头里带一个混合大小写的表单类型（例如 `application/x-www-Form-urlencoded`），鉴权层会把请求体当成空的，所有字段限制对着空对象直接放行；紧接着路由层又把同一份请求体按 JSON 解析并执行了。

![LiteLLM 极简机制示意图](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/litellm-proxy-cvss-9-9-bypass/flow.jpg)

只要命中的路由会在 handler 里二次读取请求体，攻击者就能把恶意字段塞进去。具体能做到两件事：一是把发往模型厂商的请求地址（`api_base`）改指到自己控制的服务器，或者打向内网接口，网关会老老实实把配置好的上游模型 API Key 带过去；二是直接读取代理进程的环境变量，把 `master key`、数据库连接串和云凭据一起倒出来。

拿到 `master key` 就等于接管了整个网关的管理权限。根据 [The Hacker News 报道](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html)，报告方 Vero Security 同步放出了 PoC：拿到主密钥后，借助 LiteLLM 自带的日志回调和默认 guardrail 功能，可以旁路复制流量，甚至篡改模型返回内容、往里面注入工具调用。他们在实验环境里演示过，接入该网关且处于 auto 模式的 Claude Code 会直接执行被注入的命令。不过这次演示是在研究者的测试环境里跑通的，目前官方公告和报道里都还没有确认在野利用。

同批披露的另外 4 个公告还包括一条数据库日志注入提权链（CVSS 8.8，老版本里存在无 Key 触发路径，已在 `1.108.21` 和 `1.111.1` 先行关闭），能创建 `proxy_admin` 账号并逃逸 `custom_code` guardrail 沙箱在容器内执行命令，以及利用认证失败请求伪造扣费打爆全局预算（CVSS 8.2）和 OAuth MCP 自动发现触发的 SSRF（CVSS 7.5）。

LiteLLM 近三年出过的高危漏洞不少，按时间线理一下：

- 2024 年 4 月：`CVE-2024-2952`，`/completions` 处理 `chat_template` 触发 Jinja SSTI，可直接 RCE。
- 2024 年 6 月：`CVE-2024-5225`、`CVE-2024-4890` 两起 SQL 注入，以及 Google KMS 场景下 `eval` 导致的 `CVE-2024-4889` RCE。
- 2025 年 3 月：`CVE-2025-0628`，授权校验缺陷让任意普通账号直接提权为 `PROXY ADMIN`。
- 2026 年 3 月：CI/CD 中的 Trivy 遭入侵导致 PyPI 凭证泄露，恶意版本 `1.82.7` / `1.82.8` 通过 `.pth` 窃取云凭证、SSH 密钥和 K8s Token。
- 2026 年 4 月：`CVE-2026-42208`（CVSS 9.3），`Authorization: Bearer` 鉴权路径认证前 SQL 注入，公开索引后 36 小时就在野遭定向利用。
- 2026 年 6 月：`CVE-2026-42271`（CVSS 8.8），低权限 Key 触发命令注入，被列入 CISA KEV 已知在野利用目录。
- 2026 年 9–10 月：`CVE-2026-84377` / `CVE-2026-59823`（请求体嵌套 `user_config.api_base` 绕过黑名单偷上游 Key）和 `CVE-2026-35029`（只读/低权限用户越权接管管理员并 RCE）。
- 2026 年 12 月：也就是本次 `GHSA-6g5v-v6mm-qqfv`（CVSS 9.9）等 5 个公告，换成了 `Content-Type` 大小写解析不一致绕过校验。

代理、计费、MCP 和自定义 guardrail 全塞在一个进程里，又同时管着所有上游模型的 API Key，代码路径一多，鉴权和校验很容易顾此失彼，一旦出洞影响面也大。

修复版本覆盖四条分支：`1.108.33`、`1.112.9`、`1.113.7` 和 `1.114.1`（企业私有镜像源里的 `v1.108.23-lts-enterprise.1`、`v1.112.1-enterprise.1` 及之后版本在两周静默期内已包含修复）。前几天刚为了另一个公告升到 `1.114.0` 的实例依然受影响，得再提到 `1.114.1`；另外不要把 `general_settings.parse_request_body_like_route` 设为 `false`，否则会把 9.9 分的旧解析行为重新打开。

暂时没法立刻停服升级的，可以先在前面的反向代理或负载均衡上拦掉 `Content-Type` 媒体类型非全小写的请求；带数据库的实例可以临时把 `disable_spend_logs` 和 `disable_error_logs` 设为 `true` 并停用 `custom_code` guardrail。如果 LiteLLM 之前暴露在公网或不可信内网里，光升级并不会清掉已泄露的密钥或被新建的管理员账号，升完记得翻一遍边缘日志和 spend logs 里的 `api_base`、`call_type` 记录，有异常就把 `master key`、上游 API Key 和环境变量里的凭据全部轮换一遍。
