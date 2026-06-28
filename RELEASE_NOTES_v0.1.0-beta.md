# 口播画面编排台 v0.1.0-beta

This is the first public beta package for Koubo Workflow UI / 口播画面编排台.

## Download

Upload this file as a GitHub Release asset:

```text
KouboWorkflowUI-0.1.0-beta-mac-arm64.zip
```

Release page:

```text
https://github.com/linhaixin45-cmyk/koubo-workflow-ui/releases/tag/v0.1.0-beta
```

## System

- macOS on Apple Silicon, arm64.
- This is an unsigned public beta. If macOS blocks first launch, right-click the app and choose Open, or allow it in System Settings.

## What It Does

- Import a talking-head rough cut.
- Transcribe and split speech into editable sentence nodes.
- Group sentences into visual sections.
- Bind B-roll, screen recordings, and cut assets to nodes.
- Edit subtitles, section cards, and keywords.
- Export and render through the local HyperFrames pipeline.

## Public Beta Dependencies

The app includes an environment card on the project center screen. Check it after launch.

- `ffmpeg` and `ffprobe`: video metadata and trimming.
- `python3`: render project generation.
- `npx` and HyperFrames: local render pipeline.

If one of these is missing, the app should explain which feature is affected.

## Copyright And Attribution

Design & Development: Koubo Workflow UI Project

Copyright (c) 2026 Koubo Workflow UI Project. All rights reserved.

This public beta is not open source unless a separate license says otherwise. See `LICENSE` and `THIRD_PARTY_NOTICES.md`.

## Disclaimer

This project is not affiliated with, endorsed by, or sponsored by Apple, GitHub, Electron, FFmpeg, GSAP, HyperFrames, CapCut, Jianying, or any third-party product mentioned in the project.

Users are responsible for ensuring they have rights to any media imported into the app.
