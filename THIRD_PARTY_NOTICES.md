# Third-Party Notices

This file summarizes important third-party software and rights notices for the Koubo Workflow UI public beta.

## Project Attribution

- Product name: Koubo Workflow UI / 口播画面编排台
- Design & Development: Koubo Workflow UI Project
- Copyright: Copyright (c) 2026 Koubo Workflow UI Project. All rights reserved.
- Public beta package: v0.1.0-beta

## Included Or Referenced Software

### Electron

- Purpose: macOS desktop application shell.
- License: MIT.
- Website: https://www.electronjs.org/

### Electron Builder

- Purpose: local macOS packaging.
- License: MIT.
- Website: https://www.electron.build/

### HyperFrames

- Purpose: local render pipeline invoked by the app through `npx hyperframes@0.6.115`.
- Website: https://github.com/heygen-com/hyperframes
- Note: HyperFrames is invoked as a runtime tool. Its license and usage terms are governed by its own package and repository.

### FFmpeg / FFprobe

- Purpose: video metadata reading and local asset trimming.
- Website: https://ffmpeg.org/
- Note: The public beta checks for local FFmpeg availability. FFmpeg licensing depends on the user's installed build and enabled codecs.

### GSAP

- Purpose: animation runtime in generated HyperFrames HTML.
- License: GSAP standard license.
- Website: https://gsap.com/

### npm Dependencies

The desktop build uses npm packages listed in `package-lock.json`. Those packages remain governed by their own licenses. Before a wider public or commercial release, run a dependency license audit and update this notice if additional bundled runtime packages become material to users.

## Trademarks

Apple, macOS, GitHub, Electron, FFmpeg, GSAP, HyperFrames, CapCut, Jianying, and any other third-party product names or logos mentioned in this project are trademarks or registered trademarks of their respective owners. This project is not affiliated with, endorsed by, or sponsored by those owners unless explicitly stated.

## Media And User Content

Users are responsible for the rights to videos, screen recordings, images, audio, captions, fonts, and other media they import into the app. The app does not grant rights to any user-provided or third-party media.

## Design Notes

The app is an original workflow tool for arranging talking-head video visuals. It may reference common editing patterns such as transcript segmentation, B-roll binding, subtitle review, screen-recording overlays, and local render workflows. Do not describe the project as a replica of a specific creator, product, or brand.
