---
title: "给 AI Agent 装一道本地隐私防火墙：privacyctl"
author: "Neal"
date: "2026-12-05T10:20:00+08:00"
summary: "用 100% 本地离线的 macOS CLI 工具 privacyctl 配合 Agent Skill，在将医疗票据、发票和敏感文档发给大模型前自动遮盖个人隐私字段与二维码，并彻底剥离 PDF 隐藏文字层。"
cover: "/img/privacyctl/hero.jpg"
tags: [AI Agent, 隐私安全, macOS, CLI, Go, Apple Vision]
categories: [安全]
draft: false
---

![privacyctl 本地 macOS 隐私防火墙概念图](/img/privacyctl/hero.jpg)

现在越来越多人在用 AI Agent（Claude Code、Codex、Antigravity 等）处理日常琐事：把一叠医疗门诊电子票据丢给 Agent 统计年度医保支出、把报销发票做成表格、或者让它帮忙审一份租房/劳动合同。

但用顺手之后，很容易忽略一个非常现实的隐私风险：

**当你把本地 PDF 或截图直接拖进对话窗口时，你的真实姓名、身份证号、医保编号、门诊号、银行卡号、手机号，也就一并原封不动地发给了云端大模型。**

就算自己手动涂抹，也常常踩两个坑：
1. **费时费力**：十几张电子票据、多页合同，一张张截屏打码太折腾。
2. **「假打码」隐患**：很多 PDF 批注工具只是在文字上方画了一个黑框，底层的 PDF 文本层和元数据完好无损，AI 或脚本一解析照样全能读出来。

为了解决这个问题，我把 **[privacyctl](https://github.com/madneal/privacyctl)** 改造成了一个 **100% 本地运行、开箱即用且内置 Agent Skill 的 macOS 脱敏命令行工具**，专门拦在「本地敏感文件」和「云端大模型」之间。

---

## 核心思路：先本地脱敏，再交给 AI Agent

`privacyctl` 不联网、不调云端 API、不依赖 Python 或 Poppler，是一个用 **Go + cgo** 编译的单二进制工具，直接调用 macOS 原生的 **PDFKit、Core Graphics、Image I/O 和 Apple Vision** 在本机完成 OCR 与精准打码。

接入 AI Agent 之后，整个处理链路变成这样：

![privacyctl × AI Agent 本地隐私防火墙处理链路](/img/privacyctl/pipeline.png)

整个过程中，**原件永远留在本地硬盘，云端大模型从头到尾只接触脱敏后的内容。**

---

## 为什么隐私性足够强？

在设计上，`privacyctl` 尽量把敏感数据暴露面压到最低：

- **100% 本地离线**：完全基于 macOS 系统自带的 Apple Vision 与图形框架运行，断网也能正常使用，没有任何遥测、账号或云端依赖。
- **原件只读、无状态处理**：逐页在内存中完成识别与打码，不建任务数据库，不留原件副本，也不生成可逆的「原文—占位符」对照表。
- **彻底剥离 PDF 隐藏层**：导出的 PDF 不是在原 PDF 上盖黑块，而是将打码后的像素重新构建为**图片型 PDF**，原来的文字层、附件和文档元数据全部剥离，杜绝「黑框下面还能复制文字」的假脱敏。
- **零原文泄露的预扫描**：`privacyctl scan` 只向标准输出打印页码、命中类别和归一化坐标 JSON，**绝不打印 OCR 原文**，适合脚本和 Agent 先行审计。

---

## 实战场景：哪些敏感信息会被精准保留与遮盖？

![医疗电子票据脱敏前后效果对比](/img/privacyctl/before-after.png)

以最常见的**医院电子门诊收费票据 PDF** 为例，我们真正想让 AI 看的是「诊察费/药品项、就诊日期、金额合计、医保统筹/自付/自费明细」，而不想暴露的是个人身份标识。

`privacyctl` 支持字级精确定位，**只遮敏感字段值，完整保留字段标签、金额、日期和周围上下文**：

| 票据/文档原文 | 自动脱敏后的 TXT 输出 |
| --- | --- |
| `交款人统一社会信用代码：310101********1234` | `交款人统一社会信用代码：[credit_code]` |
| `交款人 张三` | `交款人 [name]` |
| `医保编号：G12345678` | `医保编号：[document_number]` |
| `门诊号：0012345678` | `门诊号：[document_number]` |
| `公民身份号码 11010519491231002X` | `公民身份号码 [citizen_id]` |
| `加急联系：13800138000，费用50元` | `加急联系：[phone]，费用50元` |

目前默认自动覆盖的敏感类别包括：
- **居民身份证号（`citizen_id`）**：支持 15/18 位、末位 `X` 以及带 `*` 星号的部分掩码。
- **统一社会信用代码 / 纳税人识别号（`credit_code`）**：兼容个人票据中的星号掩码与企业 18 位信用代码。
- **带标签的个人姓名（`name`）**：支持 `交款人`、`姓名`、`患者姓名`、`复核人`、`收款人`、`联系人`、`Name` 等，并做了表头防误伤处理（如不会误遮 `性别：男` 或 `收款单位`）。
- **医疗与证件编号（`document_number`）**：覆盖 `医保编号`、`医保卡号`、`社保编号`、`门诊号`、`住院号`、`病历号`、`驾驶证号`、`客户/会员编号` 等。
- **手机号 / 座机号（`phone`）、银行卡 / 银行账号（`account`）、护照号（`passport`）**。
- **二维码与条形码（`barcode`）**：通过 Apple Vision 自动识别并在 `.pdf` / `.png` 输出中直接涂黑，避免电子票据二维码被扫码反查。

如果文档里还有头像、公章或手写签名等需要额外遮盖的区域，也可以随时用 `--mask` 手动补框。

---

## 四个高频使用场景

### 1. 医疗票据归档、医保账单与商保理赔核对
把一年攒下来的电子门诊/住院票据交给 Agent：Agent 先用 `privacyctl` 本地脱敏掉姓名、身份证/信用代码、医保编号、门诊号、复核人和收款人，只读取保留下来的费用明细、日期、统筹与自付金额，几秒钟就能帮你汇总出年度医疗支出表、核对商保理赔起付线与可报销项。

### 2. 差旅发票、银行流水与个人记账
面对杂乱的电子发票、银行电子回单和报销截图，先脱敏卡号、账号、手机号、户名和纳税人识别号，再让 Agent 提取日期、商户、类目和金额，自动整理成 CSV/Excel 报销单或月度财务复盘。

### 3. 合同与表单扫描件辅助审查
结构化合同和申请表里常包含带标签的姓名、身份证号、联系电话和银行账号。先用 `privacyctl redact` 脱敏常见敏感字段并快速复核（必要时用 `--mask` 补遮手写签名或无标签的自由文本信息），再把条款正文交给大模型排查风险。

### 4. 多模态截图排查与工单协助
有时候需要让多模态大模型看排版、表格或报错截图，但图里夹着手机号、客户编号、身份证号或二维码。直接输出图片型 `.pdf` 或 `.png`，自动涂黑敏感字段与二维码并剥离原 PDF 文本层和元数据，大幅降低隐私外泄风险。

---

## 30 秒安装并接入你的 AI Agent

### 第一步：通过 Homebrew 安装（macOS）

```sh
brew install madneal/tap/privacyctl
```

支持格式：
- **输入**：`.pdf`、`.png`、`.jpg`、`.jpeg`
- **输出**：`.pdf`（图片型 PDF）、`.png`（单页）、`.txt`（脱敏 OCR 纯文本）

### 第二步：启用内置的 AI Agent Skill

![privacyctl 与 AI Agent 本地脱敏集成工作流](/img/privacyctl/agent-workflow.png)

Homebrew 安装包已经把开箱即用的 `SKILL.md` 一并打包好了，执行两行命令软链接到全局 Skills 目录，以后 `brew upgrade privacyctl` 还会自动同步更新：

```sh
mkdir -p ~/.agents/skills/privacyctl
ln -sf "$(brew --prefix privacyctl)/share/privacyctl/SKILL.md" ~/.agents/skills/privacyctl/SKILL.md
```

启用之后，当你对 Agent 说「帮我汇总一下下载目录里这几张医疗发票的金额」时，Agent 会按 Skill 规范执行：
1. **优先避免直接读取原始 PDF/图片**；
2. 先在本地执行 `privacyctl redact invoice.pdf /tmp/safe.txt`（需要看版面时输出 `.pdf`）；
3. **只读取脱敏后的结果**来回答你的问题，并在完成后清理临时文件。

> 安全边界说明：Skill 本质是提示词级的**软约束**；如果希望做到硬性拦截（防止模型偶发绕过），建议在支持 `PreToolUse` Hook 的客户端中拦截敏感目录的直接读取，或将 `privacyctl` 封装为本地 MCP Tool、不向 Agent 开放通用文件读取权限。另外，本地 OCR 与规则匹配并非 100% 召回（受低清拍照、公章压字、无标签姓名等因素影响），对高度敏感文件仍建议结合 `privacyctl scan` 或快速目视复核后再上传。

### 手动命令行用法同样顺手

```sh
# 仅扫描命中类别与坐标 JSON（不输出任何原文）
privacyctl scan invoice.pdf

# 生成涂黑后的图片型 PDF（无隐藏文字层，自动遮盖二维码，支持覆盖输出）
privacyctl redact invoice.pdf safe.pdf

# 生成脱敏 OCR 纯文本，直接喂给大模型
privacyctl redact invoice.pdf safe.txt

# 字体较小时提高渲染 DPI，并用 --mask 手动补遮额外区域（如头像或签名）
privacyctl redact --dpi 300 --mask 1:0.82,0.08,0.14,0.18 invoice.pdf safe.pdf
```

---

## 写在最后

大模型和 AI Agent 帮我们省去了大量整理票据、核对文档的苦力活，但「好用」不应该以裸奔个人隐私为代价。把脱敏这一步沉到本地、做成 Agent 工作流里的默认前置动作，既不打断体验，也能真正守住敏感数据的边界。

项目完全开源（Apache-2.0 协议，部分规则与 Apple Vision OCR 逻辑改编自 Local Privacy Workbench），欢迎试用、提 Issue 或 Star 支持：

- **项目源码**：https://github.com/madneal/privacyctl
- **Homebrew Tap**：https://github.com/madneal/homebrew-tap
- **注**：当前版本依赖 macOS 原生 PDFKit 与 Apple Vision，仅支持 macOS（同时提供 Apple Silicon 与 Intel 预编译包）。
