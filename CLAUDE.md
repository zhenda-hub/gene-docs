# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

AI 生成的文档与多媒体内容仓库。产出包括 HTML 幻灯片、播客音频、MP4 视频等。

## 输出归档规范

所有成品放入 `output/` 目录，按 `YYYY-MM-DD-项目名/` 格式建子文件夹：

```
output/
├── 2026-06-24-tianlong-babu/    ← 天龙八部视频项目
│   ├── tianlong-babu-8min.mp4
│   ├── video-presentation-tianlong.html
│   └── podcast-tianlong.mp3
├── 2026-06-24-color-palette/    ← 配色视频项目
└── 2026-02-wedding/             ← 婚礼文档项目
```

每次新项目完成后，中间产物（segments/、frames/、单个 mp3/txt）删除，只保留成品归档。

## 视频制作流水线

HTML 幻灯片 → 配音 → MP4，五步走：

### 1. 幻灯片 HTML

基于 `zzd-elegant-slides` skill 的设计系统：纯 CSS、暗色主题、scroll-snap、键盘导航。参考模板见 `output/` 下各项目的 `video-presentation-*.html`。

### 2. 分段脚本 → segments/

每张幻灯片写一段解说词 txt，中文，每段 120-180 字。

### 3. 逐段生成 MP3 + 测时

```bash
edge-tts --voice zh-CN-YunxiNeural --file seg.txt --write-media seg.mp3
ffprobe -v quiet -show_entries format=duration -of csv=p=0 seg.mp3
```

推荐男声 `zh-CN-YunxiNeural`（沉稳武侠风），女声 `zh-CN-XiaoxiaoNeural`。

### 4. 拼接音频

```bash
# 创建 concat 文件（file '...' 格式）
ffmpeg -f concat -safe 0 -i audio_concat.txt -c copy podcast.mp3
```

### 5. 截图 + 合成视频

```bash
# Playwright 截图每页 1280×720
# 创建 video_concat.txt（file + duration 格式）
ffmpeg -y -f concat -safe 0 -i video_concat.txt -i podcast.mp3 \
  -c:v libx264 -pix_fmt yuv420p -r 30 -map 0:v -map 1:a -shortest output.mp4
```

关键原则：**永远用 ffprobe 实测时长，不要估算**。音画对齐误差应 <2%。

## 依赖

```bash
pip install edge-tts    # TTS 语音合成
# ffmpeg                # 音视频处理（系统安装）
# Playwright MCP        # 浏览器截图
```
