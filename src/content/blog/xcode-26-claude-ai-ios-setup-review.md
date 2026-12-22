---
title: "Xcode 26 来 AI 了：iOS 独立开发者 3 步接入实测"
publishDate: "2026-03-13"
description: "以 iOS 项目 BodyMate 为测试现场，记录 3 步接入 Xcode 26 内置 Claude AI 的过程，实测整项目分析能力并厘清它与主力编码工具的配合定位。"
tags: ["独立开发","Apple","Claude Code","工具使用"]
sourcePlatform: "微信公众号"
source: "2026-03-13-Xcode 26来AI了：iOS独立开发者3步接入实测.md"
---

我做iOS开发有个固定工作流：VSCode里跑Claude Code，让AI帮我改代码逻辑；然后开着Xcode，负责预览界面、推到真机、提交AppStore。两个窗口，分工很明确。

上周在做BodyMate项目的时候，我偶然注意到Xcode工具栏里多了个图标——一个发光的✦符号。点开一看，是苹果在Xcode 26里内置的AI功能，支持接入Claude。

我当时就想：这东西实际能用吗？

---

## 先说结论

- ✅ 接入不难，3步搞定，不需要任何插件
- ✅ 能读项目文件，不只是问答，可以直接Review代码
- ⚠️ 目前只有Claude Sonnet 4.5，用不了Opus
- 😄 最后有个关于苹果审核的调侃，iOS开发者应该懂

---

## 这个功能是什么

Xcode 26新增了「Coding Intelligence」，是苹果内置的AI入口，支持接入第三方模型。Claude是官方合作的模型之一，Anthropic和苹果一起上线的，不是插件，原生支持。

开启后是一个侧边栏，可以直接对话，问代码问题、让它Review项目、解释报错……

---

## 3步接入，5分钟搞定
![image.png](https://img.liangxiaoaitool.top/2026/03/20260313131455352.png)


需要Claude Pro或Max订阅，Free账号不行。

**第一步：点击工具栏的✦图标**

Xcode左上角多了个发光的图标，点一下，右侧弹出「Coding Intelligence」界面，有个「Set Up...」按钮。

![image.png](https://img.liangxiaoaitool.top/2026/03/20260311011113673.png)

**第二步：Settings里选模型**

点「Set Up...」跳到 Settings → Intelligence，能看到「Claude in Xcode」选项，点进去配置。目前就这一个选项，没得挑。

![image.png](https://img.liangxiaoaitool.top/2026/03/20260311011101344.png)

**第三步：登录Claude账号**

按提示登录，成功之后侧边栏就能用了。

> 看到侧边栏出现对话框 = 接入成功 ✅

---

## 实测：让它Review我的BodyMate项目

接好之后我直接扔了个问题：「你现在能帮我分析一下我这个项目吗，Review一下有没有什么问题。」

它开始扫项目文件，Project Context读了5个结果，然后开始梳理项目结构。

![image.png](https://img.liangxiaoaitool.top/2026/03/20260311011301021.png)

这比我预期的强——它能真正读项目文件，不是只能答静态问题。

对我来说有个实际的用处：在Xcode里调试的时候，突然想确认某个模块的逻辑，直接在侧边栏问，不用切到终端或者开浏览器查文档。以前我的习惯是：Xcode发现问题 → 切到VSCode → 问Claude Code → 再切回来。现在中间少了两次切换。

说是"少了两次切换"，但在专注状态下，每次切窗口都有思路断掉的感觉。这个挺值的。
![image.png](https://img.liangxiaoaitool.top/2026/03/20260313131505600.png)

---

## 当前的限制：只有Sonnet 4.5

目前Claude in Xcode用的是Claude Sonnet 4.5，没有Opus 4.6。

作为对比，GitHub Copilot在2026年2月就把Claude Opus 4.6接进来了，同样可以在Xcode里用。

日常的代码问答Sonnet 4.5够用，但如果要做复杂的架构分析，体感上确实有差距。我猜后续会跟进，但现阶段如果在意模型能力，可以两个都配上用。

---

## 最后这个问题，不太严肃

接完之后我脑子里冒出一件事，忍不住说：

**如果我用Xcode官方内置的AI工具来开发App，苹果审核会不会快一点？**

这纯属调侃。苹果审核真的太慢了——正常要1到3天，赶上节假日能等更久，现在甚至半个月、一个月不审核。我当时就想，要是苹果能识别出「这个App是用我们官方工具链做的」然后给个快速通道……也太美好了。

当然，不可能的。但做iOS的同学懂我在说什么。

---

## 总结

Xcode 26的Claude接入体验比我想象的好，特别是能读项目文件这个能力。

不过我的主要开发工作还是在VSCode + Claude Code那边，Xcode这个目前定位是「调试时随手问」。如果你也在做iOS独立开发，可以花5分钟接一下试试，成本不高。

你在用Xcode AI吗？用的哪种方案？欢迎评论区告诉我。
