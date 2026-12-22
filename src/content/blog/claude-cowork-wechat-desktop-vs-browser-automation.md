---
title: "我让 Claude Cowork 帮我发微信，20 分钟后翻车了：AI 操控桌面应用和浏览器是不同的方式"
publishDate: "2026-03-28"
description: "一次让 Claude Cowork 帮发微信耗时 20 分钟翻车的实测复盘，顺藤摸瓜拆解 GUI 截屏点击（Computer Use）与浏览器结构化 DOM 操控在速度与稳定性上的底层差距。"
tags: ["AI 工作流","Claude Cowork","浏览器自动化","工具观察"]
sourcePlatform: "微信公众号"
source: "2026-03-28-我让Claude Cowork帮我发微信，20分钟后翻车了——去查了论文才找到原因：AI操控桌面应用和浏览器是不同的方式.md"
---

![封面](https://img.liangxiaoaitool.top/2026/03/gzh-illust-00-cover.png)

我昨天做了个测试：让 Claude Cowork 帮我给一个朋友发条微信。

结果？**找窗口、搜联系人、编辑消息，前后折腾了将近20分钟，最后卡在发送按钮上，没发出去。**
![image.png](https://img.liangxiaoaitool.top/2026/03/20260327181535917.png)

上手的时候，我对它评价挺高。但这次翻车让我开始想一个问题：**同样是 AI 操作，为什么浏览器里的任务还算流畅，到了微信这种桌面应用就这么拉胯？**

带着这个疑问，我去翻了 Anthropic 的官方文档和几篇相关论文，总算搞明白了原因。

---

## 先还原一下：这20分钟它在干什么

我给 Cowork 的指令很简单："打开微信，搜索 xxx，给他发一条消息：明天下午3点开会。"

然后我就坐在旁边看它操作：

1. **截屏** → 识别桌面上有什么
2. **找到微信图标** → 算坐标，点击
3. **再截屏** → 确认微信打开了
4. **找搜索框** → 点击，输入名字
5. **再截屏** → 看搜索结果出来了没
6. **点联系人** → 进入对话
7. **再截屏** → 确认到了聊天窗口
8. **点输入框** → 打字
9. **再截屏** → 确认文字正确
10. **找发送按钮** → ……点偏了，失败

每一步都是同一个循环：**截屏 → AI 看图识别 → 算坐标 → 点击 → 再截屏确认**。一步 3-5 秒，十几步叠起来就是十几分钟。

看完整个过程我就理解了：**它不是在"操作"微信，它是在"看图猜"微信。**

---

## 我去了解了一下，发现问题比想象的深

翻车之后我去查了 Anthropic 的技术文档，发现他们自己也承认了这个问题：

> "The 'flipbook' nature of Claude's view of the screen — taking screenshots and piecing them together, rather than observing a more granular video stream — means that it can miss short-lived actions or notifications."
>
> 来源：[Anthropic 官方文档 - Computer Use Tool](https://docs.anthropic.com/en/docs/agents-and-tools/computer-use)

说白了：**Claude 看屏幕的方式，就像翻一本连环画。** 每隔几秒截一张图，然后根据这张静态图片来决定下一步该点哪里。

这跟你我操作电脑完全不同。我们打开微信，系统内部知道"这是搜索框""那是发送按钮""这个列表有5个联系人"——每个控件都有名字、有类型、有位置坐标，是结构化的数据。

但 AI 看到的只是一堆像素。它不知道哪个像素块是按钮，只能用视觉模型去"猜"。

**打个比方：你找路是看导航，AI 找路是看照片。你看的是"前方200米右转"，AI 看的是一张街景照片，要自己判断该往哪走。**

---

## 关键发现：操作桌面应用和操作浏览器，完全是两回事

搞明白原理之后，我回头想了一下：之前用 Cowork 在浏览器里做操作，比如填表单、导航网页，虽然也不算快，但至少能成功。为什么到微信就不行了？

答案在于：**浏览器和桌面应用，AI 读取它们的方式完全不同。**

### 浏览器：AI 能"读代码"

每个网页都有一层叫 **DOM（文档对象模型）** 的结构。就像一棵树，每个按钮、输入框、文字都是树上的一个节点，带着标签和属性。

```
<button id="submit" class="primary">提交</button>
<input type="text" placeholder="请输入姓名" />
```

AI 能直接读到这些信息：这是一个按钮、那是一个输入框、输入框里要填姓名。**它不需要看图猜，它能看懂代码。**

### 桌面应用：AI 只能"看图猜"

但微信、钉钉、企业微信这些本地桌面应用呢？它们没有 DOM。它们的界面是直接画在屏幕上的像素，AI 从外部根本拿不到"这个位置是什么控件"的信息。

目前能用的办法就是截屏，然后用视觉模型去识别。

**这就是为什么同一个 AI，操作浏览器还凑合，操作桌面应用就翻车。**

### 差距有多大？数据说话

有人专门做了对比实验：同样是让 AI 填一个 5 字段的表单。

| 方式 | 耗时 | 说明 |
|------|------|------|
| 读 DOM（浏览器） | 0.2-1.1 秒 | AI 直接知道哪里是什么 |
| 看截图（桌面应用） | 22-77 秒 | AI 要看图、猜、算坐标 |

**同样的任务，速度差了 100 倍。**（来源：[How AI Agents Actually See Your Screen - Medium](https://medium.com/@i_48340/how-ai-agents-actually-see-your-screen-dom-control-vs-screenshots-explained-dab80c2b31d7)）

![读代码 vs 看截图：差距有多大](https://img.liangxiaoaitool.top/2026/03/gzh-illust-01-data.png)

学术界也有验证。OSWorld（NeurIPS 2024）是目前公认权威的 AI 桌面操作基准测试，369 个真实任务：

| 方案 | 成功率 |
|------|--------|
| AI 纯截图 | 14.9% |
| 人类 | 78% |

14.9% 对 78%，差了 5 倍多。这不是某个 AI 的问题，是截图识别这条技术路线的上限。（来源：[OSWorld: Benchmarking Multimodal Agents - NeurIPS 2024](https://os-world.github.io/)）

---

## Claude Cowork 的三层策略：它不是只会截图

说到这里要给 Anthropic 说句公道话。其实 Cowork 并不是只用截图一种方式，它内部有三层优先级：

| 优先级 | 方式 | 速度 | 典型场景 |
|--------|------|------|----------|
| 优先级 1 | API 连接器 | 秒级 | Gmail、Slack、Google Drive |
| 优先级 2 | 浏览器自动化 | 几秒 | 网页操作、表单填写 |
| 第三层 | 截图识别 | 分钟级 | 微信、钉钉等本地应用 |

**它会优先走快的路。** 能用 API 就用 API（直接调接口，连屏幕都不用看），没有 API 就走浏览器（读 DOM），都不行才退到截图。

问题在于：**目前大部分中国人常用的桌面应用——微信、钉钉、企业微信、飞书——都没有开放给 AI 的接口。** 它们只能走第三层，也就是又慢又不准的截图识别。

这不是 AI 不行，是这些应用还没准备好。

![Cowork 三层策略](https://img.liangxiaoaitool.top/2026/03/gzh-illust-02-hierarchy.png)

---

## 这个问题行业在怎么解决

我顺着查了一下，发现微软和 Google 都已经在推方案了：

**微软 UFO2**（2025）：直接用 Windows 系统自带的 UI Automation API 来读控件信息，绕过截图。测了 20 多个应用，比纯截图方案稳定很多。（来源：[UFO2: The Desktop AgentOS - arXiv](https://arxiv.org/abs/2504.14603)）

**Google A2UI**（2025-2026）：更激进——让应用主动用 JSON 格式告诉 AI"我有一个按钮在这里、一个输入框在那里"。相当于给每条路装路牌，AI 直接读路牌就行，不用再看照片找路。（来源：[Introducing A2UI - Google Developers Blog](https://developers.googleblog.com/en/introducing-a2ui-an-open-project-for-agent-driven-interfaces/)）

**GOI 框架**：把 GUI 界面转成声明式结构给 AI，成功率提升 67%，操作步骤减少 43.5%。（来源：[A Case for Declarative LLM-friendly Interfaces - arXiv](https://arxiv.org/abs/2510.04607)）

方向很清楚：**让 AI 能"读"界面，而不是只能"看"界面。**

但落地需要时间。尤其是中国的桌面生态，微信、钉钉这些什么时候愿意开放 AI 接口，还不好说。

---

## 所以现在能用 Cowork 干什么

基于这次翻车和研究，我的建议很简单——**看场景选工具，别用截图方式做精细操作。**

**放心用的：**
- 文件整理、文档处理（走 Claude Code 引擎，不用截图，很稳）
- 有连接器的应用：Gmail、Slack、Google Calendar（API 直连，秒级）
- 浏览器内的任务：查资料、填表单、导航网页（读 DOM，基本可用）

**别勉强的：**
- 微信、钉钉等本地桌面软件（只能截图，慢且容易翻车）
- 需要精确点击小按钮的操作（坐标偏移是常事）
- 任何需要实时交互的场景（每步 3-5 秒延迟）

Anthropic 自己也很坦诚：

> "Focus on use cases where speed isn't critical (for example, background information gathering, automated software testing)."
>
> 来源：[Anthropic 官方文档 - Computer Use Tool](https://docs.anthropic.com/en/docs/agents-and-tools/computer-use)

**翻译：Computer Use 适合做后台任务，别指望它实时帮你操作。**

![现在能用 Cowork 干什么](https://img.liangxiaoaitool.top/2026/03/gzh-illust-03-cards.png)

---

## 什么时候能真正好用

我觉得需要两个条件：

**一是，桌面应用开放 AI 友好的接口。** 就像网页有 DOM 一样，桌面应用也需要一套标准协议，让 AI 能"读"到界面结构。微软在用系统级的无障碍 API 推，Google 在用应用级的 A2UI 协议推。

**二是，AI 视觉推理再快一个数量级。** 现在一步 3-5 秒，如果能做到 0.3 秒，截图方案也能凑合用。这需要模型推理速度整体提升。

我个人判断，也许到 2027 年底，AI 操作电脑能从"能演示"变成"真能用"。但现在确实还不是。

---

## 最后说几句

我写这篇不是要黑 Cowork。说实话它在文件处理、文档整理上已经很好用了，之前上手指南里的场景都是真的。

但我觉得很多人（包括之前的我）对"AI 操作电脑"这件事有误解：以为 AI 和我们一样，能看到屏幕上每个控件是什么，然后精准点击。但实际上——**AI 操作桌面应用，就像蒙着眼做手术，每几秒睁开一次眼看一下，然后再闭上操作。**

搞明白这个原理之后，就知道什么时候该用 Computer Use（后台、非实时、有 API 的场景），什么时候别用（本地桌面软件、精细操作、实时交互）。

这不是 AI 的问题，也不是 Anthropic 的问题。是**整个桌面软件生态还没有为 AI 时代做好准备。**

不过方向是对的，行业都在推。等到微信、钉钉们愿意开放结构化接口的那天，这篇文章里说的所有问题可能就都不存在了。

---

**关于我**：良逍，设计出身，现在做产品，关注 AI 产品和出海方向。这里写的都是自己实际用过之后的真实体验，不做广告，踩坑也会说。
