---
title: "OpenClaw 接入飞书详细教程：从创建应用到对话成功，小白也能 10 分钟搞定"
publishDate: "2026-03-10"
description: "砍掉边缘配置、只留核心步骤的 OpenClaw 飞书接入实操手册：从创建飞书应用机器人、一键导入完整权限列表到长连接联调对话，附 14 张全程截图。"
tags: ["AI 工作流","OpenClaw","飞书","工具使用"]
sourcePlatform: "微信公众号"
source: "2026-03-10-OpenClaw 接入飞书详细教程：从创建应用到对话成功，小白也能 10 分钟搞定.md"
---

我最近在折腾 OpenClaw，把它接入了飞书。说实话，官方文档写得挺全，但对第一次搞的人来说信息量有点大，容易绕晕。

所以我把自己实操的过程整理出来，**只保留你真正需要做的步骤**，砍掉了那些高级配置和边缘场景。跟着走一遍，正常 10 分钟就能在飞书里跟你的 AI 机器人对话了。

**你会看到：**
1. 怎么在飞书后台创建应用和机器人
2. 权限怎么一次性导入（附完整权限列表，直接复制）
3. 怎么安装插件、配置事件回调
4. 怎么完成配对，让机器人真正能回你消息

---

## 先认识一下我

我叫良逍，设计出身，现在做产品，主业做跨境电商 CMS/ERP 系统。过去一年一直在用 AI 做独立产品，iOS 和 Web 都有在做，陆续折腾了差不多 10 个产品。

最近在深入研究 AI Agent 和自动化工作流，OpenClaw 是我目前在用的消息网关方案——它能把飞书、Telegram 这些消息入口统一接进来。为什么最近我又比较深入去看飞书呢，因为飞书的生态更加完善，可以用openclaw去创建文档，表格，多维表格。调研文档直接生成表格，这多爽啊。![image.png](https://img.liangxiaoaitool.top/2026/03/20260310010336443.png)


如果你也在折腾类似的东西，欢迎加我微信 **liangxiao-20** 交流。

---

## 前置条件

在开始之前，确认两件事：

1. **OpenClaw 版本**：Linux/macOS 需要 `2026.2.26` 及以上，Windows 需要 `2026.3.2` 及以上。终端输入 `openclaw -v` 查看。
2. **你已经有一台跑着 OpenClaw 的机器**（本地电脑或 VPS 都行）。如果还没装，可以看我之前写的《68 块钱搭建的 OpenClaw》那篇。

---

## 第一步：创建飞书应用

打开飞书开放平台（open.feishu.cn），登录后点击「创建企业自建应用」。

![image.png](https://img.liangxiaoaitool.top/2026/03/20260309105522046.png)

填写应用名称和描述，上传一个图标。名称随便起，比如叫"AI 助手"就行。我这个是专门用来做开发任务的，所以就叫开发者了

![image.png](https://img.liangxiaoaitool.top/2026/03/20260309105741580.png)

---

## 第二步：添加机器人能力

创建完应用后，进入应用详情页，找到「添加应用能力」，点击添加「机器人」。

![image.png](https://img.liangxiaoaitool.top/2026/03/20260309105927155.png)

这一步很简单，就是告诉飞书：这个应用需要具备"机器人"的能力，能收发消息。

---

## 第三步：导入权限（重点，别漏）

这一步是最容易出问题的。很多人到后面发现机器人不能读消息、不能写文档、不能建表格，就是因为权限没给够。

我的建议是：**一次性把权限全部导进去，省得后面一个个加。**

进入「权限管理」页面，点击「批量开通」：

![image.png](https://img.liangxiaoaitool.top/2026/03/20260310003403673.png)

把下面这两组权限复制进去：

![image.png](https://img.liangxiaoaitool.top/2026/03/20260310003507781.png)

### Tenant 权限（应用级）

```
contact:contact.base:readonly
docx:document:readonly
im:chat:read
im:chat:update
im:message.group_at_msg:readonly
im:message.p2p_msg:readonly
im:message.pins:read
im:message.pins:write_only
im:message.reactions:read
im:message.reactions:write_only
im:message:readonly
im:message:recall
im:message:send_as_bot
im:message:send_multi_users
im:message:send_sys_msg
im:message:update
im:resource
application:application:self_manage
cardkit:card:write
cardkit:card:read
```

### User 权限（用户级）

```
contact:user.employee_id:readonly
offline_access
base:app:copy
base:field:create
base:field:delete
base:field:read
base:field:update
base:record:create
base:record:delete
base:record:retrieve
base:record:update
base:table:create
base:table:delete
base:table:read
base:table:update
base:view:read
base:view:write_only
base:app:create
base:app:update
base:app:read
board:whiteboard:node:create
board:whiteboard:node:read
calendar:calendar:read
calendar:calendar.event:create
calendar:calendar.event:delete
calendar:calendar.event:read
calendar:calendar.event:reply
calendar:calendar.event:update
calendar:calendar.free_busy:read
contact:contact.base:readonly
contact:user.base:readonly
contact:user:search
docs:document.comment:create
docs:document.comment:read
docs:document.comment:update
docs:document.media:download
docs:document:copy
docx:document:create
docx:document:readonly
docx:document:write_only
drive:drive.metadata:readonly
drive:file:download
drive:file:upload
im:chat.members:read
im:chat:read
im:message
im:message.group_msg:get_as_user
im:message.p2p_msg:get_as_user
im:message.send_as_user
im:message:readonly
search:docs:read
search:message
space:document:delete
space:document:move
space:document:retrieve
task:comment:read
task:comment:write
task:task:read
task:task:write
task:task:writeonly
task:tasklist:read
task:tasklist:write
wiki:node:copy
wiki:node:create
wiki:node:move
wiki:node:read
wiki:node:retrieve
wiki:space:read
wiki:space:retrieve
wiki:space:write_only
```

> 这些权限覆盖了通讯录、文档、多维表格、日历、任务、白板、即时通讯等主要模块。导入后，机器人才能真正"以你的身份"在飞书里干活——帮你写文档、建表格、查消息、约日程。

粘贴完成后，点击确定。

![image.png](https://img.liangxiaoaitool.top/2026/03/20260310003525291.png)

---

## 第四步：创建版本并发布

权限配置好后，点击「创建版本」，输入版本号（比如 `1.0.0`）和一句描述，然后点击发布。

![image.png](https://img.liangxiaoaitool.top/2026/03/20260310003718354.png)

> 如果你的飞书是企业版，发布后可能需要管理员审批。个人版一般直接就通过了。

---

## 第五步：拿到 App ID 和 App Secret

进入「凭证与基础信息」页面，复制 **App ID** 和 **App Secret**。这两个值后面配置 OpenClaw 要用。

![image.png](https://img.liangxiaoaitool.top/2026/03/20260310003834687.png)

> **安全提醒：** App Secret 相当于密码，不要公开，不要截图发群里。

---

## 第六步：安装飞书插件

回到你的 OpenClaw 所在机器（本地或 VPS），执行以下命令安装飞书插件：

**macOS / Linux：**

```bash
npm config set registry https://registry.npmjs.org
curl -o /tmp/feishu-openclaw-plugin-onboard-cli.tgz https://sf3-cn.feishucdn.com/obj/open-platform-opendoc/4d184b1ba733bae2423a89e196a2ef8f_QATOjKH1WN.tgz
npm install /tmp/feishu-openclaw-plugin-onboard-cli.tgz -g
rm /tmp/feishu-openclaw-plugin-onboard-cli.tgz
feishu-plugin-onboard install
```

安装过程中它会问你要 App ID 和 App Secret，把第五步复制的粘贴进去就行。

**不想自己敲命令？** 还有个更简单的方式：直接把 App ID 和 App Secret 发给你的 OpenClaw AI，让它帮你配置。不管是通过 Web UI 的对话框，还是本地 CLI 里跟 Claude/Codex 说一声，都能搞定。

![image.png](https://img.liangxiaoaitool.top/2026/03/20260310004225054.png)


## 第七步：配置事件与回调

这一步是让飞书知道"有人给机器人发消息时，要通知 OpenClaw"。

进入飞书开放平台 → 你的应用 → **开发配置** → **事件与回调**。![image.png](https://img.liangxiaoaitool.top/2026/03/20260310010107525.png)

**订阅方式选「长连接」：**

![image.png](https://img.liangxiaoaitool.top/2026/03/20260310004622484.png)

**添加 3 个事件：**
- 接收消息（`im.message.receive_v1`）
- 消息被 reaction（`im.message.reaction.created_v1`）
- 消息被取消 reaction（`im.message.reaction.deleted_v1`）

![image.png](https://img.liangxiaoaitool.top/2026/03/20260310004708230.png)

**回调配置：** 也选择长连接，点击「添加回调」，选择「卡片回传交互」。

然后**再发一次版本**，让这些配置生效。

![image.png](https://img.liangxiaoaitool.top/2026/03/20260310005155158.png)

---

## 第八步：启动网关 & 配对

确保 OpenClaw 网关服务在运行：

```bash
openclaw gateway run
```

然后在飞书里找到你的机器人，发一条消息。机器人会返回一个**配对码**（5 分钟有效）。

在终端执行：

```bash
openclaw pairing approve feishu <你的配对码> --notify
```

批准后，按照弹出的授权页面完成权限授予。如果错过了，后面在对话中输入 `/feishu auth` 也能补授权。

**到这一步，如果机器人能正常回复你的消息，就说明全部配置成功了。**

---

## 几个可选的进阶配置

这些不是必须的，但用起来体验更好。

### 开启流式输出（打字机效果）

```bash
openclaw config set channels.feishu.streaming true
```

### 群聊回复模式

默认需要 @机器人才回复（推荐）：

```bash
openclaw config set channels.feishu.requireMention true --json
```

如果想让机器人回复群里所有消息（需要额外申请 `im:message.group_msg` 敏感权限）：

```bash
openclaw config set channels.feishu.requireMention false --json
```

### 话题群独立上下文

开启后，话题群里的每个话题有独立的对话记忆：

```bash
openclaw config set channels.feishu.threadSession true
```

---

## 遇到问题怎么排查

如果配置完发现机器人没反应，别慌，跑一下这几个命令：

```bash
# 检查插件状态
/feishu start

# 自动诊断
/feishu doctor

# 自动修复
feishu-plugin-onboard doctor --fix

# 查看详细配置
feishu-plugin-onboard info --all
```

常见问题：
- **cannot find module 错误**：进入插件目录执行 `npm install`
- **流式卡片失败**：检查是否有 `cardkit:card:write` 权限（第三步的权限列表里已经包含了）
- **配对码过期**：重新发一条消息给机器人，拿新的配对码

---

## 写在最后

回头看整个流程，其实就 4 件事：
1. **飞书后台建应用** → 加机器人能力 → 导权限 → 发版
2. **终端装插件** → 填 App ID 和 Secret
3. **配事件回调** → 长连接 + 3 个事件 → 再发版
4. **发消息配对** → 批准 → 搞定

官方文档写得很全面，但对大部分人来说，上面这些步骤就够了。高级功能（比如群组精细化控制、多人配对策略）等你用熟了再研究不迟。

老实讲，OpenClaw 接入飞书之后体验确实好——在飞书里直接跟 AI 对话，它能帮你写文档、建多维表格、查消息历史、约日程，基本上覆盖了日常办公的大部分场景。对我来说，它已经是工作里的一个核心工具了。

如果你在配置过程中遇到问题，欢迎加我微信 **liangxiao-20** 交流。

---

> 我是良逍，一个设计出身，现在做产品，主业做跨境电商系统，业余用 AI 做独立产品。正在从产品经理走向 AI 开发，探索出海和个人产品的可能性。
>
> 关注我，一起折腾 AI 工具和自动化工作流。
