---
name: gbro-collage-broll
description: 将约 5 秒口播文稿、观点句或抽象概念做成高级 editorial halftone paper-collage / 半调纸拼贴 B-roll，并交付可直接粘贴到 Gemini Omni Flash 的首尾帧动画提示词。用户说“collage b-roll”“纸拼贴 b-roll”“半调拼贴”“拼贴风格配画面”“用这段文稿做拼贴动画”“gbro-collage-broll”，或希望把一句文稿转成拼贴视觉隐喻时，必须使用此 skill。强制采用三阶段审批：先只提视觉隐喻，用户确认后才生成彩色拼贴静帧，静帧再次确认后只输出 Omni 所需的提示词和参考帧说明。绝不调用 Gemini Omni Flash、Veo 或任何视频生成 API。
compatibility: 在 Codex 环境运行（Gate 2 依赖内置 image_gen）。Gate 3 只产出 Omni 提示词和参考帧说明，不需要 GEMINI_API_KEY、google-genai、Python 或 ffmpeg。
---

# gbro Collage B-roll

把一句约 5 秒的口播压成一个 sharp visual idea，再做成高级编辑风纸拼贴组装动画。

默认链路：

1. 只设计视觉隐喻，等待用户确认
2. 只生成最终静帧，等待用户确认
3. 交付可直接用于 Gemini Omni Flash 的动画提示词和参考帧说明

这两个确认闸门是工作流的一部分。它们让用户把注意力放在审美和方向上，并确保交给 Omni 的参考帧和提示词准确无误。

## 强制审批协议

### Gate 1：隐喻确认

收到文稿后，先提视觉隐喻，不生成图片、不生成视频、不调用任何视频模型。

向用户交付每条的：

- 核心意思
- 情绪
- 一句话视觉命题
- 3–6 个关键物件
- 建议底色与局部点色
- 预期组装顺序

然后明确停下，等待用户回复“可以”“通过”“全部通过”或给出逐条修改意见。

如果用户只确认部分编号，只让通过的条目进入 Gate 2；未通过条目继续修改隐喻。

### Gate 2：静帧确认

隐喻确认后，才写 visual spec 和 imagegen prompt，并用 Codex `imagegen` 生成最终静帧。

把原图保存到项目目录，生成带编号的静帧 contact sheet，向用户展示并再次停下。此阶段仍然不调用 Omni Flash，也不生成视频。

如果用户只确认部分静帧，只让通过的条目进入 Gate 3；需要修改的静帧先重生并重新确认。

### Gate 3：Omni 提示词交付

静帧确认后，为每条已通过的静帧准备一份可复制的 Gemini Omni Flash 首尾帧动画提示词。说明用户应将纯色空场作为 Image 1、确认过的拼贴静帧作为 Image 2 上传到 Omni，再粘贴该提示词。

绝不调用 Gemini Omni Flash、Veo 或任何视频生成 API；不要检查或要求 API key，不要安装依赖，不要创建视频、contact sheet 或 QA 成片。用户自行在 Omni 中生成和下载视频。

## 成功标准

- 一句话只表达一个清晰隐喻
- 同一批画面有统一设计语言，但不强制全部蓝底
- 背景是强烈、平坦、均匀的色场，可按语意变化
- 主体以黑白 halftone photographic cut-outs 为骨架
- 关键卡片、按钮、胶片、规则册等允许使用红、黄、青、橙、紫、奶油白等彩色纸张
- 所有纸片有清晰裁切边、奶油白 keyline、低透明度柔和阴影和纸张颗粒
- 动作是 assemble-from-empty，而不是轻微漂移、晃动或慢 zoom
- 无字幕、无口播全文、无 logo、无水印、无 UI
- 默认提示词规格为 9:16、5 秒、720×1280、24fps、无声；最终视频由用户在 Omni 中生成

## 什么时候不要用

- 需要精确控制图层、遮挡、镜头穿越或可编辑时间线：改用分层动画工具（如 HyperFrames 类 HTML 渲染视频方案）
- 只需要视频提示词、不需要静帧：可直接写 prompt，不必走完整流程
- 需要真实人物产品广告或口播演员：不要走本拼贴流程
- 用户明确要可逐层修改的透明素材：本 skill 默认不拆透明图层

## 默认项目目录

使用北京时间 `Asia/Shanghai` 命名：

```text
~/hyperframes-projects/YYYY-MM-DD-collage-broll-标题/
```

批量项目推荐结构：

```text
<project>/
├── brief.md
├── visual-spec.json
├── imagegen-prompts.md
├── gate2-qa.md
├── still-contact-sheet.jpg
├── 01-概念名/
│   ├── omni-prompt.txt
│   ├── frames/
│   │   ├── last-frame-original.png
│   │   └── first-frame.png
│   └── omni-instructions.md
└── 02-概念名/...
```

## Phase 1：设计视觉隐喻

先把文稿压成一个视觉命题。

提取：

- 核心意思：观众最终要看懂什么
- 情绪：冷静、惊讶、紧迫、豁然开朗、荒诞、反讽
- 动作动词：打开、连接、漏掉、装订、归档、点亮、压缩、分叉、组装
- 可视化隐喻：机器、时钟、胶片、档案柜、控制台、规则册、漏斗、轨道、棋子

不要把文稿逐字放进画面。默认一条文稿只做一个隐喻，控制在 3–6 个关键物件；元素过多会让语意变弱，也会让 Omni 组装不稳定。

批量隐喻优先形成前后叙事：例如先表现手工消耗与经验流失，再表现规范沉淀与人机分工。

### Gate 1 输出示例

```text
1. 核心意思：经验每次都在重复消耗
   视觉隐喻：熟练剪辑师围着巨大的胶片时钟逐帧裁切，时钟走完一圈却只得到一小段成片
   关键物件：胶片时钟、剪辑师、剪刀、短胶片
   色彩：焦橙底，奶油白与浅青点色
   组装顺序：时钟 → 人物与剪刀 → 胶片 → 最终短输出
```

输出后停下等待确认。

## Phase 2：生成彩色拼贴静帧

隐喻确认后，先写自包含的 `visual-spec.json`，再写 imagegen prompt。

### Visual spec

```json
{
  "script_meaning": "",
  "visual_metaphor": "",
  "style_signature": "flat bold color field, mixed black-and-white halftone cut-outs and colored cardstock accents, crisp cut edges, cream keylines, soft paper shadows, editorial paper collage",
  "aspect_ratio": "9:16",
  "color_field": {
    "background_hex": "",
    "accent_colors": [],
    "paper_grain": "fine uncoated-paper fiber"
  },
  "elements": [
    {
      "what": "",
      "role": "",
      "motion": "",
      "placement": ""
    }
  ],
  "composition": {
    "layout": "",
    "negative_space": "",
    "final_frame": ""
  },
  "motion_plan": "structure first, subject or cards second, action and result last",
  "avoid": "typography, readable letters, numerals, logos, watermark, UI, subtitles, glossy 3D, photoreal environment"
}
```

### 色彩规则

不要把 cobalt blue 当成唯一默认值。根据语意挑选强色场，并在一批作品中保持“同设计语言、不同底色”：

- 焦橙 / 红：时间消耗、劳动、紧迫
- 芥末黄：工具、警示、经验漏失
- 墨绿：认知、审美、系统重置
- 深紫：规范、沉淀、长期记忆
- 青绿：判断、协作、自动执行

主体可以黑白半调为主，但局部彩色纸张必须服务信息层级，不要为了彩色而彩色。

### Imagegen prompt 模板

使用 Codex 内置 `image_gen` 工具（如有本地 `imagegen` skill 则一并遵守）：

```text
Use case: ads-marketing
Asset type: final still frame for a 9:16 image-to-video B-roll clip
Primary request: Create a finished editorial paper-collage image expressing [一句话视觉命题].
Scene/backdrop: perfectly flat [颜色] paper field [hex] with subtle uncoated paper fiber.
Style/medium: premium editorial stop-motion paper collage; black-and-white halftone photographic cut-outs mixed with selective [点色] colored cardstock.
Composition/framing: vertical 9:16 locked poster frame; central subject within the middle 70 percent; generous clean color-field negative space; 3–6 large separable paper groups for later assemble-from-empty animation.
Materials/textures: visible printed halftone dots, crisp machine-cut edges, thin warm-cream paper keylines, soft low-opacity physical drop shadows.
Constraints: [本条隐喻必须一眼看懂的关系].
Avoid: no typography, no readable letters, no numerals, no logos, no watermark, no UI, no subtitles, no glossy 3D, no photoreal environment, no clutter.
```

### 静帧 QA

- 隐喻是否一眼看懂
- 主体是否集中
- 是否有假字、logo、水印或 UI
- 是否保留足够纯色场，方便从空场组装
- 是否是 3–6 个清晰大组，而不是满屏碎片
- 同一批是否统一质感但有色彩变化

将通过 QA 的原图复制到项目目录，生成带编号的静帧 contact sheet，展示给用户并停下等待 Gate 2 确认。静帧 QA 结论写入 `<project>/gate2-qa.md`。

如果用户要求重生部分静帧，重生后生成 `still-contact-sheet-v2.jpg`（后续轮次递增 v3、v4…），保留旧版 contact sheet 不覆盖，方便对比。

## Phase 3：交付 Omni Flash 提示词

静帧确认后，不生成视频。为每个已通过条目创建 `<item>/omni-prompt.txt` 和 `<item>/omni-instructions.md`，在回复中直接给出可复制的 prompt。

### 1. 准备参考帧说明

保留已确认的静帧作为 **Image 2（完成尾帧）**。另准备一张与其完全相同底色、9:16 的纯色空纸面作为 **Image 1（空白首帧）**。如当前环境可以生成或导出图片，可将二者保存为 `<item>/frames/first-frame.png` 和 `<item>/frames/last-frame-original.png`；否则清楚说明两张图各自应是什么，由用户自行准备。

除非用户明确要求从基础物件开始，否则 Image 1 必须是完全空白的色场。

### 2. 写 Omni 动画 prompt

动作顺序默认采用：

```text
基础结构 → 人物或关键卡片 → 连接件 → 动作 → 最终结果
```

Prompt 模板：

```text
Paper-collage stop-motion assembly, using Image 1 as the exact empty first frame and Image 2 as the exact completed last frame. In one continuous locked-off vertical shot, open on the empty flat [color] paper field.

Assemble the scene piece by piece with crisp physical stop-motion timing: [按顺序描述 3–6 个元素如何滑入、卡位、连接和完成动作]. End by holding the supplied completed composition.

Preserve the exact 9:16 framing, [hex] color field, colored cardstock accents, uncoated paper grain, halftone dots, cream keylines, crisp cut edges and soft shadows. Restrained tactile 2D paper craft only.

No scene cuts, no camera movement, no zoom, no morphing, no new objects, no text, no letters, no numbers, no logos, no watermark, no UI, no sound.
```

每条 prompt 都要明确 Image 1 是空首帧、Image 2 是确认过的完成帧。最终构图必须贴近 Image 2，不让模型自由改造尾帧。

### 3. 用户在 Omni 中使用

向用户交付以下简短说明：

1. 在 Gemini Omni Flash 新建视频生成任务。
2. 上传 Image 1（空白首帧）和 Image 2（确认过的完成尾帧），顺序不可颠倒。
3. 粘贴 `omni-prompt.txt` 的完整内容，设为 9:16、5 秒、24fps、无声（若 Omni 界面提供这些选项）。
4. 由用户自行点击生成、审阅和下载成片。

不要代替用户调用 Omni，也不要要求、读取或记录 `GEMINI_API_KEY`。

## 提示词 QA

交付前检查：

- 明确指明两张参考图的顺序和用途
- 动作是逐件 assemble-from-empty，而不是整体淡入
- 保留确认静帧的构图、色场、纸张材质与半调质感
- 明确禁止切镜、镜头运动、变形、新物体、文字、logo、UI 和声音
- 每个条目都有独立可复制的完整提示词

## 默认交付

向用户交付：

- 每条 `<item>/omni-prompt.txt`
- 每条 `<item>/omni-instructions.md`（两张参考图说明与使用步骤）
- 一句说明每条文稿如何转成视觉隐喻

本 skill 不交付视频、不生成 contact sheet、不运行视频 QA。旧的 Omni/Veo 脚本仅作历史兼容保留，默认流程绝不调用它们。
