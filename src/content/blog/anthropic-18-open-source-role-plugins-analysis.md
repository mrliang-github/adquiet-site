---
title: "Anthropic 开源 18 个岗位插件：销售、产品、财务、法务……几乎每个白领都有了 AI 替身"
publishDate: "2026-03-17"
description: "深度拆解 Anthropic 开源的 Knowledge Work Plugins 仓库：盘点覆盖销售、产品、财务、法务等 18 个岗位的技能结构、40+ 连接器与可借鉴的企业级工作流设计。"
tags: ["AI 工作流","Skills","Claude Cowork","产品与设计"]
sourcePlatform: "微信公众号"
source: "2026-03-17-Anthropic开源18个AI岗位插件深度解析.md"
---

![封面图](https://img.liangxiaoaitool.top/2026/03/gzh-illust-00-cover-v4.png)

说实话，我看到这个仓库的时候，本能反应不是兴奋，而是一种说不清的紧迫感。

Anthropic 在 GitHub 上开源了一个叫 `knowledge-work-plugins` 的仓库。里面有 18 个插件，能把 Claude 变成销售、产品经理、数据分析师、财务、法务、HR、运营、设计师、工程师……几乎你能想到的每一个白领岗位的"AI 同事"。

不是那种"帮你写封邮件"的水平。是能帮你做销售预测、写 PRD、跑 SQL、审合同、做月末关账、甚至连 SOX 审计都能辅助的水平。

9700 多颗星，1000 多个 Fork，TechCrunch、CNBC、CNN 都报道了。CNN 的标题很直白：**"Anthropic is doubling down on the tech that raised questions about AI coming for office jobs"**——Anthropic 在加倍押注那个让人质疑 AI 是否会取代办公室工作的技术。

这篇文章，我会把这 18 个插件全部拆开，告诉你每个插件到底能干什么、怎么用、以及更重要的——这件事对我们意味着什么。

---

## 先搞清楚：Claude Cowork 是什么？

在讲插件之前，要先搞懂它的载体——Claude Cowork。

一句话：**Cowork 是 Anthropic 做的桌面端 AI 代理应用，内置在 Claude Desktop 里。**

你给它指定一个文件夹，它就能在里面读文件、改文件、执行多步骤任务。整理文件、处理工单、编写报告，全都能做。运行在苹果的虚拟化框架里，跟你的系统隔离，不用担心安全问题。

> 如果说之前的 Claude 是"你问它答"的聊天模式，Cowork 就是"你指个方向，它自己去干活"的代理模式。

2026 年 1 月 12 日 Mac 版上线，1 月 30 日插件系统正式发布，2 月 Windows 版跟上。L'Oreal、Deloitte、Thomson Reuters 这些公司已经在用了。

但 Cowork 本身只是一个"壳"。真正让它变强的，是今天要聊的这些插件。![image.png](https://img.liangxiaoaitool.top/2026/03/20260317115311347.png)


---

## 插件架构：全是 Markdown 和 JSON，不需要写代码

这是我觉得特别聪明的设计。

每个插件的目录结构长这样：

```
plugin-name/
├── .claude-plugin/plugin.json   # 插件描述文件
├── .mcp.json                    # 工具连接配置
├── commands/                    # 斜杠命令（你主动触发）
├── skills/                      # 领域知识（自动激活）
│   └── skill-name/
│       ├── SKILL.md             # 技能定义
│       └── references/          # 参考资料
└── README.md
```

三个核心组件：

- **Skills（技能）**：写在 Markdown 里的领域专业知识。聊天内容相关时，Claude 会自动调用。比如你在聊销售管道，Sales 插件的技能就会自动激活。
- **Commands（命令）**：你主动触发的斜杠命令。比如 `/forecast` 做销售预测，`/write-query` 写 SQL 查询。
- **Connectors（连接器）**：通过 MCP（Model Context Protocol）连接外部工具。CRM、项目管理、数据仓库，都能接。

**关键点：全部是文本文件，没有代码，没有基础设施，没有构建步骤。**

这意味着什么？意味着任何人都能改。你不需要会编程，打开 Markdown 文件改几行字，就能把一个通用插件变成你公司的专属版本。

![插件架构：三大核心组件](https://img.liangxiaoaitool.top/2026/03/gzh-illust-01-architecture.png)

就像我之前做 Claude Skills 那篇文章提到的——**把工作流封装成文件，是 AI 时代特别被低估的能力之一。** Anthropic 这次是把这个理念做到了极致。

---

## 18 个插件完整拆解

接下来是重头戏。我把 18 个插件（15 个官方 + 4 个合作伙伴，其中一个合作伙伴做了两个方向）全部拆开了。信息量很大，如果你只想看跟自己相关的，可以直接跳到对应的岗位。

### 🎯 1. Productivity（生产力）—— 你的 AI 助理

这是所有插件里面门槛较低、适用面也较广的一个。

**核心能力：**
- 双层记忆系统：CLAUDE.md 做工作记忆（短期），memory/ 目录做深度存储（长期）
- 基于 TASKS.md 的任务追踪
- 可视化仪表盘

**命令：**
- `/start` — 初始化任务和记忆系统
- `/update` — 清理过期项、检查记忆缺口、同步外部工具
- `/update --comprehensive` — 深度扫描邮件、日历、聊天

**连接器：** Slack, Notion, Asana, Linear, Jira, Monday.com, ClickUp, Microsoft 365, Google Calendar, Gmail

**让我特别惊讶的功能：** workplace shorthand（工作场所速记）。一旦记忆系统建立起来，你说"让 todd 做 oracle 的 PSR"，Claude 能自动理解为"让 Todd Martinez（财务负责人）准备 Oracle Systems 交易（\$2.3M, Q2 关闭）的 Pipeline Status Report"。

> 这不是科幻。这是基于记忆系统积累的上下文推理。用得越久，它越懂你。

---

### 💰 2. Sales（销售）—— 你的 AI 销售搭档

这个插件有 6 个技能、3 个命令，是功能特别丰富的插件之一。

**6 个技能：**
| 技能 | 做什么 |
|------|--------|
| account-research | 公司和关键人物调研 |
| call-prep | 通话前准备，含议程和发现问题清单 |
| daily-briefing | 每日销售简报 |
| draft-outreach | 基于调研的外联邮件撰写 |
| competitive-intelligence | 竞争对手分析，含差异化矩阵 |
| create-an-asset | 生成定制销售资产（登陆页、演示文稿、单页文档） |

**3 个命令：**
- `/call-summary` — 处理通话录音，提取行动项
- `/forecast` — 加权销售预测，含乐观/可能/悲观三种场景
- `/pipeline-review` — 管道健康分析，标记风险交易

**连接器：** HubSpot, Close, Clay, ZoomInfo, Apollo, Outreach, Fireflies, SimilarWeb, Slack, Notion 等

你还能在 `settings.local.json` 里配置自己的姓名、职称、公司信息、配额目标、产品价值主张、竞争对手列表。配置完之后，所有输出都会带上你的上下文。

---

### 🎧 3. Customer Support（客户支持）—— 你的 AI 客服主管

**5 个技能 + 5 个命令，完整覆盖客服全流程：**

- `/triage` — 自动分类工单，分配 P1-P4 优先级，检测重复
- `/research` — 多源客户调研，按来源优先级综合答案
- `/draft-response` — 起草客户回复，含沟通规范和语气指南
- `/escalate` — 结构化升级，含影响评估
- `/kb-article` — 创建知识库文章，优化可搜索性

**连接器：** Intercom, HubSpot, Guru, Notion, Jira, Slack, Microsoft 365

对客服团队来说，光是工单分诊和自动路由这一项，就能省大量时间。

---

### 📋 4. Product Management（产品管理）—— 你的 AI 产品搭档

说实话，作为产品经理，这个插件让我看得特别仔细。

**6 个技能：**
| 技能 | 做什么 |
|------|--------|
| feature-spec | PRD 结构、用户故事、验收标准 |
| roadmap-management | RICE/MoSCoW 优先级框架、依赖映射 |
| stakeholder-comms | 按受众定制的更新模板 |
| user-research-synthesis | 主题分析、亲和映射、人物画像 |
| competitive-analysis | 功能比较矩阵、定位分析 |
| metrics-tracking | 产品指标层次、OKR 目标设定 |

**6 个命令：**
`/write-spec` `/roadmap-update` `/stakeholder-update` `/synthesize-research` `/competitive-brief` `/metrics-review`

**连接器：** Linear, Asana, Monday.com, ClickUp, Jira, Notion, Figma, Amplitude, Pendo, Intercom, Fireflies

我主业做跨境电商的 CMS/ERP 系统产品，写 PRD 是日常。RICE 优先级框架、依赖映射、利益相关者沟通模板——这些都是我每天在用的东西。如果能自动化掉哪怕 30%，那就是巨大的效率提升。

不过坦白说，产品管理这个领域，AI 能帮你加速执行，但"什么该做、什么不该做"的判断，目前还是得靠人。这个插件更像是一个加速器，不是替代品。

---

### 📣 5. Marketing（市场营销）—— 你的 AI 营销团队

**5 个技能 + 7 个命令**，命令数量在所有插件中数一数二：

`/draft-content` `/campaign-plan` `/brand-review` `/competitive-brief` `/performance-report` `/seo-audit` `/email-sequence`

技能覆盖内容创作、活动策划、品牌声音管理、竞争分析、绩效报告。

**连接器：** Canva, Figma, HubSpot, Amplitude, Notion, Ahrefs, SimilarWeb, Klaviyo

品牌声音管理这个技能很有意思——它能学习你的品牌调性文档，然后在所有输出中保持一致的语气。这对多人协作的营销团队特别有用。

---

### 📊 6. Data（数据分析）—— 你的 AI 数据分析师

这个插件有 **7 个技能**，是技能数量居首的插件。

**核心能力：**
- 跨方言 SQL 实战经验和性能优化
- 数据画像、质量评估、模式发现
- 图表选择和 Python 可视化
- 描述性统计、趋势分析、异常检测
- HTML/JS 仪表盘构建（用 Chart.js）

**独特功能：data-context-extractor**

这个技能能从你的数据仓库中提取"部落知识"（tribal knowledge）——那些只有老员工才知道的东西，比如某个字段名叫 `acct_cd` 其实是"客户类型代码"，或者某张表的数据只在每月5号更新。它会把这些隐性知识打包成一个可复用的技能文件。

> 这解决了数据分析领域一个很大的痛点：新人花 80% 的时间在理解数据是什么意思，而不是分析数据。

**连接器：** Snowflake, Databricks, BigQuery, Hex, Amplitude, Jira

---

### 💵 7. Finance（财务与会计）—— 你的 AI 财务助理

**先说免责声明：这个插件明确声明不提供财务、税务或审计建议，所有输出需由专业人员审核。**

这很重要，也很负责任。

**核心能力：**
- 月末关账工作流管理（AP 应计 → 预付费用摊销 → 固定资产折旧 → 银行对账 → AR 对账 → P&L 生成）
- 日记账分录准备
- GL-子账对账、银行对账
- GAAP 格式财务报表（损益表、资产负债表、现金流量表）
- 差异分析（价格/数量分解）
- SOX 404 审计支持

**命令：** `/journal-entry` `/reconciliation` `/income-statement` `/variance-analysis` `/sox-testing`

**连接器：** Snowflake, Databricks, BigQuery, Slack, Microsoft 365

对财务团队来说，月末关账是特别痛苦的环节——十几个步骤有严格的先后顺序和依赖关系。这个插件把整个流程结构化了，光是清单管理就能减少不少错误。

---

### ⚖️ 8. Legal（法务）—— 你的 AI 法律顾问

同样有免责声明：不提供法律建议，需持照律师审核。

**特别有意思的功能：Playbook 配置系统。**

你可以在 `legal.local.md` 里定义组织的标准立场。比如：

```
赔偿责任上限：12个月费用
可接受范围：6-24个月
升级触发条件：无上限责任
```

配置好之后，合同审查时它会自动用 RED/YELLOW/GREEN 三色标记偏差程度。

**命令：** `/review-contract` `/triage-nda` `/vendor-check` `/brief`（支持 daily/topic/incident 三种模式） `/respond`

**连接器：** Box, Egnyte, Jira, Slack, Microsoft 365

---

### 🔍 9. Enterprise Search（企业搜索）—— 一次搜索所有工具

这个插件的理念很简单也很暴力：**你公司的知识不应该被锁在信息孤岛里。**

一次查询，搜索所有工具——邮件、聊天记录、文档、Wiki、工单系统。结果会自动合并、去重、标注来源，并基于新鲜度和权威性给出置信度评分。

**命令：**
- `/search` — 支持过滤器：`from:` `in:` `after:` `before:` `type:`
- `/digest` — 每日/每周活动摘要

**连接器：** Slack, Notion, Guru, Jira, Asana, Microsoft 365, Google Calendar, Gmail

对大公司来说，这可能是实用价值特别高的一个插件。找一条三个月前的 Slack 消息，或者某个人在 Notion 里写的决策记录，不用再一个个工具翻了。

---

### 🧬 10. Bio-Research（生物研究）—— 技术深度拉满的插件

这个插件跟其他的画风完全不同。它连接了 10+ 个专业生物科学 MCP 服务器：

PubMed、bioRxiv/medRxiv、ChEMBL（生物活性化合物数据库）、Open Targets（药物靶点发现）、ClinicalTrials.gov、BioRender（科学插图）、Benchling（实验室数据管理）……

技能包括单细胞 RNA 测序 QC、深度学习组学分析、Nextflow 管线运行等。

> 我对生物信息学不熟，但我能感受到这个插件的野心——它想让 Claude 成为生物研究者的副驾驶。这也说明 Anthropic 对垂直领域 AI Agent 的布局非常认真。

---

### ⚙️ 11. Engineering（工程）

**命令：** `/standup` `/review` `/debug` `/architecture`（ADR 格式+权衡分析） `/incident` `/deploy-checklist`

**连接器：** GitHub, GitLab, Linear, Jira, Datadog, New Relic, PagerDuty, Opsgenie, Slack, Notion, Confluence

事故响应、代码审查、架构决策记录——这些都是工程团队的日常。

---

### 🎨 12. Design（设计）

**命令：** `/critique` `/design-system` `/handoff` `/ux-copy` `/accessibility` `/research-synthesis`

WCAG 2.1 AA 无障碍审计这个功能对设计师来说很实用。

**连接器：** Figma, Linear, Asana, Jira, Notion, Slack, Intercom, Amplitude, Mixpanel

---

### 👥 13. Human Resources（人力资源）

**命令：** `/draft-offer` `/onboarding` `/performance-review` `/policy-lookup` `/comp-analysis` `/people-report`

**连接器：** Workday, BambooHR, Rippling, Greenhouse, Lever, Ashby, Pave, Radford, Slack, Teams

薪酬对标分析、招聘管道管理、绩效评估模板——HR 的核心工作流都覆盖了。

---

### 🔧 14. Operations（运营）

**命令：** `/vendor-review` `/process-doc` `/change-request` `/capacity-plan` `/status-report` `/runbook`

**连接器：** ServiceNow, Zendesk, Asana, Jira, Monday.com, Notion, Confluence, Slack, Teams

---

### 🛠️ 15. Cowork Plugin Management —— 造插件的插件

这是一个"元插件"——它的作用是帮你创建新插件或定制现有插件。

5 阶段引导式创建流程：Discovery → Component Planning → Design → Implementation → Review & Package。

你不需要懂技术，它会一步步问你问题，然后自动生成完整的插件文件。输出的 `.plugin` 文件可以在 Cowork UI 里一键安装。

---

### 🤝 合作伙伴插件（4 个）

| 插件 | 开发方 | 核心能力 |
|------|--------|---------|
| Slack | Salesforce | Slack MCP 集成，消息搜索/发送/Canvas 管理 |
| Apollo | Apollo.io | 潜客发掘、线索富化、销售序列 |
| Common Room | Common Room | GTM 副驾——账户研究、外联撰写、每周简报 |
| Brand Voice | Tribe AI | 品牌声音发现、指南生成、内容合规验证 |

Brand Voice 是目前为数不多用了子代理架构的插件——内容生成、对话分析、品牌发现、文档分析、质量把控，五个子代理各司其职。

---

## 数据汇总

| 维度 | 数量 |
|------|------|
| 官方插件 | 15 个 |
| 合作伙伴插件 | 4 个 |
| 总技能数 | 85+ |
| 总命令数 | 69+ |
| 不重复的 MCP 连接器 | 40+ |
| GitHub 星标 | 9,700+ |
| Fork 数 | 1,058 |

![18个插件全景图](https://img.liangxiaoaitool.top/2026/03/gzh-illust-02-plugins-map.png)

连接器覆盖了你能想到的几乎所有主流企业工具：

- **CRM：** HubSpot, Close, Apollo
- **项目管理：** Linear, Asana, Jira, Monday.com, ClickUp
- **数据仓库：** Snowflake, Databricks, BigQuery
- **设计：** Figma, Canva
- **沟通：** Slack, Microsoft Teams
- **产品分析：** Amplitude, Pendo, Mixpanel
- **知识库：** Notion, Guru, Confluence
- **监控：** Datadog, New Relic, PagerDuty
- **HR：** Workday, BambooHR, Greenhouse

---

## 怎么安装？

两种方式：

**方式一：通过 Cowork（图形界面）**
直接从 claude.com/plugins 安装，点几下就行。

**方式二：通过 Claude Code（命令行）**

```bash
# 添加插件市场
claude plugin marketplace add anthropics/knowledge-work-plugins

# 安装特定插件
claude plugin install sales@knowledge-work-plugins
```

安装完成后，插件自动激活。斜杠命令直接就能用。

---

## 定制化：这才是重点

安装是门槛很低的部分。真正的价值在于定制。

**四步把通用插件变成你公司的专属插件：**

1. **换连接器** — 编辑 `.mcp.json`，把 HubSpot 换成你用的 CRM
2. **加公司上下文** — 在技能文件里写入你的术语、组织架构、流程
3. **改工作流** — 修改指令，让它匹配你团队的实际做法
4. **建新插件** — 用 Plugin Management 元插件从零创建

这就是为什么全是 Markdown 文件这么重要——**降低定制门槛，让每个团队都能把 AI 调教成自己的样子。**

---

## 我的分析：这件事到底意味着什么？

拆完这 18 个插件，我有几个判断：

### 1. AI Agent 的"App Store 时刻"正在到来

之前的 AI 工具基本是通用型——一个 ChatGPT 解决所有问题。但通用意味着什么都能做一点，什么都做不深。

Anthropic 这次做的事情，本质上是 **把 AI 能力从"通用对话"推向了"岗位专精"**。每个插件背后是数十个 Markdown 文件写成的领域知识、行业经验和工作流。

这跟智能手机的发展路径很像：iPhone 一开始也只有几个内置应用，App Store 上线后才真正爆发。**插件生态，就是 AI Agent 的 App Store。**

### 2. MCP 生态正在成为新的竞争壁垒

40+ 个连接器不是摆设。每一个连接器背后，都是一家企业工具供应商的深度集成。

Anthropic 现在做的是把自己变成"企业工具的统一入口"——你不需要在 10 个工具之间切换，Claude 帮你统一操作。这个定位如果成了，它的护城河就不是模型能力，而是生态。

### 3. 纯文件化设计是一步好棋

所有插件都是 Markdown + JSON。这意味着：
- 开发者可以轻松贡献新插件
- 企业可以快速定制
- 社区可以共享和迭代

相比之下，如果插件需要写代码、部署服务器、配置 API——大部分非技术用户就被挡在门外了。

### 4. 但这不意味着白领要失业

CNN 的标题很吓人，但我的判断不那么极端。

这些插件能做的，是**把重复性的知识工作自动化**——写报告、填模板、跑数据、整理信息。但"该不该做这件事""优先级怎么排""这个合同的风险在哪里"这些判断，目前还是需要人。

更准确地说：**不是 AI 替代人，是用 AI 的人替代不用 AI 的人。**

---

## 如果让我推荐，哪些插件值得优先装？

给三类人的建议：

![三类人的插件安装建议](https://img.liangxiaoaitool.top/2026/03/gzh-illust-03-recommend.png)

**如果你是产品经理/项目经理：**
→ 先装 Productivity + Product Management。任务管理 + PRD 自动化，直接提升日常效率。

**如果你是独立开发者/创业者：**
→ 先装 Productivity + Sales + Data。管任务 + 搞客户 + 看数据，一个人也能跑起来。

**如果你是企业管理者：**
→ 先装 Enterprise Search。光是"一次搜索所有工具"这一个功能，就能解决信息孤岛的老大难问题。

---

## 写在最后

老实讲，我在研究这个仓库的过程中，心态是复杂的。

一方面，作为一个每天用 AI 做产品的人，我很兴奋——这些插件实实在在地能提升效率。85 个技能、69 个命令、40 多个连接器，覆盖了大部分白领工作的核心流程。

另一方面，作为一个产品经理，我也在想：当 AI 能帮你写 PRD、做竞品分析、跑数据、管路线图的时候，产品经理的核心竞争力到底是什么？

我的答案是：**判断力。**

AI 能帮你更快地获取信息、生成文档、分析数据。但"这个功能该不该做""用户到底要什么""优先级怎么排"——这些需要对业务的深度理解、对用户的同理心、和对市场的直觉。

**工具在变，不变的是用工具的人需要想清楚自己在做什么。**

如果你对这个仓库感兴趣，可以直接去 GitHub 看源码：`github.com/anthropics/knowledge-work-plugins`。所有文件都是开源的，Markdown 格式，打开就能读。

也欢迎你在评论区告诉我：你特别想用哪个插件？或者你觉得还缺了哪个岗位的插件？

---

> 我是良逍，一个产品设计专业的产品经理，主业做跨境电商系统，业余用 AI 做 iOS 和 Web 产品。如果你也在探索 AI + 产品这条路，欢迎关注，我会持续分享真实的实践经验。
