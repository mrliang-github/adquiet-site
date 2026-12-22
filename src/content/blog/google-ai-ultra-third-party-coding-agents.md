---
title: "Google AI Ultra 开放直连 OpenCode 等 7 款工具：谷歌又送 30 天独立额度，还不扣主配额"
publishDate: "2026-12-10"
description: "解读 Google AI Ultra 30 天第三方 Coding Agent 试点规则，实测三步免 API Key 直连 OpenCode，并拆解免费数据条款、独立额度池、账号资格与防封红线。"
tags: ["AI 工作流","Google AI","Gemini 4","工具使用"]
sourcePlatform: "微信公众号"
source: "2026-12-10-GoogleAIUltra接入7款第三方CodingAgent.md"
---

![Google AI Ultra 直连 OpenCode 等 7 款工具封面](https://img.liangxiaoaitool.top/2026/12/ultra-3p-20261210-00-cover.png)

昨天（12 月 9 日），Google 发了一条让开发圈很多人直接喊“大善人”的公告：启动一个固定 30 天的试点（到 2027 年 1 月 9 日结束），个人 **Google AI Ultra** 订阅用户不用配 API Key，直接用自己的 Google 账号就能登录 7 款第三方 Coding Agent，把最新的 Gemini 4 全家桶接进去用。

首批进官方白名单的 7 款工具，不少都是大家比较熟悉的 Agent：**OpenCode**（Anomaly）、**OpenClaw**（OpenClaw Foundation）、**Amp**（Amp Frontier）、**fx**（Vercel）、**Hermes Agent**（Nous Research）、**omp**（Stencil Labs）和 **Pi**（Earendil）。

![Google AI Ultra 开放直连 7 款第三方 Coding Agent 官方公告头图](https://img.liangxiaoaitool.top/2026/12/01-google-blog-hero.png)

圈里反响这么大，很大一部分是同行衬出来的。今年年初到 4 月，Anthropic 刚一路加码，从服务端拦截、改条款到彻底堵死了消费级 Claude Pro 和 Max 订阅通过 OAuth 接入 OpenCode 等第三方工具的路，逼着开源项目删掉登录入口，想在第三方客户端里用 Claude 只能按量掏 API 钱。Google 这边偏偏反着来，直接把 7 家热门第三方工具请进官方通道，还顺手单划了一笔新额度。

我今天在 Mac 上的 OpenCode 里试着连了一下，确实几步就通了。把官方博客、AI Studio 用户指南和 Logan Kilpatrick 在 X 上的回复对了一遍之后，把能用到什么、怎么连，以及用之前得看清的 4 条限制整理在下面。

## 1. 这波到底送了什么，为什么算真羊毛

最划算的一点，是这笔第三方额度属于**额外新增的独立月度池**。7 款白名单工具和开放的模型共用这一份新额度，不管你在 OpenCode 或 OpenClaw 里跑了多少，**都不会扣** Google Antigravity、Gemini 网页和 App、以及 Google AI Studio 里原有的限额。平时主力待在 Antigravity 里写代码的人，等于这个月白多出一块能拿去试第三方工具的额度。

开放的模型也没藏着掖着，一共放了 4 款：

- **Gemini 4 Neon**（`gemini-4-neon`）：深度推理兼顾端到端速度，写代码和知识工作的主力。
- **Gemini 4 Carbon**（`gemini-4-carbon`）：最重的推理模型，适合长链条排错和复杂研究。
- **Gemini 4 Hydrogen**（`gemini-4-hydrogen`）：反应快、开销小，适合日常高频交互写代码。
- **Gemini 3.5 Flash-Lite**（`gemini-3.5-flash-lite`）：低延迟高吞吐，跑快速检索和轻量后台任务。

而且这笔试点额度花完了也不会立刻断档。个人 Google AI Ultra 订阅原本每个月就能在 Google AI Studio 里免费领一笔 Google Cloud / Gemini API 额度（Ultra 5x 每月 40 美元，Ultra 20x 每月 100 美元，每笔有效期 12 个月）。试点额度用光后，随时切回自己的付费 API Key 就能接着用，原来在 Antigravity 里的每周额度依然不受影响。

公告发出来后，几家合作方跟得也挺快。OpenCode 和 OpenClaw（官推写明 `12.6+` 版本支持）很快都发了适配更新，Nous Research 放出了 Hermes Agent 的登录指南，Pi 那边也第一时间发了图确认。

## 2. OpenCode 实测接入，三步免 Key 连上

整个连接过程比配 API Key 省事不少，我刚在 OpenCode 桌面端里走了一遍，基本就是点三下。

先打开 OpenCode 的设置页，点进左侧的「提供商」，往下看热门提供商列表，里面已经直接多出了 **Google AI Ultra plan**，点右边的「+ 连接」。

![OpenCode 提供商设置页里的 Google AI Ultra plan 入口](https://img.liangxiaoaitool.top/2026/12/02-opencode-provider.png)

点完会拉起系统浏览器，跳到 Google 的账号登录和授权页。选中有个人 Ultra 订阅的 `@gmail.com` 账号就行。这里顺手核对一眼页面上的应用名称，像图里这样写着「继续前往 OpenCode」就是官方通道。

![浏览器 Google 登录授权页显示继续前往 OpenCode](https://img.liangxiaoaitool.top/2026/12/03-google-oauth-opencode.png)

点确认授权，切回 OpenCode 主界面，右下角会弹出「Google AI Ultra plan 已连接」的提示。输入框下方直接就能切到 `Google AI Ultra plan` 分组下的模型，比如截图里选上的 `Gemini 4 Hydrogen`。

![OpenCode 已连接 Google AI Ultra plan 并选中 Gemini 4 Hydrogen](https://img.liangxiaoaitool.top/2026/12/04-opencode-connected-hydrogen.png)

如果是跑在远程 Linux 服务器、云开发机或者容器里，官方文档特别提了一嘴：Google 会把这次授权会话绑定在发起连接的那台机器上，直接把本地存好的凭证文件拷过去用不了。远程场景需要在那台机器上执行连接命令，配合 SSH 端口转发（`ssh -L <port>:127.0.0.1:<port> user@remote-host`），或者本地打开链接后，把最终跳转出的 `http://127.0.0.1:...` 回调地址贴回远程终端。另外，这个授权每 7 天需要重新连一次续期。

想取消授权也很方便，在工具设置里退出，或者去 Google 账号的第三方应用连接管理页直接断开，新请求会立刻失效。

## 3. 用之前，先看清这 4 条限制

### 1. 请求走免费数据条款，商业代码别往里塞

连接授权本身比较克制，官方只给了第三方工具「纯推理权限」（inference-only），不会动你的 Gmail、Google Drive、Google Chat、Gemini 聊天记录、Cloud Billing 或 API Key。

但看一眼数据条款就明白了：官方指南明确写着，通过个人 Ultra 订阅在第三方工具里发起的请求，适用的是 **Gemini API Unpaid Services（免费服务条款）**。意思是，你的提示词、代码上下文、工具调用记录和模型回复，**都可能被记录并用来改进和训练 Google 的产品与模型**。公告刚出，X 上也有开发者立刻把这条翻出来提醒大家避开私有仓库。

所以用法上最好分开：开源项目、个人折腾的小工具、测试脚本，用这波额度没问题；公司的业务代码、客户项目或者任何涉密仓库，别图省事用这个登录，换回绑定 Cloud Billing 的付费 API Key（走 Paid Services 条款）。

### 2. 额度只是“额外一小桶”，而且暂时看不到剩多少

别把这 30 天想成无限量白嫖。Google AI Studio 负责人 Logan Kilpatrick 在 X 官宣原帖里讲得很坦白，这只是给第三方工具划出来的一小桶月度额度（"a small monthly bucket for 3P harnesses"），想把 Ultra 的 Neon 额度用出最高性价比，主场依然是 Google Antigravity。

另外，目前还看不到剩余额度（官方文档写着 usage meter 正在路上）。7 个工具、4 个模型共用这一池，调 Carbon 或 Neon 这种大推理模型消耗会明显快很多，换任务时新开会话、日常小改动优先切 Hydrogen 或 Flash-Lite，能多撑一阵。

顺带提一句功能限制：通过这个订阅通道连进去，**不支持** Google Search 联网检索（`google_search`）、服务端 Deep Research、File Search、生图和 TTS，触发这些能力会直接返回 `400`、`403` 或零配额 `429`。遇到高频工具调用循环，也可能触发 1 分钟短时限流（等 15 到 60 秒重试就行）。

### 3. 只限个人 Ultra 主账号，家庭组和 Pro 用不了

这次试点只向**个人 `@gmail.com` 账号**开放，而且必须是单独订阅的 Google AI Ultra 个人用户，或者是付费家庭组的管理员本人，同时账号要满足 18 岁以上年龄验证，且所在地区同时支持 Google AI Ultra 和 Gemini API。

下面这些情况全部不在白名单里：

- Google AI Pro 和 Google AI Plus 订阅；
- Google 家庭组里的共享成员；
- Google Workspace、教育账号和 Google AI Ultra for Business。

家庭组还有个容易漏掉的细节：官方文档专门写了一条提示，哪怕你的个人 Gmail 账号自己单独买了 Ultra，只要这个号同时作为非付费成员挂在别人的 Google 家庭组里，授权页面依然可能直接拦截。

再加上试点固定到 **2027 年 1 月 9 日** 结束，后面续不续期、名单和额度怎么调都是未知数。手里原本没有 Ultra 的人，真没必要为了这 30 天专门去冲一份订阅。

### 4. 认准官方白名单，别和“偷用 Antigravity 登录”混在一起

过去一段时间，社区里有不少非官方插件或反代工具，靠复用 Antigravity 的 OAuth Token 去接第三方客户端。这次 Google 在文档里把红线标得很硬：本次官方开放的通道和 Antigravity 完全独立，只允许在这 7 款白名单工具里通过内置的 `Google AI Ultra plan` 入口登录。

怎么确认自己走的是正路？就看前面截图里浏览器跳出来的 Google 授权页：官方连接一定显示的是合作工具自己的名字和 Logo（比如 OpenCode、Hermes Agent），**绝不会显示 Antigravity**。如果继续拿非官方插件、反代去套 Antigravity 的登录态，或者把 Ultra 订阅接到白名单之外的工具里，依然违反条款，轻则永久取消这项第三方接入资格，重则连 Antigravity 一起被封。

如果你平时用的是 **T3 Code**，官方文档也顺手解释了一句：T3 Code 走的是官方 Antigravity 运行时和 ACP 协议，本来就直接走 Antigravity 自己的额度，不需要来占这 7 家试点的月度池子。

整体看下来，这次试点对本来就有个人 Google AI Ultra 的人来说，就是多了一笔能直接在 OpenCode、OpenClaw 这类工具里用 Gemini 4 的独立额度，拿来写个人项目或者开源小工具挺顺手，反正不扣 Antigravity 主配额，1 月 9 号前连上试试就行。

平时写公司商业项目，或者手里只有 Google AI Pro 的话，直接在 Google AI Studio 领套餐自带的每月 API 额度（Pro 每月 10 美元，Ultra 每月 40 美元或 100 美元），配成付费 API Key 用更省心，既不受这 7 家名单和 30 天时间限制，也不用担心免费数据条款的问题。

我是良逍，平时主要记录自己实测过的 AI 工具、独立开发踩坑和产品上线的过程。
