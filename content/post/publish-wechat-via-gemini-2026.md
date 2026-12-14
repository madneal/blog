---
title: "2026 年了，还手搓公众号文章吗"
author: "Neal"
date: "2026-12-14T22:00:00+08:00"
summary: "用 Gemini 配合固定 IP VPS 上的 wenyan serve 和 Caddy，半小时打通公众号自动排版、传图与草稿箱推送的完整踩坑记录。"
cover: "https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/publish-wechat-via-gemini-2026/hero.jpg"
tags: [AI Agent, Gemini, 微信公众号, wenyan-cli, Caddy]
categories: [开发]
draft: false
---

![通过 Gemini 与 wenyan serve 自动推送微信公众号草稿箱](https://cdn.jsdelivr.net/gh/madneal/blog-image@main/images/publish-wechat-via-gemini-2026/hero.jpg)

刚才在 Gemini 里写完一篇关于 `0xdf` 在 Advent of Code 2026 里手写代码的文章，顺手还让它配了三张漫画插图。按以前的习惯，接下来就得把 Markdown 拷到本地、跑排版工具、打开预览页点复制，再切到公众号后台新建图文、传封面、调整摘要、把正文粘进去检查一遍有没有丢样式。

做到一半觉得实在有点蠢。写稿和配图都在对话框里完成了，最后这一公里还要自己当人形搬运工。干脆直接问 Gemini，能不能把发公众号这件事做成 skill，以后写完直接推到草稿箱。

折腾了大概半小时，链路真跑通了，刚才那篇 `0xdf` 的文章已经躺进了我的公众号草稿箱。趁着热乎，把整个方案取舍和踩到的几个小坑记下来。

## 卡在第一关：动态出口 IP 和微信白名单

最开始的思路很直接：写一个纯 Python 的 skill，调微信官方的 `stable_token`、`add_material`、`uploadimg` 和 `draft/add` 几个接口，把封面图裁成 `900×383`、正文图片自动上传替换成 `mmbiz.qpic.cn` 链接，直接生成草稿。

脚本很快写完，本地 dry-run 也过了，真准备推的时候撞上了微信的老规矩——IP 白名单校验（现在 `AppSecret` 和 API IP 白名单已经从旧后台迁到了微信开发者平台 `developers.weixin.qq.com/platform/`）。Gemini 运行脚本的远程沙盒是临时云端容器，每次开新会话出口 IP 都在变。总不能以后每发一篇文章，先查一遍当次沙盒的公网 IP、去微信开发者平台加白名单，再把 `AppSecret` 粘进对话框里，那比手动复制粘贴还麻烦。

摆在面前的无非两条路。一条是改用浏览器自动化直接操作公众号后台，免配密钥和白名单，但微信后台登录态隔几天就会失效，免不了要扫码，富文本编辑器粘贴代码块的稳定性也一直看运气。另一条是在自己固定 IP 的 VPS 上架一层轻量中转，把白名单和凭证固定死。

## 现成的轮子：`wenyan serve`

原本都准备手写一个 Python 中转服务了，突然想起自己之前在 GitHub 上已经整理过一个基于 `wenyan-cli`（`@wenyan-md/cli`）的 `wechat-publish` skill。

翻出来一对照，完全没必要重复造轮子。`wechat-publish` 本身已经把 Hugo Frontmatter 解析、8 套排版主题（默认 `lapis`）、语法高亮和一键复制预览都做好了，更关键的是 `wenyan-cli` 原生自带 `wenyan serve` 服务端模式，就是专门给无固定 IP 环境和自动化发文准备的。

于是直接放弃自研中转脚本，把 GitHub 仓库里的 `wechat-publish` 原样导入到 Gemini 里，VPS 上只跑官方的 `wenyan serve`。

## 套一层 API Key 到底有没有意义

在 VPS 上配 `/etc/wenyan/api-key` 的时候，我自己也琢磨了一下：用这个鉴权 Token 去调 VPS 上的 `AppID` 和 `AppSecret`，跟直接把凭证给云端 Agent 有什么区别？

想清楚其实差别挺具体的。工程上不用多说，不走固定 IP 的 VPS 根本过不了微信的 `40164` 报错；而在权限边界上，微信的 `AppSecret` 属于最高级开发凭证，群发、删素材、改自定义菜单、拉粉丝和留言数据全都能调，`wenyan serve` 对外只暴露了上传临时文件和写入草稿箱（`draft/add`）的接口，相当于一层降权代理。哪怕这个 `api-key` 哪天不小心泄了，最坏情况也只是草稿箱里多几篇垃圾草稿，发不出去也删不掉已有数据，在 VPS 上换一行密钥就能秒级吊销，不用动微信后台的 `AppSecret`。

## VPS 配置和踩到的几个小坑

服务端部署本身很简单，装系统级 Node.js 22 LTS，再全局装 `@wenyan-md/cli`（顺手漏加 `sudo` 吃了个 `EACCES` 权限报错，补上就行）。凭证和鉴权密钥分开放在 `/etc/wenyan/` 下，权限收紧到 `600`：

```bash
openssl rand -hex 32 | tee /etc/wenyan/api-key
chmod 600 /etc/wenyan/api-key
```

`systemd` 启动时用了 `--api-key-file /etc/wenyan/api-key`，避免密钥直接出现在 `ps` 进程列表里。翻了一下官方文档，如果这个文件为空或不可读，服务端会直接拒绝启动，不会静默退化成无鉴权模式，这点设计得挺稳妥。

```ini
[Service]
Type=simple
EnvironmentFile=/etc/wenyan/wechat.env
ExecStart=/usr/bin/wenyan serve --port 3000 --api-key-file /etc/wenyan/api-key
Restart=on-failure
RestartSec=3
```

反向代理选了 Caddy，图它能自动申请和续期 Let's Encrypt 证书，配置文件只需要三行。不过真正配通的过程中还是连续踩了三个小坑：

第一个是在腾讯云 DNSPod 加子域名 A 记录时，顺手把 VPS 的 IP 填进了“主机记录”栏、把“记录值”留空了，保存前看了一眼预览才发现填反了。

第二个是执行 `systemctl reload caddy` 直接报错。查了一下才想起来，这台机器的 443 端口已经被别的服务占了。为了不动原有服务，直接在 `Caddyfile` 里加了全局配置把 HTTPS 挪到了 8443 端口：

```caddyfile
{
    https_port 8443
}

wenyan.yourdomain.com {
    reverse_proxy 127.0.0.1:3000
}
```

第三个坑最隐蔽：8443 监听起来后，从外网测健康检查依然连不上。排查发现云防火墙只放行了 8443，没开 80 端口，Caddy 走不了 Let's Encrypt 的 HTTP-01 验证，根本签不出证书。去控制台把 TCP 80 补开、重启了一下 Caddy，十几秒后 `GET /health` 就返回了 `200`，不带 Key 调 `POST /publish` 也正常拦下了 `401`。

## 最后一公里的小插曲

服务端通了，回到 Gemini 准备正式推送那篇 `0xdf` 文章，结果沙盒里又掉了个链子：容器自带的 Node.js 是 v18，而新版 `@wenyan-md/cli` 依赖了 Node 20+ 的 API，本地 CLI 跑不起来。

好在 `wenyan serve` 的 HTTP 协议非常干净，翻了一下它的服务端源码，整个发布流程就三步：

1. 把封面图和正文配图依次 `POST /upload`，拿到服务端返回的 `asset://<fileId>`。
2. 把排版好的 HTML 里的本地图片路径替换成对应的 `asset://` 地址，连同标题、作者、摘要、封面一起封装成一个 JSON 文件，再 `POST /upload` 传上去。
3. 带着这个 JSON 的 `fileId` 调一次 `POST /publish`，剩下的微信素材上传和草稿写入全部由 VPS 接管。

用沙盒里自带的 Python 3 写了几十行代码直接调接口，几秒钟后就拿到了成功的返回值。切到微信公众平台刷新草稿箱，标题、作者、`900×383` 封面图和三张正文插图已经原封不动地躺在了里面。

## 写在最后

回过头看，整套流程里最花时间的反而是开防火墙、挪端口、查证书验证这些运维杂活，真正推文章只用了几秒钟。以后再在 Gemini 里写完稿子、生成配图，直接把 `api-key` 临时发过去推一下就行（不落盘、也不存记忆），我只负责最后在手机上预览一遍点群发。

写文章这件事，选题、查资料、把关内容和语气还是得自己来，但排版、裁封面、传图、复制粘贴这些纯体力活，到了 2026 年确实没必要再一遍遍手搓了。
