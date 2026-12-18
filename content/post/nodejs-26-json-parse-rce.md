---
title: "Node.js 26 的 JSON.parse 爆出 RCE"
author: "Neal"
date: 2026-12-18T12:45:00+09:00
summary: "Node.js 26 内置的 V8 14.6 在解析深层嵌套异常 JSON 时会触发内存破坏（CVE-2026-143945），try/catch 拦不住，可致崩溃甚至 RCE，需尽快升级至 26.15.1。"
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

Node.js 安全团队已经在一个跑着极简 HTTP 应用的官方 `26.15.0` 二进制上复现了 RCE。不过从目前披露的利用样本来看，打通 RCE 需要同时满足几个条件：接口会把解析后的 JSON 原样或包装后吐回响应里（让攻击者控制响应体大小）、针对精确的 Node.js 二进制版本适配，而且请求直连 Node.js。官方测试里只要前面挂了一层 `nginx` 反向代理，这份 RCE 利用就没跑通。但挂了 `nginx` 照样能被未认证请求直接打崩进程（DoS），官方也明确提示这只是当前报告样本的限制，不排除存在其他利用路径。

受影响的范围集中在 `Node.js 26.x`（直到 `26.15.0`）以及 `27.0.0-alpha.0.3.0` 及之前的 alpha 构建。还在跑 `Node.js 22` 和 `24` LTS 的机器不受影响，它们带的 V8 版本更旧，里面没有这段有问题的代码。这个漏洞是研究者 Tyler Nighswander 借助 Claude 和 Anthropic Research 联合报给官方的，上游 V8 已经通过 commit `c00d450dc609` 修掉，Node.js 在 PR `#68338` 里做了回迁。

排查和修复都很直接：在宿主机、容器和 CI runner 里跑一遍 `node --version`，只要是 `v26.15.0` 及以下的 `26.x`，直接升到 `26.15.1` 或更新版本（`27 alpha` 升到 `27.0.0-alpha.0.4.0`）。记得检查 Dockerfile 里锁死的基础镜像版本，重新构建后把所有常驻进程都重启一遍，避免老进程还在内存里挂着。
