---
title: "谷歌 Antigravity 多 Agent 怎么用：/swarm 最佳实践"
publishDate: "2026-12-11"
description: "对照官方文档与公开压测讲清 Orchestrator 与 /swarm 的分工边界，总结多 Agent 并行防爆额的 4 个配置动作、开箱提示词模板与两个公开案例复盘。"
tags: ["AI 工作流","Antigravity","Google AI"]
sourcePlatform: "微信公众号"
source: "2026-12-11-Antigravity实战02-Swarm多Agent并行与最佳实践.md"
---

![谷歌 Antigravity 多 Agent 怎么用：/swarm 最佳实践封面](https://img.liangxiaoaitool.top/2026/12/antigravity-p2-20261211-00-cover.png)

上篇写完权限拦截、`/plan` 和 `Orchestrator` 双模型接力，结尾本来就留了个话头，中篇接着聊多 Agent 并行，也就是 `/swarm`。

动笔查资料前，我一开始也以为这俩搭在一起挺无敌：`Orchestrator` 会自动派便宜模型去写代码，再加上 `/swarm` 多开，不就能同时拉出好几个便宜模型一起干活，又快又省额度吗？

对着 Google 官方文档、客户端里的调度说明，又翻了两份海外开发者的公开实测，发现想反了。`Orchestrator` 确实能省额度，但 `/swarm` 默认压根不会自动切便宜模型。小需求手痒拉群，跑得更慢不说，额度掉得还比单聊快好几倍。

## 1. 为什么开多 Agent（/swarm）反而更费额度，什么时候才该用

敲下 `/swarm` 之后，你当前的对话会退成总管，再去拉几个新开的独立工人（Worker）同时干活。所有套餐（包括 Free、Plus、Pro 和 Ultra）在 Antigravity 桌面端、命令行 `agy` 和云端 Remote Agents 里都能直接用，不过它目前还在预览阶段，官方说明里直接标了 `Quota Heavy`。

最容易踩错的是一条默认规则：**所有并行干活的工人，默认直接继承你当前会话正在用的模型**。系统明确限制了总管不能为了省钱私自给工人降级，除非你在提示词里开口指定。如果你平时挂着 `Gemini 4 Neon` 的 `Extra` 档或者 `Gemini 4 Carbon` 直接敲 `/swarm`，等于一口气开了三五个顶配窗口同时往外烧 5 小时滚动额度，很快就会见底。

独立开发者博客 ai-muninn 在 11 月 23 日用 `agy CLI 1.5.14` 拿真实的中等代码工单（L2 tickets）做过一组测试。同一批题，所有合规跑法都拿了 100% 满分，消耗却差了 6 倍多：单聊开 `Gemini 4 Hydrogen (High)` 平均 163 秒跑完，只扣 1.20 点 5 小时额度；开 `/swarm` 并行加验收平均跑了 460 秒，扣掉 7.71 点额度。

活本来不大时，时间全花在总管派活、工人回传和来回等验收上了，一条对话顺手就能改完的事，硬拉多 Agent 反倒拖慢节奏。

Antigravity 里带多代理能力的指令不止 `/swarm` 一个，平时按手头任务的大小和性质选就行：

| 模式 | 适合干什么 | 怎么跑、费不费额度 |
| --- | --- | --- |
| 单线程默认对话 | 改文案、修小错、单文件调整 | 1 个 Agent 从头做到尾，最省 |
| `Orchestrator` | 日常 80% 的跨文件开发与修 Bug | 同一对话里强模型规划配轻模型执行，比单跑 Carbon 省约 24% 额度 |
| `/boost` | 单个特别难缠的 Bug 或并发问题 | 助手轮流改方案、找漏洞、复测，死磕一个点，耗额较高 |
| `/swarm` | 能按文件干净拆成 2 到 5 块的大活 | 多个工人并行干活再配独立检查员，按人数成倍耗额 |
| `/run-workflow` | 固定清单批量处理几十个文件 | 自动写 Python 脚本分步或并行跑，Agent 间不闲聊，可按步指定轻模型 |
| `/teamwork` | 跨天推进的大重构或整仓迁移 | 先访谈定范围再按里程碑多轮审核，耗时和耗额都最大 |

日常 80% 的开发留在单聊或 `Orchestrator` 里已经够用。只有当一个需求能按文件清楚切出 2 到 5 块各自写不打架，同时几块之间又要对齐接口、需要专门拉个人在合并前挑毛病跑测试时，开 `/swarm` 才划算。

## 2. 真要用多 Agent 并行，记住这 4 个配置动作

动手配之前，顺带把 `/swarm` 后台怎么转摸清：你敲下指令后，当前这条对话变成总管，它自己不写业务代码，专门负责切任务、发简报和收口；每个工人都是全新开启的独立对话，只看自己分到的那份简报，不背前面几十轮闲聊上下文；工人多于两个时，总管还会拉一个专门看 diff、跑测试但不改产品代码的 `@verifier` 检查员。

所有人不私下传话，进度和接口改动全按顺序发在一张公共公告板上，靠 `@名字` 叫醒对应的人。干完手头活的工人会切到 `waiting` 休眠状态挂在板上，休眠期间不扣 Token，谁叫它才醒来。

真要开，动手前把这四件事定下来就行。

第一，**先在单聊把方案钉死，确认 Git 干净再开。** 脑子里只有一个模糊想法时别直接敲 `/swarm`，几个工人会各猜各的，越写越偏。先在普通单聊里敲一次 `/grill-me`，让它逐个把含糊点问清楚，接着用 `/plan` 把接口约定和文件归属写明白。动手前顺手跑一眼 `git status`，把没提交的改动 commit 或 stash 干净，万一并行改偏了，一条命令就能退回原地。

第二，**把模型分工直接写进提示词。** 既然默认不会自动降级，想要“贵模型统筹、便宜模型并行写代码”，就得自己在提示词里明说。主会话挂 `Gemini 4 Neon` 或 `Gemini 4 Carbon` 当总管，提示词里直接指定并行写代码的工人全用 `Gemini 4 Hydrogen`，负责挑毛病的 `@verifier` 留给 `Gemini 4 Neon`，或者干脆换成 `Claude Opus 5.5`、`Claude Sonnet 5.5` 做跨模型审查。这样既能把并行编码的大头额度压下来，也能借另一家模型揪出同模型容易放过的边界问题。

第三，**人数控在 2 到 5 个，文件归属写死，容易撞车的活开独立副本。** 强耦合的一两份文件别硬拆；能拆开的直接在提示词里点名谁负责哪几个文件，公共配置和入口文件只归一个人改。如果几个工人需要同时改关联目录，或者要并行跑 `cargo`、`bazel` 这类带文件锁的编译测试，直接在提示词里要求让编码工人各自用独立工作副本（isolated Git worktree / working copy），等合并回主目录、验收通过后再清理。注意在 `/swarm` 里执行 `kill` 是永久删除工人，连同它名下的独立副本也会一起清掉，千万别在合代码前误删；暂时没活的工人留在 `waiting` 状态本来就不花额度。

第四，**给 `@verifier` 一条死命令，看盘和中途切模型别弄错。** 别写“写完顺手检查一下”，不然工人和检查员会为了代码风格在公告板上反复拉扯好几轮。直接写死必须跑通的命令，比如 `npm test`、`pytest`、`go test -race ./...`，前端页面就直接要求起本地服务配合 `/browser` 检查零 console 报错，并注明“全部通过立刻发 `[done]` 停手，不做额外润色”。

跑起来之后，桌面端和命令行 `agy` 的看盘入口不太一样：

- **Antigravity 桌面端**：点总管回复末尾的 `Open the Swarm UI`（或者点顶部 Overview 选 `Plugins` 下的 `Swarm`），右侧面板里 `Board` 看实时公告、`Members` 看各成员状态和模型（点任意成员就能打开独立窗口单独插话纠偏）、`Graph` 看谁 `@` 了谁以及时间轴回放。
- **命令行 `agy`**：输入框下面会挂一行状态条，敲 `/swarm board` 或按 `Alt + S`（macOS 终端需把 Option 设为发送 Meta）切进全屏看板；在主提示符直接打 `@工人名 你的要求` 就能单独给某个工人补话，平时随时敲 `/usage` 看 5 小时和每周余量。

![Antigravity 桌面端 /swarm 协作界面与右侧 Graph 关系图原图](https://img.liangxiaoaitool.top/2026/12/antigravity-p2-20261211-01-swarm-graph.png)

要是某个工人跑到一半报额度耗尽，它会停在原地，额度恢复后也不会自动重启。遇到这种情况别直接删掉重开，直接让总管给处于 `waiting` 状态的它切一个还有余量的模型，它之前读过的文件和上下文全都在，切完就能接着干。

平时起手可以直接套下面这份提示词，把括号里的目标、路径和命令替换掉就行：

```prompt
/swarm 完成【这里写清楚目标与前置接口约定】。

按文件分给不同工人并行开发，禁止跨界改他人文件：
- @worker_a：只负责【路径 A】及对应单元测试；
- @worker_b：只负责【路径 B】及对应单元测试；
- @verifier：只读源码与 diff，不改业务文件，负责跑全量验收。

模型与工作区要求：
- @worker_a、@worker_b 使用 Gemini 4 Hydrogen，在独立工作副本（working copy）中开发；
- @verifier 使用 Gemini 4 Neon（或 Claude Opus 5.5）做独立检查。

验收与停止标准：
- 合并改动后必须跑通【填写具体命令，如 npm test / pytest】，并【可选：用 /browser 检查本地页面零 console 报错】；
- 全部通过即发 [done] 汇总并停止，不要额外改动无关代码。
```

## 3. 看两个公开案例，摸清多 Agent 好用在哪、卡在哪

Google 官方学习文档里放过一个从空文件夹搭 3D 网页游戏（Skycrest Archipelago）的例子，一条 `/swarm` 指令直接切出四个互不抢文件的角色：`@world` 只管 `src/terrain_math.js` 和 `src/world.js` 里的地形和三套光照；`@physics` 只管 `src/player.js` 里的滑翔机操控和防穿模相机；`@gameplay` 管 `src/gameplay.js`、`index.html` 和 `src/main.js` 里的水晶、音效和界面；`@verifier` 先在 `tests/world_math.test.mjs` 跑 `node --test` 测地形数学，再起本地服务用 `/browser` 把三套光照循环测一遍，确认零报错。

![Google 官方 /swarm + /browser 一句提示词搭出的 3D 网页世界 Skycrest Archipelago](https://img.liangxiaoaitool.top/2026/12/antigravity-p2-20261211-02-skycrest-3d.png)

这条官方案例能一次跑顺，藏着几个很实在的技巧：Three.js 直接在 `index.html` 里走 CDN import map 引入，避开了沙箱里跑 `npm install` 反复弹审批；纯数学计算单独抽文件，让检查员不开浏览器也能秒跑单测；连网站图标都写成内联 SVG，防止自动化看控制台时被 `/favicon.ico` 404 干扰；相机不能穿进地形的规则也提前写进了 `@physics` 的要求里。文件边界清楚、体量中等的活，`/swarm` 跑起来确实省事。

![Skycrest Archipelago 在 Antigravity 桌面端的 Swarm 公告板原图：4 个角色接力交接并跑通 12 项测试](https://img.liangxiaoaitool.top/2026/12/antigravity-p2-20261211-03-skycrest-board.png)

再看另一份反方向的测试。Google Cloud 布道师 Kaz Sato 做过一次 12 小时压测（脚本开源在 GitHub 仓库 `kazunori279/agy-swarm-playbook`），拿了一个带网页和实时语音的 Python 应用（Live AI Concierge），一次性塞进 92 个 GitHub Issue（50 个 Bug、39 个新需求、3 个清理），丢进隔离云主机连跑 12 小时，最多允许 30 个 Agent 并发。

第一轮直接裸跑原生 `/swarm`，只拿到 65.8 分（满分 100），反倒输给了单兵循环 `/goal` 跑出来的 80.8 分。翻日志才看清卡在三个地方：总管一个人派活忙不过来，平均 6.4 个工人里同一时刻只有 2.8 个在写代码，一半以上时间都在干等；84 次分支合并里有 47 次撞上 Git 冲突，丢了四百多行代码；初始列表清完后没人继续提新 Bug，全队原地发呆了 158 分钟。

后来他干脆不让 AI 靠聊天公告板自己管大队列，把任务全搬进 GitHub Issues，写了三个固定 Shell 脚本硬卡顺序：`ready.sh` 让工人自己拉下一个没被阻塞的高优任务，`claim.sh` 靠标签校验抢单防撞车，`land.sh` 不允许工人自己往 `main` 硬合，统一排队 rebase 并跑完完整测试套件才放行。同时每 80 分钟挂一个 `/run-workflow` 模拟真实用户逛一遍页面，发现问题自动提新 Issue。改完之后得分提到了 81.0（加上定时巡检到 82.8），冲到目标体验的速度比单兵快了 3 倍多，但总 Token 消耗也涨到了单兵方案的 10.1 倍。

![Kaz Sato 开源仓库 agy-swarm-playbook 官方架构原图：状态外置 GitHub Issues 与脚本串行合并流程](https://img.liangxiaoaitool.top/2026/12/antigravity-p2-20261211-04-kaz-playbook.png)

日常 80% 写功能、修 Bug，留在上篇说的 `Orchestrator` 双模型接力里已经够稳也省额度。真碰到能按文件切干净、想拿算力换时间，或者想拉另一个模型专门挑毛病的大活，再把 `/swarm` 拿出来，动手前把模型分工、文件归属和验收命令写死就行。

下篇再接着聊 `Rules`、`Skills` 和 `MCP` 怎么配。

我是良逍，平时主要记录自己实测过的 AI 工具、独立开发踩坑和产品上线的过程。
