---
title: "一个 JSON.parse 就能打崩 Node.js 26"
author: "Neal"
date: 2026-12-18T12:45:00+09:00
summary: "Node.js 26 内置的 V8 14.6 解析深层嵌套异常 JSON 会触发内存破坏（CVE-2026-143945），try/catch 拦不住。现有 RCE 利用条件较苛刻，挂了 nginx 就跑不通，但 DoS 零门槛，26.x 用户仍建议尽快升至 26.15.1。"
cover: "https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/nodejs-26-json-parse-rce/hero.jpg"
tags:
  - Node.js
  - V8
  - CVE
  - 应用安全
categories:
  - 安全
draft: false
---

Node.js 官方在 12 月 17 日打破了“周四周五及节前不发安全公告”的惯例，针对内置 `JSON.parse()` 的高危内存破坏漏洞 `CVE-2026-143945` 发了[紧急通告](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability)。补丁其实早就在 12 月 12 日作为常规版本 `26.15.1` 发出来了，但官方在打包之后才确认它能打到远程代码执行（RCE），只好专门发公告催大家别把这次更新当普通小版本拖着。

问题出在 Node.js 26 打包的 V8 14.6 引擎里。当 `JSON.parse()` 拒绝某些深层嵌套的畸形 JSON 时，底层解析器会把引擎内部状态留在不一致的位置上。JS 层面看起来一切正常，照样会抛出一个 `SyntaxError`，但底层进程的内存已经坏了。拿 `try / catch` 包住调用没用，就算业务代码里压根没手写 `JSON.parse()`，Express、Fastify 这些框架的 JSON body parser 也会在进路由和鉴权之前先帮你调一遍。

![Node.js 26 JSON.parse 漏洞机制与影响边界](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/nodejs-26-json-parse-rce/flow.jpg)

虽说官方在一个极简 HTTP 应用的 `26.15.0` 二进制上复现了 RCE，但目前披露的这套利用链门槛并不低，必须同时满足三个条件：

1. 请求直连 Node.js，前面不能有 HTTP 反向代理（官方实测挂一层 `nginx` 这套 RCE 就失效了）；
2. 接口会把解析后的 JSON 原样或包装后吐回响应体，让攻击者控制响应大小来配合内存布局；
3. 依赖目标机器具体的 Node.js 小版本、系统和架构（底层二进制的内存偏移不同），换个版本或系统环境就得重新适配利用链。

线上服务前面通常都挂着网关或反向代理，直接被通用 payload 扫全网 RCE 的概率并不高。不过哪怕前面有 `nginx`、接口也不回显，只要有未认证接口在收 JSON，把进程打崩做 DoS 依然几乎没门槛；官方也提醒这三条只是当前 PoC 的限制，底层毕竟是内存破坏，不排除后续出现更通用的利用方式。

受影响的范围集中在 `Node.js 26.x`（直到 `26.15.0`）以及 `27.0.0-alpha.0.3.0` 及之前的 alpha 构建。还在跑 `Node.js 22` 和 `24` LTS 的机器不受影响，它们带的 V8 版本更旧，里面没有这段有问题的代码。这个漏洞是研究者 Tyler Nighswander 借助 Claude 和 Anthropic Research 联合报给官方的，上游 V8 已经通过 commit `c00d450dc609` 修掉，Node.js 在 PR `#68338` 里做了回迁。

排查和修复都很直接：在宿主机、容器和 CI runner 里跑一遍 `node --version`，只要是 `v26.15.0` 及以下的 `26.x`，直接升到 `26.15.1` 或更新版本（`27 alpha` 升到 `27.0.0-alpha.0.4.0`）。记得检查 Dockerfile 里锁死的基础镜像版本，重新构建后把所有常驻进程都重启一遍，避免老进程还在内存里挂着。
