# Preview Workflow Notes / 预览工作流说明

## English

### Project stack
- Language: Python
- Engine: ManimGL / `manimlib`
- Window/input: `pyglet` + `moderngl_window`
- Rendering: OpenGL
- Media output: FFmpeg
- Optional formula stack: LaTeX

### Current preview design
This fork now uses a simplified preview model:

1. `--preview-at`
   - Captures a single frame at a chosen scene time
   - Can open the saved image with `--preview-open`

2. `--preview-range start,end`
   - Runs the scene forward normally once
   - Captures frames only inside the selected time segment on a fixed time grid
   - After construction, replay uses only the cached range frames
   - Supports replaying the cached segment with `r`
   - Supports saving the current cached frame with `s`

### Why the design was simplified
Interactive nonlinear forward/backward scrubbing inside arbitrary ManimGL scenes is difficult to make reliable because scene state is affected by:
- updater-driven motion
- animation cleanup behavior
- object identity changes across animation phases
- VMobject creation animations that cache submobject identity internally

To keep preview behavior stable, this fork removes interactive seek-style range navigation and keeps a replay-oriented workflow instead.

### Current controls
- `r`: replay current preview range
- `s`: save current frame to `videos/previews/`
- `p`: show/hide overlay
- `;`: toggle loop replay
- `esc`: quit

## 中文

### 项目技术栈
- 语言：Python
- 动画引擎：ManimGL / `manimlib`
- 窗口与输入：`pyglet` + `moderngl_window`
- 渲染：OpenGL
- 媒体输出：FFmpeg
- 公式支持：LaTeX（可选）

### 当前预览设计
当前 fork 将预览方案简化为以下两类：

1. `--preview-at`
   - 在指定场景时间抓取单帧
   - 可配合 `--preview-open` 直接打开图片

2. `--preview-range start,end`
   - 场景先正常顺序运行一遍
   - 只在指定时间区间内按固定时间网格抓帧
   - 构建完成后，只回放这段缓存帧
   - 可通过 `r` 重播同一区间缓存
   - 可通过 `s` 保存当前缓存帧

### 为什么改成简化方案
在 ManimGL 场景里做任意时间段的稳定前进 / 后退交互并不容易，主要因为场景状态会受到以下因素影响：
- updater 持续驱动的状态变化
- 动画结束时的清理逻辑
- 动画不同阶段对象 identity 变化
- 某些 VMobject 创建动画内部依赖子对象 identity 缓存

为了优先保证稳定性，这个 fork 移除了区间交互式 seek 前进 / 后退，改成“播放指定区间 + 重播”的工作流。

### 当前键位
- `r`：重播当前区间
- `s`：保存当前帧到 `videos/previews/`
- `p`：显示/隐藏 overlay
- `;`：切换循环重播
- `esc`：退出
