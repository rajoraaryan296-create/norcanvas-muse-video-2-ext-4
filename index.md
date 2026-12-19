---
layout: default
title: "NorCanvas 上线 Muse Video 2-ext：4 秒 720p 有声视频实测，一次预计 51 积分"
description: "Meta 在 12 月 16 日发布 Muse Video 2 之后，国内 AI 创作平台 NorCanvas 也很快跟进了这一系列模型。根据 12 月 19 日的视频工作台截图，模型下拉列表里已经出现 ，并且可以直接用来生成短片：720p、16:9、4 秒、带声音，界面显示预计扣账 51 积分。"
---

# NorCanvas 上线 Muse Video 2-ext：4 秒 720p 有声视频实测，一次预计 51 积分

Meta 在 12 月 16 日发布 Muse Video 2 之后，国内 AI 创作平台 **NorCanvas** 也很快跟进了这一系列模型。根据 12 月 19 日的视频工作台截图，模型下拉列表里已经出现 **`muse-video-2-ext`**，并且可以直接用来生成短片：720p、16:9、4 秒、带声音，界面显示**预计扣账 51 积分**。

![NorCanvas 视频工作台中的 muse-video-2-ext 实测截图](https://upload.maynor1024.live/file/norcanvas-muse-video2/1797681702218_clipboard-2026-12-19T11-59-16-053Z-05d581fb.jpg)

这意味着，想在国内直接体验 Muse Video 2 系列，不必再自己准备海外 API Key：在 NorCanvas 的视频创作台选模型、写提示词、点生成即可。

---

## 一、截图里跑出了什么？

这次实测的主题是「A small red paper」：一盏红色纸灯笼在傍晚的微风里轻轻摆动。

**使用的提示词：**

> A small red paper lantern gently sways in a quiet evening breeze. Slow steady camera push-in, warm light, one continuous shot, subtle ambient room tone.

**界面显示的参数：**

| 项目 | 截图中的设置 |
|---|---|
| 模型 | `muse-video-2-ext` |
| 分辨率 | 720p |
| 画幅 | 16:9 |
| 时长 | 4 秒 |
| 音频 | 有声 |
| 预计扣账 | 51 积分（实际以生成为准） |
| 生成时间 | 2026/12/19 19:47:08 |

从结果看，画面是一盏发着暖光的红色纸灯笼，背景是虚化的暖色光斑，镜头缓慢推近，整体接近一段完整的电影感空镜。播放器显示时长 **0:04 / 0:04**，说明这是 4 秒成片；右侧还有「复用提示词」按钮，方便基于同一段提示词继续调参。

输入框的提示语也值得注意：**「描述镜头运动、主体动作、场景氛围和画面风格，输入 @ 引用参考图...」**——也就是说，除了纯文字生成，工作台还支持用 `@` 引用参考图来控制画面风格或主体。

---

## 二、`muse-video-2-ext` 是什么？

需要先把名字理清楚。

**Muse Video 2 是 Meta 的模型**，12 月 16 日正式发布。它不是 NorCanvas 自研的模型，NorCanvas 是把它接入到自己的无限画布工作台里，用户用积分调用。

根据 Meta 官方与公开报道，Muse Video 2 的主要能力包括：

- **最长 30 秒**的单段视频生成，输出 **720p**；
- **音画同步**：对白、音效、环境声和配乐可以随画面一起生成；
- **多模态输入**：支持文本、图片、视频、音频作为参考；
- **自然语言编辑**：可以用提示词修改已有视频的物体、镜头、风格与声音；
- **续写（Extend）**：从视频最后一帧继续生成，保持动作、光线和声音连贯；
- **多镜头叙事**：可以把多个片段组合成更长的故事。

在发布当天的第三方盲测榜中，Muse Video 2 在 Arena 的三项视频排行榜均拿到第一，在 Artificial Analysis 的六项视频榜中拿下五项第一，一度被称为「视频生成新王」。

而 **`muse-video-2-ext` 从命名看属于 Muse Video 2 的 Extend / 扩展分支**。在第三方 API 平台的文档里，`muse-video-2-ext` 通常用于从源视频最后一帧续写新片段，输出 720p 有声视频，且只返回新增片段。但从你这张截图看，NorCanvas 工作台里的 `muse-video-2-ext` 已经可以直接用于**文生视频**，不一定非要上传源视频。

> 小提醒：它和 NorCanvas 此前在 12 月 10 日上线的 **`muse-video-ext`** 不是同一个模型 ID。后者支持 2–10 秒、720p、文生视频和最多 9 张参考图，但官方说明明确它**不是视频续写模型**。这次截图里的新 ID 是 `muse-video-2-ext`，多了「2」，指向 Meta 新一代 Muse Video 2 系列。

---

## 三、NorCanvas 工作台怎么用？

整个流程是典型的「提示词 + 参数」式视频生成，不需要自己配置 API：

1. **打开视频工作台**：访问 [norcanvas.com/zh/video?model=muse-video-2-ext](https://norcanvas.com/zh/video?model=muse-video-2-ext)，需要先登录。
2. **确认模型**：在输入框下方选择「视频创作」，模型下拉切换到 `muse-video-2-ext`。
3. **写提示词**：描述镜头运动、主体动作、场景氛围和画面风格；需要参考图时用 `@` 引用。
4. **设置参数**：选择 720p、画幅（截图为 16:9）和时长（截图为 4 秒）。
5. **查看估价并生成**：界面会先显示预计扣账积分，确认后点生成；成功后可在结果区播放、下载或复用提示词。

NorCanvas 的定位是 **AI Infinite Canvas 无限画布**：提示词、参考图、生成结果、视频片段都放在同一块画布上，方便反复迭代。平台还内置提示词库，公开资料显示有 4000+ 条提示词，其中视频类 2500+ 条。

---

## 四、积分和成本怎么看？

NorCanvas 用的是**积分制**，不是直接按美元结算：

- 新用户注册赠送 **42 欢迎积分**；
- 免费账户走慢速通道，每次生成约排队 20 秒；
- 买过套餐或积分包的账户走快速通道，优先处理；
- 生成前工作台会显示**积分估价**，与 API 询价使用同一套规则；
- 这次 4 秒 / 720p 的 `muse-video-2-ext`，截图显示**预计扣账 51 积分**，实际以生成为准。

作为参照，Meta 官方 Model API 对 Muse Video 2 的定价是 **每秒 0.08 美元，输入和输出视频都计费**。但两套计费体系不同，不能直接把 NorCanvas 积分换算成美元；对国内用户来说，更直观的判断方式是看工作台生成前的积分估价。

---

## 五、适合拿来做什么？

从这次红灯笼短片的效果看，`muse-video-2-ext` 适合几类轻量创作：

- **氛围空镜**：灯笼、街景、雨夜、产品特写，几秒就能出一段有运镜的短片；
- **社交媒体素材**：16:9 横屏、9:16 竖屏都能做，适合短视频封面或动态海报；
- **分镜预演**：先生成 4 秒小样，确认镜头和风格后再扩写长提示词；
- **有声短片**：提示词里可以直接写环境声、对白或配乐，减少后期配音步骤。

需要注意的是，目前公开信息里还没有 NorCanvas 官方的 `muse-video-2-ext` 上线公告，模型列表和积分价格也可能随时调整。本文的上线判断来自 **12 月 19 日 19:47 的实际工作台截图**，Muse Video 2 的能力与定价则来自 Meta 官方与发布当天的公开报道。

---

## 相关链接

- **NorCanvas 首页**：<https://norcanvas.com/zh>
- **Muse Video 2-ext 视频工作台**（需登录）：<https://norcanvas.com/zh/video?model=muse-video-2-ext>
- **NorCanvas 支持模型说明**：<https://norcanvas.com/zh/blog/supported-models>
- **NorCanvas API / MCP 文档**：<https://docs.norcanvas.com/product/api-and-mcp>
- **Meta 官方发布博客**：<https://research.meta.ai/blog/muse-video2-and-image2>
- **IT之家报道**：<https://www.ithome.com/1/043/500.htm>
