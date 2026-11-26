# Awesome-Extended-Reality-XR-Openxr-Development

<p align="center">
  <img src="./assets/banner.svg" alt="Top Extended Reality (XR) & OpenXR Development" width="100%" />
</p>

<p align="center">
  <a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a>
  <a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
  <a href="https://github.com"><img src="https://shields.io" alt="GitHub stars" /></a>
  <a href="https://github.com"><img src="https://shields.io" alt="GitHub forks" /></a>
  <a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>
</p>

# 🥽 Top Extended Reality (XR) & OpenXR Development

**Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects**  
*Focused on OpenXR Runtimes, Spatial Computing Engines, WebXR Frameworks, PCVR Streaming, Hand/Eye Tracking & Gaussian Splatting XR*  
**Last updated: November 2026**

This repository tracks notable **SaaS/Commercial platforms** and **open-source projects** for **Extended Reality (XR) & OpenXR Development**. These tools power Khronos OpenXR runtimes, cross-platform VR/AR/MR spatial applications, browser-native WebXR experiences, open-source PCVR streaming (`ALVR`, `WiVRn`), 6-DoF inside-out SLAM tracking (`Monado`, `ORB-SLAM3`), and real-time 3D Gaussian Splatting XR renderers for spatial computing engineers, XR developers, and 3D graphics researchers.

**Examples** include Apple visionOS Cloud (Xcode Cloud), Meta Quest Developer Hub, Sony Spatial Reality (PlayStation / ELF-SR SDK), Qualcomm Snapdragon Spaces, Unity XR Cloud, Unreal OpenXR (Epic Games), Pico Developer Cloud (ByteDance), HTC VIVE Cloud (VIVERSE), Magic Leap Developer Cloud, and WebXR Device Cloud (W3C / Immersive Web) (the category leaders).

**🚀 Open-source emphasis**: This section is heavily expanded with every major active project for Khronos OpenXR SDKs and open runtimes (`OpenXR-SDK`, `Monado`, `OpenComposite`), open-source 3D spatial engines (`Godot XR`, `Lovr`, `StereoKit`), WebXR frameworks (`A-Frame`, `Three.js`, `Babylon.js`, `Wonderland`), and low-latency wireless VR streaming (`ALVR`, `WiVRn`, `SoMarkAI/OXR`) — ideal for XR developers building portable, hardware-agnostic spatial software without proprietary store lock-in.

🤝 Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted & Commercial Platforms](#️-saashosted--commercial-platforms)
- [💻 Open-Source GitHub Projects](#-open-source-github-projects)
- [🛠️ How to Contribute](#️-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [💖 Support & Thank You](#-support--thank-you)

## 📊 Sector Overview & Market Dynamics

The global Extended Reality (VR/AR/MR) & Spatial Computing market is valued at approximately **$42B–$52B+ in 2026**, expanding at a ~24%–30% CAGR driven by lightweight passthrough MR headsets, enterprise spatial twins, and AI-assisted 3D world generation. The consumer headset hardware and app-store layer exhibits **strong winner-take-most consolidation** around Meta Quest, Apple visionOS, and Android XR (Google/Samsung/Qualcomm), whereas the cross-platform runtime and developer tooling layer has **standardized around Khronos OpenXR and thriving open-source engines** (`Monado`, `Godot XR`, `StereoKit`, `A-Frame`, `ALVR`).

## ☁️ SaaS/Hosted & Commercial Platforms

*Sorted descending by company valuation / annual revenue scale.*

| Platform | Description | Company Scale (Valuation / Revenue) | Starting Paid Tier | Free Tier / Trial Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Apple visionOS Cloud (Xcode Cloud)](https://apple.com)** | Spatial computing SDK, RealityKit framework, and cloud CI/CD build pipeline for Apple Vision Pro immersive apps and spatial widgets. | **Part of Apple Inc.** (~$390B+ annual revenue; ~$3T+ market cap) | **$99 / year** Apple Developer Program membership (includes 25 Xcode Cloud compute hrs/mo) | **Forever Free Local Simulator** (Unlimited visionOS Simulator builds, Reality Composer Pro, and local device testing without paid account) |
| **[Meta Quest Developer Hub (MQDH)](https://meta.com)** | Official cloud and desktop developer suite for Meta Horizon OS / OpenXR profiling, mixed-reality casting, OVR Metrics, and App Lab distribution. | **Part of Meta Platforms** (~$160B+ annual revenue; ~$1.5T+ market cap) | **$0 / Free Developer Platform** (30% standard Horizon Store revenue share on commercial app sales) | **100% Free Forever** (Unlimited MQDH profiling, Horizon OS OpenXR SDKs, cloud testing, and release channels at zero fee) |
| **[Sony Spatial Reality (ELF-SR / PlayStation VR2)](https://sony.net)** | Glasses-free light-field 3D Spatial Reality Display SDK (OpenXR/Unity/Unreal) and PlayStation VR2 PC/console development ecosystem. | **Part of Sony Group Corp.** (~$88B+ annual revenue; ~$110B+ market cap) | **$0 / Free SDK Download** (Requires Spatial Reality Display hardware ~$2,500–$5,000 or PS5/PCVR kit) | **100% Free Forever** (Unlimited Spatial Reality Display SDK, eye-tracking runtime, and OpenXR plugin usage) |
| **[Qualcomm Snapdragon Spaces](https://qualcomm.com)** | Cross-device OpenXR spatial computing SDK and cloud developer portal enabling AR/MR hand tracking, plane detection, and spatial anchors on Snapdragon XR. | **Part of Qualcomm Inc.** (~$39B+ annual revenue; ~$180B+ market cap) | **$0 / Free SDK & Runtime** (Commercial OEM licensing bundled at hardware chipset level) | **100% Free Forever** (Unlimited Snapdragon Spaces OpenXR SDK access, Dual Render Fusion, and cloud developer portal) |
| **[Unity XR Cloud (Unity Industry / Cloud Build)](https://unity.com)** | Industry-dominant real-time 3D and OpenXR development engine with Unity Cloud Build, PolySpatial for visionOS, and multiplayer relay hosting. | **~$1.8B+ Annual Revenue** (~$8B–$10B public market cap) | **$2,040 / seat / year** ($185/mo) for Unity Pro (required once revenue/funding exceeds $200k/yr) | **Forever Free Unity Personal** (100% free full OpenXR, AR Foundation, and XR Interaction Toolkit for creators/studios under **$200k annual revenue**) |
| **[Unreal OpenXR (Epic Games)](https://unrealengine.com)** | Photorealistic Nanite/Lumen 3D engine with native Khronos OpenXR support for high-fidelity PCVR, standalone Quest/Android XR, and virtual production. | **~$22.5B+ Valuation** (~$6B+ annual revenue; backed by Tencent/Sony/Disney) | **5% gross royalty** only after a commercial product exceeds **$1,000,000** lifetime gross revenue ($1,850/seat/yr for non-game enterprise) | **100% Free Forever** (Full source access, native OpenXR plugins, and unlimited commercial/indie shipping up to **$1M lifetime revenue**) |
| **[Pico Developer Cloud (ByteDance)](https://picoxr.com)** | Enterprise and consumer OpenXR SDK, cloud device management, and developer portal for PICO 4 Ultra and enterprise XR headsets. | **Part of ByteDance** (~$300B+ parent valuation; ~$140B+ parent revenue) | **$0 / Free Developer SDK** (30% store revenue share on paid PICO Store titles; enterprise MDM quotes) | **100% Free Forever** (Unlimited PICO OpenXR SDK, body/hand tracking APIs, and developer portal distribution) |
| **[HTC VIVE Cloud (VIVERSE / VIVEPORT)](https://vive.com)** | OpenXR developer suite, VIVERSE spatial world hosting, and VIVE Business+ cloud device management for VIVE XR Elite and Focus headsets. | **~$150M–$200M Annual Revenue** (~$1.2B public market cap on TWSE) | **$0 / Free VIVE OpenXR SDK** (VIVE Business+ MDM starts around ~$10–$15/headset/mo) | **Forever Free VIVE Wave / OpenXR SDK** (Unlimited SDK access, facial/eye tracker APIs, and basic VIVERSE world hosting) |
| **[Magic Leap Developer Cloud](https://magicleap.cloud)** | Enterprise augmented reality OS, OpenXR SDK, and cloud developer portal for Magic Leap 2 spatial computing and segmented dimming optics. | **~$500M–$1B+ Enterprise Scale** (Majority owned by Saudi PIF; $3.5B+ historical funding) | **$0 / Free Developer SDK** (Requires Magic Leap 2 hardware ~$3,299+) | **100% Free Forever** (Unlimited Magic Leap 2 OpenXR SDK, Unity/Unreal packages, and cloud developer tools) |
| **[WebXR Device Cloud (W3C / Immersive Web)](https://immersiveweb.dev)** | Open W3C browser standard and cloud-hosted WebXR emulator/device ecosystem bringing zero-install VR/AR directly to Chrome, Safari, and Quest Browser. | **W3C Open Standard** (Backed by Google, Meta, Apple, Microsoft, Mozilla) | **$0 / Free Open Web Standard** (Deployable on any static CDN like GitHub Pages/Cloudflare for $0) | **100% Free Forever** (Unlimited browser-native VR/AR sessions, WebXR Emulator extensions, and zero app-store gatekeeping) |

## 💻 Open-Source GitHub Projects

| Project | License / Hosting Cost | Free Tier / Self-Hosted Limit | Description |
| :--- | :--- | :--- | :--- |
