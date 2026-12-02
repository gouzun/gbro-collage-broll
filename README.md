# gbro-collage-broll

<p align="center">
  <img src="assets/demo-purple.gif" width="180" alt="深紫底：多人协作压出科幻胶片">
  <img src="assets/demo-yellow.gif" width="180" alt="芥末黄底：错误被印刷机批量放大">
  <img src="assets/demo-red.gif" width="180" alt="红底：导演之手摆放棋盘走位">
  <img src="assets/demo-teal.gif" width="180" alt="青绿底：剪刀裁开镜头轨道">
</p>

把一句约 5 秒的口播文稿，压成一个 sharp visual idea，再生成高级编辑风**半调纸拼贴（halftone paper-collage）静帧**和可直接用于 Omni 的动画提示词。

Turn a ~5s voiceover line into a premium editorial paper-collage still and a copy-ready Gemini Omni Flash first/last-frame animation prompt. This skill never calls Omni or generates a video.

## 效果

- 强烈平坦的纯色纸面色场 + 黑白 halftone 照片剪贴 + 彩色卡纸点缀
- 元素从空场逐件滑入、卡位、组装（stop-motion 质感），不是淡入或慢 zoom
- 默认交付适用于 9:16、5 秒、720×1280、24fps、无声视频的 Omni 提示词；由你在 Omni 中自行生成成片

## 工作流：三闸门审批

这个 skill 的核心不是直接视频生成，而是强制的三阶段审批，让你先把审美和参考帧确认好，再交给 Omni：

1. **Gate 1 · 隐喻确认** — 只输出视觉隐喻方案（核心意思 / 关键物件 / 底色 / 组装顺序），不生成任何图片视频
2. **Gate 2 · 静帧确认** — 确认后才生成彩色拼贴静帧 + contact sheet，再次等你确认
3. **Gate 3 · Omni 提示词交付** — 静帧通过后交付可复制的首尾帧组装动画提示词，以及 Image 1 / Image 2 的上传说明；不会调用 Omni 或生成视频

批量模式下支持部分通过：只有确认过的条目进入下一阶段。

## 环境要求

此版本只需要生成静帧的能力：

| 依赖 | 说明 |
|------|------|
| Codex 环境 | Gate 2 静帧生成依赖内置 `image_gen` 工具 |
| Gemini Omni | 由你自行在 Omni 网页或应用中使用；本 skill 不读取 API key、不调用 API |

仓库内旧视频生成脚本仅为历史兼容保留，默认流程绝不执行它们。

## 安装

把整个目录放进你的 agent skills 目录（例如 `~/.agents/skills/` 或 `~/.claude/skills/`）：

```bash
git clone https://github.com/pyang5166/gbro-collage-broll.git ~/.agents/skills/gbro-collage-broll
```

## 使用

对你的 agent 说：

```text
collage b-roll：很多人以为 AI 是来替你思考的，其实它更像一面镜子，会把你问题里的漏洞照出来。
```

触发词：`collage b-roll`、`纸拼贴 b-roll`、`半调拼贴`、`拼贴风格配画面`、`gbro-collage-broll`。

然后按 Gate 1 → Gate 2 → Gate 3 逐步确认即可。最后将两张参考图与交付的 prompt 复制到 Omni；批量给多句文稿也可以，每句一个隐喻和一份独立 prompt。

## 目录结构

```text
gbro-collage-broll/
├── SKILL.md                        # skill 主文档（三闸门协议 + Omni prompt 模板）
├── agents/openai.yaml              # Codex interface 配置
├── evals/evals.json                # 四条闸门行为评测
└── scripts/
    ├── check_setup.sh              # 旧版 Omni API 环境自检（默认流程不用）
    ├── generate_video.py           # 旧版 Omni API 链路（默认流程不用）
    ├── upload_file.py              # 旧版 Files API 辅助（默认流程不用）
    └── generate_veo_first_last.py  # 旧 Veo 链路（默认流程不用）
```

## FAQ

**为什么强制两次人工确认？**
错误的隐喻或静帧会让 Omni 的生成结果失控。Gate 1 和 Gate 2 先把方向确认好，最后才交付准确的参考帧说明和 prompt。

**会自动生成视频吗？**
不会。这个 skill 只生成静帧和 Omni prompt。你自己在 Omni 上传 Image 1（空白首帧）与 Image 2（完成尾帧）后生成视频。
