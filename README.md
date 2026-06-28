# 口播画面编排台

口播画面编排台是一个本地 macOS 桌面工具，用来把口播视频后期里最麻烦的部分可视化：转写拆句、智能分段、B-roll / 录屏素材绑定、素材裁切、字幕关键词校对，以及交给 HyperFrames 渲染。

## 公测版下载

当前稳定分享产物：

```text
dist/口播画面编排台-0.1.0-arm64-mac.zip
```

这是未签名公测包。首次打开时，macOS 可能需要右键打开，或到系统安全设置里允许。

## 当前能做什么

- 导入口播粗剪视频并生成项目。
- 自动转写并拆成句子节点。
- 按内容段落整理口播结构。
- 绑定右侧 B-roll、软件录屏、手机录屏或截图素材。
- 在素材库里裁切视频片段。
- 修改字幕、段落卡片文案和关键词。
- 检查缺素材、短素材和绑定覆盖关系。
- 导出 HyperFrames 配置并在本地渲染视频。

## 公测版环境

打开 App 后，项目中心会显示“公测版环境”卡。它会检查：

- `ffmpeg` / `ffprobe`：素材裁切和视频信息读取。
- `python3`：生成 HyperFrames 工程。
- `npx` / HyperFrames：本地转写和渲染流程。

如果某项缺失，界面会说明哪些能力受影响。

## 数据目录

公测版会把每个用户的数据写到自己的 App Support 目录，不依赖开发者电脑上的源码路径。

```text
~/Library/Application Support/口播画面编排台/koubo-workflow-ui
```

项目、素材库、草稿、录屏和渲染任务都在这个目录下。

## 版权与署名

Design & Development: Koubo Workflow UI Project

Copyright (c) 2026 Koubo Workflow UI Project. All rights reserved.

This public beta is not open source unless a separate written license says otherwise. See `LICENSE`.

Third-party software, product names, trademarks, and tools remain the property of their respective owners. See `THIRD_PARTY_NOTICES.md`.

## 发布说明

GitHub Release 文案可直接使用：

```text
RELEASE_NOTES_v0.1.0-beta.md
```
