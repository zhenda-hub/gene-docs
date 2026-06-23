# AGENTS.md — Codex 项目规则

## 项目概述

AI 生成的文档与多媒体内容仓库。产出包括 HTML 幻灯片、播客音频、MP4 视频等。

## 输出归档规范

所有成品放入 output/ 目录，按 YYYY-MM-DD-项目名/ 格式建子文件夹：

`
output/
├── 2026-06-24-tianlong-babu/
│   ├── tianlong-babu-8min.mp4
│   ├── video-presentation-tianlong.html
│   └── podcast-tianlong.mp3
├── 2026-06-24-color-palette/
└── 2026-02-wedding/
`

每次新项目完成后，中间产物（segments/、frames/、单个 mp3/txt）删除，只保留成品归档。

## 视频制作流水线

HTML 幻灯片 → 配音 → MP4，五步走：

### 1. 幻灯片 HTML

纯 CSS、暗色主题、scroll-snap、键盘导航。参考模板见 ideo-presentation-*.html。

### 2. 分段脚本

每张幻灯片写一段解说词 txt，中文，每段 120-180 字。

### 3. 逐段生成 MP3 + 测时

`powershell
edge-tts --voice zh-CN-YunxiNeural --file seg.txt --write-media seg.mp3
ffprobe -v quiet -show_entries format=duration -of csv=p=0 seg.mp3
`

推荐男声 zh-CN-YunxiNeural（沉稳武侠风），女声 zh-CN-XiaoxiaoNeural。

### 4. 拼接音频

`powershell
ffmpeg -f concat -safe 0 -i audio_concat.txt -c copy podcast.mp3
`

### 5. 截图 + 合成视频

`powershell
# Playwright 截图每页 1920x1080
# ffmpeg 合成：-c:v libx264 -pix_fmt yuv420p -r 30
`

关键原则：**永远用 ffprobe 实测时长，不要估算**。音画对齐误差应 <2%。

## 依赖

`powershell
pip install edge-tts
# ffmpeg（系统安装）
# Playwright MCP（Codex 内置）
`

## Git Rules

### 编码前检查（CRITICAL）

每次编码前：
1. 显示当前分支
2. 无论在哪个分支——必须询问用户是否创建新分支，是否使用 worktree
3. **禁止**自动执行任何修改性操作

**正确流程**：显示分支 → 等待用户指示 → 用户说"继续" → 才能开始编码

### 合并前确认（CRITICAL）

执行 git merge 前必须获得用户明确确认。

### 合并后清理（CRITICAL）

合并到 main/master 后必须：停止测试服务 → 确认端口无占用 → 清理 worktree 和分支

### 提交策略（CRITICAL）

- **禁止**任何形式的自动 commit
- 每次 commit **必须**获得用户明确同意
- 无效/调试代码禁止提交
- 小步提交：每次只包含一个逻辑单元的改动

### 提交前检查

1. git status — 确认要提交的文件
2. git diff --staged — 确认改动内容
3. 只提交相关的文件，不混入无关改动

### 使用 worktree 注意事项（CRITICAL）

创建 worktree 后必须询问用户：使用原目录环境还是新环境。创建 worktree 后绝不能在 main 分支做任何修改。

## Code Principles

**SOLID**：SRP、OCP、LSP、ISP、DIP

**通用**：KISS、YAGNI、DRY、Explicit over Implicit

## 用户意图一致性检查（CRITICAL）

用户选择 A，代码必须用 A，不得擅自替换为 B。禁止任何"强制覆盖"用户选择的逻辑。

## 代码 · 测试 · 文档同步

新增或修改功能后，文档和测试务必要同步更新。
