# HumanParticleEffect

This is partcile effect which emit from human body using Human Segementation function in Unity ARFoundation that wraps ARKit3.

![sample](https://raw.github.com/wiki/YoHana19/HumanParticleEffect/images/sample.gif)

I also explain the codes in this blog. (Japanese Only)
- [ARFoundationのHumanDepthTextureをVFXGraphにぶち込む方法](https://qiita.com/yohanashima/items/dd3f1ea20fc783bbcd8c)

## Changes from upstream

This repository is a fork of [YoHana19/HumanParticleEffect](https://github.com/YoHana19/HumanParticleEffect). Relative to upstream `master` at `a10966c`, the fork's five original commits are (the documentation-only commit adding this section is separate):

- `83f0f9b` — **add a debug ui ; add holokit**: embeds the HoloKit XR Plugin (`com.holoi.xr.holokit` 1.0.0) with its XR loader/settings and native iOS library; upgrades the project from Unity 2019.3.4f1 to Unity 2021.2.2f1 and updates URP, AR Foundation, ARKit, Shader Graph, and Visual Effect Graph packages; adds a debug UI button that calls `HumanParticle.debugMode()` to log the names of the current `PositionMap` and `ColorMap` textures.
- `03ba82a` — **update**: renames `Assets/HumanParticle` to `Assets/HumanParticleEffect`, removes the old `HumanParticle_Sample` scene, and updates project settings.
- `cac0f97` — **add after image effect resources**: adds the initial afterimage effect (`AfterImage`, `AfterImagePostEffect`, shader, and `HumanAfterImageEffect` scene) together with a `BaseScene` launcher.
- `1a4b41e` — **update**: renames `BaseScene` to `RootScene` and updates the launcher scene and build settings.
- `03817d6` — **update**: restructures the afterimage work into `Assets/AfterImage` (multi-frame camera-feed and human-stencil buffering, with interval sampling) and adds `Assets/RemainableAfterImage`, where `RemainableAfterImagePostEffect` provides touch-triggered `Intermittent`/`Continuous` modes plus Clear and mode-dropdown controls, with matching shaders and scene.

### Environment recorded in this fork

- Unity 2021.2.2f1 (`ProjectSettings/ProjectVersion.txt`).
- Universal RP 12.1.1, Shader Graph 12.1.1, Visual Effect Graph 12.1.1, and AR Foundation / ARKit XR Plugin 4.2.1 as resolved in `Packages/packages-lock.json`.
- HoloKit XR Plugin 1.0.0, embedded at `Packages/com.holoi.xr.holokit`; its `package.json` targets Unity 2021.2 and lists AR Foundation/ARKit 4.2.1, XR Plug-in Management 4.0.7, and Netcode for GameObjects 1.0.0-pre.3 as dependencies. The package contains an iOS native library, and the manifest includes the local AR Foundation Remote tarball.
- The original upstream environment listed below reflects the upstream project; this fork does not record a separately tested Xcode/iOS device version.

### License status of newly added assets

The root [`LICENSE`](LICENSE) is the upstream MIT license (Copyright (c) 2020 Yo Hanashima). The HoloKit XR Plugin (`Packages/com.holoi.xr.holokit`) and the newly added afterimage-effect assets/shaders, as well as other bundled third-party components, do not have their license terms verified for this fork. Their licenses must be confirmed before redistributing the fork or these assets.

## Enviroment the code tested
- Unity2019.3.4f1
- Universal RP 7.2.1
- AR Foundation preview.3 - 3.1.0
- ARKit XR Plugin preview.4 - 3.1.0
- XR Legacy Input Helpers 2.0.6
- Visual Effect Graph 7.2.1
- Xcode 11.3.1
- iPhone 11 pro (iOS 13.3.1)
