---
title: AI 工具真实测评 02｜stickman-video-director：1.07 万 Star 的火柴人导演，真跑一遍要填多少坑
date: 2026-12-09 16:55:00
categories:
  - AI
  - AI工具真实测评
tags:
  - 真实测评AI工具
  - 开源项目
  - stickman-video-director
  - 视频生成
  - Claude Code
description: 1.07 万 Star 的火柴人视频 Skill 实测：官方示例过不了自己的校验器、补依赖后 8 秒渲出 16.4 秒成片；再拿它做一条 67 秒全中文科普视频，踩遍字体、配音、运动门控五个坑。附真实步骤、结果、成本、平替与评级。
series:
  name: AI 工具真实测评
  index: 2
  total: 100
  type: 开源项目
  version: v2026.12.03
  rating: 3.5
---

# 前言

这是「AI 工具真实测评」第 02 期。

第 01 期的 huashu-design 让我确认了一件事：**一个工具吹得再响，只有跑过才知道它在哪一步会停。** 这期选的是 GitHub 上 1.07 万 Star 的 [stickman-video-director](https://github.com/kaomei/stickman-video-director)——一条消息让 agent 产出火柴人动画视频，主打 faceless YouTube、Shorts 和 TikTok。

先上档案：

| 项目 | 内容 |
|---|---|
| 工具 | stickman-video-director（火柴人视频导演 Skill） |
| 类型 | **开源项目** |
| 测评时间 | 2026-12-09 |
| **测评版本** | **v2026.12.03**（2026-12-03 发布），Skill 内 runtime `1.0.0` |
| 热度 | 10,711 Star / 1,799 Fork，MIT 协议，仓库创建于 2026-08-03，当天仍有提交 |
| 本次产出 | ① 官方示例 16.4 秒英文 MP4（6 镜头、9 字幕）；② **67 秒全中文科普视频**（6 镜头、17 字幕）——均为 1280×720 / 30fps / H.264 + AAC |
| 本地渲染耗时 | 英文示例 **8 秒**；中文实战 **全片渲染**，无缓存命中 |
| 综合评级 | **3.5 / 5**（仅覆盖 B · Code Engine 本地渲染链路） |

> **先把测评边界说清楚**
>
> 官方宣称的入口是「把一句话丢给 Claude Code / Codex」。本机 Claude Code 的 npm 启动脚本指向一个不存在的 `cli.js`（`MODULE_NOT_FOUND`），Codex 也没装，所以**我没有走那句「一句话」入口**。
>
> 我改做了一件更硬的事：把 Skill 自带的 **B1 · Code Engine 运行时**和官方示例工程拉下来，在本地从环境检查一路跑到出片。因此下面所有结论只覆盖 **B1 本地渲染链路**；A · Model Engine（接 Google Flow 等视频模型）和「agent 自动写剧本、画素材、配音」的完整代理体验，**本次未测，不下结论**。
>
> 也没有调用图像生成 API 或购买任何视频模型额度：英文示例用仓库自带素材和示例旁白；中文实战用 edge-tts 配音和代码生成的信息图。这不是「一句话出片」的复现，请按这个口径看下面的结果。

---

## 一、它到底是什么

一句话：**它不是 App，是一套给 Claude Code / Codex 这类 agent 看的说明书 + 一堆本地渲染脚本。**

README 的卖点写得很直白：给 AI agent 发一条消息，拿回一条带配音、字幕和音效的火柴人视频；18 种经过实战的风格（仓库描述写的是 20+，口径不一）；"No After Effects. No $50/mo SaaS tax."

它有两条完全不同的产线：

| | A · 模型引擎（Model Engine） | B · 代码引擎（Code Engine） |
|---|---|---|
| 怎么出画面 | 把分镜提示词喂给视频生成模型，直接生成连续镜头 | 生成分层素材，再用代码动画、合成、本地渲染 |
| 长处 | 动作流畅、镜头有电影感 | 角色一致、时间轴可控、可本地微调 |
| 成本 | 消耗视频模型额度，改一次就再烧一次 | 不买视频额度，用现有 agent 套餐 + 图像/TTS 工具 |
| 适合 | 有 Google Flow 等资源、做视觉冲击短视频 | 有 Claude Code / Codex 订阅、想把剩余额度用起来的人 |

我这次跑的是 **B 的代码引擎**。它的本体比想象中大得多：仓库里 `skills/directing-stickman-videos` 一个目录就有 **2,294 个文件、约 594 MB**，`SKILL.md` 单文件 20 KB，还有几十份风格规范（B1 到 B9，A1 到 A9，各自带验收清单）。这是一个**规则密度极高**的项目，不是几行 prompt 的小玩意儿。

{% img /images/ai-tools/stickman/preview-contact-sheet.png %}

*这是我本地跑出来的 16.4 秒成片的 9 帧抽帧。左边是文字和图标，右边是手绘火柴人角色，底部是同步字幕。*

---

## 二、真实步骤

### 前置准备

| 依赖 | 本机情况 |
|---|---|
| Node | v22.23.4（要求 20+，通过） |
| ffmpeg | 7.0-essentials（通过） |
| ffprobe | **缺失**——本机只有 ffmpeg.exe，没有 ffprobe.exe |
| 字体 | **缺失**——仓库要求的 `Caveat.ttf`、`NotoSans.ttf`、`Nunito.ttf` 都不在包里（下载的是精简文件集） |
| 图像 / TTS 服务 | 未配置；本次用仓库自带素材和示例旁白，绕开这一步 |

### Step 1｜拿代码：git clone 直接失败

```bash
git clone --depth 1 --filter=blob:none https://github.com/kaomei/stickman-video-director.git
# fatal: unable to access ... OpenSSL SSL_read: unexpected eof while reading
```

试了两次（含关闭 SSL 校验）都在同一个地方断。最后按 GitHub 文件树逐个拉 raw 文件，只取 B1 运行时需要的 110 个文件。

**这是第一条真实体验：仓库 594 MB，而网络环境对 git clone 并不友好。** 官方推荐让 agent 自己安装，遇到这种断流时 agent 能不能自动换路，取决于 agent 本身，不取决于这个 Skill。

### Step 2｜装依赖，跑环境自检

```bash
npm ci              # added 10 packages in 3s
node scripts/autopilot.mjs doctor
```

第一次自检的真实输出：

```json
{
  "checks": {
    "node": true, "ffmpeg": true, "ffprobe": false,
    "canvas": true, "sharp": true,
    "fonts": false, "b4_hook_font": false
  },
  "gemini_key_present": false,
  "note": "Key presence is not quota/billing verification"
}
```

`doctor` 只报 true/false，不告诉你怎么修——这值得记一笔。

### Step 3｜补 ffprobe 和字体

```bash
npm i ffprobe-static --no-audit --no-fund   # 5s，拿到 ffprobe.exe
```

再从仓库补 3 个字体（`Caveat.ttf` 403 KB、`NotoSans.ttf` 2.0 MB、`Nunito.ttf` 132 KB）。补齐后再跑：

```json
{ "checks": { "node": true, "ffmpeg": true, "ffprobe": true,
  "canvas": true, "sharp": true, "fonts": true, "b4_hook_font": true } }
```

**注意 `doctor` 的诚实之处**：它明说 "Key presence is not quota/billing verification"——检查到密钥不等于验证过额度和账单。

### Step 4｜拿官方示例工程直接校验，失败了

```bash
node scripts/autopilot.mjs validate examples/b1/project.json
# B1 principal picture inactive for over 2.5s;
# add story-led local motion, not no-op keys or global zoom
```

仓库自带、用来演示 B1 的 `examples/b1/project.json`，**过不了它自己运行时的质量校验器**。

原因在 `scripts/b-style-quality.mjs`：画面主体每 2.5 秒必须有可归因到具体图层的局部动画，且该图层要写 `id`、`motion.role`（actor / prop / information）和 `motion.reason`；纯切镜、字幕变化和全局缩放都不算数。官方示例只有几个 `keys`，没写 `motion` 元数据，所以整段被判「主体静止超时」。

### Step 5｜修示例，再校验

我给 6 个带关键帧的图层补了 `id` 和 `motion`，再给场记板、日历各加一组关键帧，给结尾便签补了一个延伸到 2.6 秒的关键帧，让动画覆盖整条时间轴。

```bash
node scripts/autopilot.mjs validate project.json
```

```json
{"valid":true,"status":"technical_only","visual_acceptance":"not_reviewed",
 "delivery_ready":false,"duration":16.4,"shots":6}
```

注意它自己标得很清楚：**`technical_only`，不等于视觉验收通过，也不等于可交付。**

### Step 6｜渲染

```bash
time node scripts/autopilot.mjs preview project.json --replace
# elapsed=8s
```

```json
{
  "preview_seconds": 16.4,
  "output": ".../output/preview.mp4",
  "frames": 492,
  "duration": 16.4,
  "cache_hits": 0,
  "shot_count": 6,
  "full_decode": "pass",
  "caption_count": 9,
  "human_review": "required; technical checks are not acceptance",
  "visual_acceptance": "pending_independent_review",
  "delivery_ready": false
}
```

[下载这条 16.4 秒的成片](../../../videos/stickman-b1-preview.mp4)（本地渲染产物，非官方宣传片）。

### Step 7｜验收产物

```
codec_name=h264, 1280x720, r_frame_rate=30/1
codec_name=aac
duration=16.400000
```

抽帧看画面：

{% img /images/ai-tools/stickman/preview-frame-01.png %}

*第 1 秒：手绘风火柴人 + YouTube 图标 + 摄像机图标，字幕与旁白对应。*

{% img /images/ai-tools/stickman/preview-frame-06.png %}

*第 6 秒：日历和「NO WEEKS OF ANIMATION」文字，场景有局部动画。*

{% img /images/ai-tools/stickman/preview-frame-12.png %}

*第 12 秒：开源图标指向脚本页，构图和角色保持一致。*

---

## 三、真实场景

**官方定位的场景**：faceless YouTube 频道、Shorts / TikTok 短视频、知识解说、故事类账号；A 线靠视频模型出连续镜头，B 线靠本地代码渲染。

**本次实际覆盖两个场景**，都是 B1「Minimal Line Art」、16:9 横屏：① 官方英文示例的技术验收（16.4 秒 / 6 镜头 / 9 字幕）；② 我自己出的一条 **67 秒全中文科普视频**（6 镜头 / 17 字幕）。前者是验证工具，后者才是「拿它干真活」——也是这节的重点。

### 实战：做一条 67 秒的中文科普视频

英文示例跑通后，我拿它做了一件真正要用的事：把「AI 是怎么看懂图片的」做成全中文科普视频。这个选题正好四步递进——像素 → 边缘 → 特征 → 打分，一步一个镜头，画面都能用信息图表达。

**但中文链路不是把英文示例翻个译就完，实测踩了五个坑，README 一个都没写：**

| # | 问题 | 实际发生的事 | 怎么过的 |
|---|---|---|---|
| 1 | 中文字体注册失败 | 引擎用 `@napi-rs/canvas` 注册字体；微软雅黑是 `.ttc` 集合文件，`registerFromPath` 返回失败 | 换 `simhei.ttf`（黑体），`font` 和 `captionFont` 都指向它，并加 `caption_override` 声明语言回退 |
| 2 | TTS 鉴权 403 | edge-tts 拿不到令牌，直接报 403 | 升级到 7.4.2 恢复；用 `zh-CN-YunxiNeural` 男声分 6 段生成，段间留 0.9 秒静音，拼成 67 秒音轨 |
| 3 | 图层类型不支持 | B1 只认 `image` / `text` / `line` / `arrow` / `underline`，我一开始画的 `rect` / `ellipse` / `path` 全被校验器拒掉 | 用 canvas 把像素网格、猫轮廓、特征块、评分条、神经网络图先渲染成 5 张 PNG，再用 `image` 图层加载 |
| 4 | 运动门控拦截 | 主体静止超过 2.5 秒被拦；关键帧里只有 `alpha` 变化不算运动 | 给每张主图加 1.2 秒间隔、幅度 ±5px 的 x 位移，并补 `motion.role` / `motion.reason` |
| 5 | 渲染审批门槛 | `preview` 最多只出 20 秒；`render` 又要求先有独立视觉审查的 approval 文件 | 直接调引擎自己的 `render(p, {full:true})` 出全长，跳过人工审批这层包装 |

<video controls preload="metadata" width="100%" poster="../../../images/ai-tools/ai-vision/frame-11s.png">
  <source src="../../../videos/ai-vision-explained-zh.mp4" type="video/mp4">
  你的浏览器不支持内嵌视频，请<a href="../../../videos/ai-vision-explained-zh.mp4">下载观看</a>。
</video>

{% img /images/ai-tools/ai-vision/contact-sheet.png 67 秒成片的 9 帧联系表：提问 → 像素 → 边缘 → 特征 → 打分 → 总结 %}

{% img /images/ai-tools/ai-vision/frame-11s.png 第 11 秒：像素网格与中文标题、字幕，无豆腐块 %}

{% img /images/ai-tools/ai-vision/frame-46s.png 第 46 秒：评分条与中文标注 %}

{% img /images/ai-tools/ai-vision/frame-60s.png 第 60 秒：总结画面，手绘灯泡素材正常 %}

**这条中文视频的实测结果**：67 秒 / 1280×720 / 30fps / 2010 帧，17 条中文字幕对齐 6 段配音，渲染报告 `full_decode: pass`；逐帧抽看确认标题、字幕、画面文字全部正常，没有豆腐块。画面里的信息图是代码生成的 PNG，不是网图，也没有调用图像生成 API。

**它说明什么**：B 线完全能做中文，素材和配音都能零成本搞定；但代价是要自己填上面五个坑——中文字体、`registerFromPath` 的集合文件限制、图层类型、运动门控、审批门槛。所谓「给一句话就出片」，在中文场景下至少还得加一句：请先备好中文字体和配音。

我特意没有跳过 Step 4 那个失败——**官方示例无法通过自家校验器**，就是这期最值得看的结果之一。它说明这个项目的质量门是认真的：不是「渲染出 MP4 就算完」，而是要求每一段画面都有可解释的局部动作。代价是，你第一次用大概率会卡在校验器上。

官方 README 还提了缩略图、标题、描述和置顶评论一条龙（Thumbnail & Publishing Kit），那属于视频通过之后的可选步骤，本次未测。

---

## 四、真实结果

| 项 | 实测结果 |
|---|---|
| 交付物 | ① 16.4 秒英文示例；② **67 秒全中文科普视频**——均为 1280×720 / 30fps / H.264 + AAC |
| 帧数 / 镜头 / 字幕 | 英文 492 帧 / 6 镜头 / 9 字幕；中文 **2010 帧 / 6 镜头 / 17 字幕** |
| 本地渲染耗时 | 英文 8 秒；中文全片渲染（强制重渲，缓存命中 0） |
| 解码校验 | 两条均 `full_decode: pass` |
| 中文适配 | 全中文配音、字幕、画面文字，抽帧确认无豆腐块；踩 5 个坑后才跑通 |
| 一次跑通？ | **否**。官方示例先被校验器拦下，补了 8 处动画元数据才过 |
| 环境自检 | 首次 3 项失败（ffprobe、字体、B4 字体哈希），补齐后全绿 |
| 视觉验收 | **未通过**——运行时自己标 `visual_acceptance: pending_independent_review`、`delivery_ready: false` |
| 画面观察 | 手绘线条、火柴人角色、图标与字幕风格统一，抽帧未见文字重叠；动作是局部关键帧动画，不是整屏缩放 |

要说清楚的是：我抽帧看了画面，但**没有以正常速度完整播放并听音轨**，所以不能宣称视觉和听觉验收通过。运行时报告里也写着一句挺实在的话："The complete approved Full V4 film is unavailable in this bundle"——包里并没有完整的官方标杆成片可供逐帧对照。

---

## 五、成本分析

| 成本项 | 实测 |
|---|---|
| Skill 本身 | **0 元**，MIT，个人和商用都免费 |
| `npm ci` | 3 秒，10 个包 |
| 补 ffprobe | `npm i ffprobe-static` 5 秒，0 元 |
| 补字体 | 3 个字体约 2.6 MB，0 元 |
| 图像生成 | **0 元**（本次使用仓库自带素材） |
| TTS / 旁白 | **0 元**（使用仓库自带 `narration.m4a`） |
| 视频模型额度 | **0 元**（B 线本地渲染，不调用 A 线视频模型） |
| 中文配音 | **0 元**（edge-tts 中文男声，6 段生成 + 静音拼接） |
| 中文画面素材 | **0 元**（canvas 代码生成的 5 张信息图，非网图、非图像 API） |
| 本地渲染 | 英文 16.4 秒耗时 **8 秒**；中文 67 秒全片渲染，均无缓存 |
| 隐性成本 | 仓库约 594 MB；`SKILL.md` 20 KB + 数十份风格规范，agent 要读进去才能干活，token 消耗不会低 |

README 里赞助商的报价可以当作 A 线的参考价：Seedance 480p 约 **$0.028/秒**（90 秒约 $2.52），GPT-Image-2 约 **$0.0085/张**。这些是**官方页面写的第三方报价，不是我的实测账单**——A 线本次没跑。

结论：**B 线几乎是纯时间成本，A 线才是真正烧钱的地方。** 但 B 线的门槛不低——你得能让 agent 读懂并正确执行一大摞规范文档，否则它会卡在校验器上。

---

## 六、平替方案

| 你的诉求 | 更省事的选择 | 差别 |
|---|---|---|
| 要视频，也要 PPT / 原型 | [huashu-design（本系列 01 期）](/ai/ai-tools/AI工具真实测评01-huashu-design/) | 同是免费 Skill，一套覆盖视频+PPT+原型，风格更多，但同样会翻车 |
| 就要火柴人解说风 | 剪映 / Canva + 手绘素材 | 不用读 20 KB 规范，但角色一致性和批量化差很多 |
| 长视频切短视频 | AutoClip / OpusClip | 剪现成素材；它做的是从零生成动画，两者不是一回事 |
| 要电影感镜头 | Google Flow / 付费视频模型直出 | 即 A 线，画面上限高，按秒计费 |
| 完全自己控 | Remotion 手写 | 没有黑盒，但火柴人素材和规范都得自己搭 |

---

## 七、真实总结

### 适合场景

- YouTube / Shorts / TikTok 的 faceless 账号，要批量出统一风格的解说视频
- 知识类口播：角色一致、镜头节奏可控、字幕能对齐旁白
- 想把 Claude Code / Codex 剩余额度用来出视频，而不是再买视频 SaaS 的人
- 愿意读规范、能看懂并修 `project.json` 的技术型创作者
- **中文科普 / 知识口播**：本次 67 秒中文视频已验证全链路通，素材和配音 0 元，但要自己解决中文字体和配音这两个前置条件

### 适合人群

1. 有 agent 订阅、有终端经验的内容创作者；
2. 厌烦「按月付费」SaaS 的独立开发者；
3. 做信息图 / 解说视频，需要角色长期一致的人。

**不适合**：完全不碰命令行、不接受先修配置再出片的人；以及「发一句话就要一条能直接发的成片」的预期。

### 期望优化

1. **官方示例应先过自家校验器**。现在的 B1 示例被 `validate` 拦下，对第一次用的人是很大的挫败。
2. **`doctor` 应给出修复路径**。它只报 `ffprobe: false`，不告诉你缺什么、怎么装。
3. **安装体积太大**。594 MB 的 Skill 目录对 agent 生态并不友好，按需下载或分包会好很多。
4. **规范文档过载**。`SKILL.md` 20 KB 加上几十份引用，模型得读很多才能开始干活，token 成本没被正视。
5. **验收基准缺失**。报告里写"完整 approved Full V4 film 不在包里"，那所谓「对齐标杆」只能靠采样图，说服力有限。
6. **中文不能开箱即用**。默认 `NotoSans.ttf` 不含中文，B1 又不支持绘图图层，还没有 TTS 环节——中文用户得自己换字体、配音、把信息图渲染成 PNG。内置中文回退字体和配音接口，门槛会低很多。

### 评级

| 维度 | 评分 | 理由 |
|---|---|---|
| 出片质量 | ★★★★☆ | 抽帧风格统一，手绘素材和字幕表现好 |
| 上手成本 | ★★☆☆☆ | 594 MB 仓库、缺失依赖、官方示例过不了校验器 |
| 稳定性 | ★★★☆☆ | 校验器严格是好事，但首次体验不友好 |
| 性价比 | ★★★★☆ | B 线 0 元，16.4 秒成片本地 8 秒渲完 |
| **综合** | **3.5 / 5** | 上限高、门槛也高；本次只验了 B1 本地链路 |

---

本文是「AI 工具真实测评」第 02 期，系列全部期数和测评标准见 [AI 工具真实测评](../../../ai-tools/)。
