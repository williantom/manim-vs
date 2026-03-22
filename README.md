<p align="center">
    <a href="https://github.com/3b1b/manim">
        <img src="https://raw.githubusercontent.com/3b1b/manim/master/logo/cropped.png">
    </a>
</p>

[![pypi version](https://img.shields.io/pypi/v/manimgl?logo=pypi)](https://pypi.org/project/manimgl/)
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat)](http://choosealicense.com/licenses/mit/)
[![Manim Subreddit](https://img.shields.io/reddit/subreddit-subscribers/manim.svg?color=ff4301&label=reddit&logo=reddit)](https://www.reddit.com/r/manim/)
[![Manim Discord](https://img.shields.io/discord/581738731934056449.svg?label=discord&logo=discord)](https://discord.com/invite/bYCyhM9Kz2)
[![docs](https://github.com/3b1b/manim/workflows/docs/badge.svg)](https://3b1b.github.io/manim/)

# ManimGL Fork Overview / 项目概览

Manim is an engine for precise programmatic animations, designed for creating explanatory math videos.

This workspace is based on the ManimGL / `manimlib` style codebase rather than the community edition. The code style in this fork follows the existing repository conventions, including `from manimlib import *` in scene files and ManimGL animation APIs such as `ShowCreation`.

本工作区基于 ManimGL / `manimlib` 风格仓库，而不是 community 版。此 fork 延续当前仓库习惯，包括在场景文件中使用 `from manimlib import *`，以及优先使用 ManimGL 体系的动画 API，例如 `ShowCreation`。

## Technical Stack / 技术栈

### Core stack / 核心栈
- Python 3.7+
- ManimGL / `manimlib`
- OpenGL window rendering via `moderngl_window` and `pyglet`
- FFmpeg for video output
- Optional LaTeX support for formula rendering

### Runtime architecture / 运行架构
- `manimlib/config.py`: CLI parsing and runtime configuration
- `manimlib/scene/scene.py`: scene lifecycle, animation playback, preview behavior
- `manimlib/window.py`: window event forwarding and keyboard input
- `manimlib/scene/scene_file_writer.py`: image/movie output and preview image saving

### Preview implementation summary / 预览实现摘要
- `--preview-at`: captures a single frame at a target scene time
- `--preview-open`: opens the captured single image after saving
- `--preview-range start,end`: opens a window, plays the selected range, then stops on the end frame
- After range playback finishes, press `r` to replay the selected range again
- `s` saves the currently displayed frame into `videos/previews/`

- `--preview-at`：在指定场景时间抓取单帧图片
- `--preview-open`：抓图后直接打开该单张图片
- `--preview-range start,end`：打开窗口，仅播放指定时间区间，并停在区间末帧
- 区间播放结束后，可按 `r` 重播该区间
- `s` 可将当前显示帧保存到 `videos/previews/`

## Installation / 安装
> [!Warning]
> These instructions are for ManimGL only.
>
> 以下安装说明仅适用于 ManimGL。

Manim runs on Python 3.7 or higher.

System requirements:
- [FFmpeg](https://ffmpeg.org/)
- [OpenGL](https://www.opengl.org/)
- [LaTeX](https://www.latex-project.org) (optional)
- [Pango](https://pango.org) on Linux

Manim 运行需要 Python 3.7 及以上版本。

系统依赖：
- [FFmpeg](https://ffmpeg.org/)
- [OpenGL](https://www.opengl.org/)
- [LaTeX](https://www.latex-project.org/)（可选）
- Linux 下还需要 [Pango](https://pango.org/)

### Install from source / 从源码安装

```sh
pip install -e .
manimgl example_scenes.py OpeningManimExample
```

### Windows

```sh
git clone https://github.com/3b1b/manim.git
cd manim
pip install -e .
manimgl example_scenes.py OpeningManimExample
```

## Using Manim / 基本使用

```sh
manimgl example_scenes.py OpeningManimExample
```

Useful flags / 常用参数：
- `-w`: write video / 输出视频
- `-o`: open output after render / 渲染后打开输出
- `-s`: skip animations and save last frame / 跳过动画并保存最后一帧
- `-n <number>`: start from a given animation index / 从指定动画编号开始
- `-f`: fullscreen window / 全屏窗口

## Preview Workflow / 预览工作流

This fork keeps preview tools simple and stable.

这个 fork 当前把预览功能收敛到“简单、稳定、可复看”。

### Single-time preview / 单时间点预览

Save one PNG near a chosen scene time:

```sh
manimgl example_scenes.py OpeningManimExample --preview-at 3.5
```

Optional:
- `--preview-open`: open the saved image immediately

可选参数：
- `--preview-open`：保存后立刻打开图片

### Range preview playback / 区间预览播放

Play a selected scene-time range using cached preview frames:

```sh
manimgl example_scenes.py OpeningManimExample --preview-range 2,5
```

Behavior:
- The scene runs forward normally once
- Frames inside the selected time range are captured on a fixed time grid
- After construction, preview playback uses only those cached frames
- `r` replays the cached range
- `;` toggles loop replay
- `s` saves the currently shown cached frame
- If the selected range is too short or contains no captured frame, nothing is replayed

行为说明：
- 场景先按正常顺序运行一遍
- 只在选定时间区间内，按固定时间网格抓取预览帧
- 构建结束后，预览播放只使用这些缓存帧
- `r` 可重播该缓存区间
- `;` 可切换循环重播
- `s` 可保存当前缓存帧
- 若时间段太短或未抓到帧，则不会执行回放

### Range preview controls / 区间预览键位
- `r`: replay the selected range / 重播当前区间
- `s`: save current frame / 保存当前帧
- `p`: show or hide overlay / 显示或隐藏叠层信息
- `;`: toggle loop replay / 开关循环重播
- `esc`: quit preview / 退出预览

## Notes / 说明

- This preview path is intentionally simpler than nonlinear scrubbing.
- It is designed for checking a chosen segment quickly and replaying it reliably.
- `--preview-at` still behaves as a single-frame capture feature.

- 当前预览方案刻意避免复杂的非线性前进/后退控制。
- 目标是快速检查某个时间段，并稳定重播。
- `--preview-at` 仍然保持单帧抓图语义。

## Documentation / 文档
Documentation is in progress at [3b1b.github.io/manim](https://3b1b.github.io/manim/).

文档站点可参考：[3b1b.github.io/manim](https://3b1b.github.io/manim/)。

## License / 许可证
This project falls under the MIT license.

本项目使用 MIT 许可证。
