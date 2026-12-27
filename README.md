# Free 35mm Film LUTs (.cube, 65³) — iLut Cam Starter Pack

> **2 Studio-Grade 65×65×65 `.cube` 3D LUTs** for **DaVinci Resolve, CapCut / 剪映, Final Cut Pro, Premiere Pro**, and **iPhone Live Viewfinder (`iLut Cam`)** — 100% free, zero sign-up, zero tracking.
>
> **2 款工业级 65³ 电影胶片 `.cube` 3D LUT 免费开源体验包**：直接用于达芬奇、剪映、Final Cut Pro、Premiere Pro，也可直接导入 **iPhone「iLut相机 / iLut Cam」** 实现所见即所得的实时取景直出。

[![Platform](https://img.shields.io/badge/Format-65%C2%B3%20.cube%203D%20LUT-111111)](./luts)
[![NLE](https://img.shields.io/badge/Works%20With-DaVinci%20Resolve%20%7C%20CapCut%20%7C%20FCP%20%7C%20Premiere-2b5c8f)](#quick-start--%E5%BF%AB%E9%80%9F%E5%AF%BC%E5%85%A5%E6%95%99%E7%A8%8B)
[![iOS App](https://img.shields.io/badge/iPhone%20Live%20LUT%20Camera-iLut%20Cam-d9532f)](https://apps.apple.com/app/apple-store/id6840242159?pt=129029796&ct=github&mt=8)

---

## Real Unedited iPhone Samples / 真机直出无修实拍样张

All photos below were captured straight out of iPhone using **iLut Cam** (live 65³ `.cube` Metal rendering, zero post-editing):

| `M-Street (Metro 34)` — Included Free | `S-Mono` — Included Free | `N-Neon (Neon 32)` — Full 29-LUT Pack Preview |
| :---: | :---: | :---: |
| ![M-Street Metro 34 sample](./samples/20261214-153408-137_34-metro.JPG) | ![S-Mono sample](./samples/20261209-110140-158_22-smono.JPG) | ![N-Neon Neon 32 sample](./samples/20261210-183008-210_32-neonp.JPG) |
| Deep teal shadows, neutral highlights, vivid amber accents | Neutral silver-gelatin monochrome with lifted shadow detail | Nocturnal cyan shadows & protected warm highlights *(Pro Pack)* |

---

## What's Inside / 仓库包含内容

```text
├── luts/
│   ├── 34_M-Street_Metro34.cube   # 65³ Color Street Cinema LUT (sRGB / Rec.709)
│   └── 22_S-Mono.cube             # 65³ Neutral Fine-Art Monochrome LUT (sRGB / Rec.709)
├── samples/
│   ├── 20261214-153408-137_34-metro.JPG
│   ├── 20261209-110140-158_22-smono.JPG
│   └── 20261210-183008-210_32-neonp.JPG
├── LICENSE
└── README.md
```

- **Precision**: Full `LUT_3D_SIZE 65` (`274,625` RGB lattice points) — avoids the banding and posterization common in cheap 17³ or 33³ web LUTs.
- **Color Space**: Standard display `sRGB / Rec.709` (`DOMAIN_MIN 0.0`, `DOMAIN_MAX 1.0`). If grading Log footage, apply your Log-to-Rec.709 CST node before the LUT.

---

## Quick Start / 快速导入教程

| Software / 软件 | How to Load `.cube` / 导入步骤 |
| :--- | :--- |
| **DaVinci Resolve** | `Project Settings` → `Color Management` → `Open LUT Folder` → copy `.cube` files → `Update Lists` → apply on a Color node after Rec.709 CST. |
| **CapCut / 剪映** | `Adjustment / 调节` → `LUT` → `Import / 导入` → select `.cube` → place above clip & tune Strength (`60–100%`). |
| **Final Cut Pro** | `Effects` → `Color` → `Custom LUT` → choose `.cube` in Video Inspector (Rec.709). |
| **Premiere Pro** | `Lumetri Color` → `Creative` → `Look` → `Browse...` → select `.cube` (adjust Exposure/WB in Basic Correction first). |
| **iPhone Live Camera (`iLut Cam`)** | Save `.cube` to iPhone Files → open **[iLut Cam](https://apps.apple.com/app/apple-store/id6840242159?pt=129029796&ct=github&mt=8)** → Preset Tray → Import `.cube` → shoot photos & 4K video live through hardware Metal 3D LUT rendering. |

---

## Shoot Live on iPhone with Hardware 65³ LUTs / 在 iPhone 取景器里实时拍摄

Post-processing is great, but seeing the final film palette **before** you press the shutter changes how you compose light and shadow.

**[iLut Cam / iLut相机](https://apps.apple.com/app/apple-store/id6840242159?pt=129029796&ct=github&mt=8)** is an independent, zero-subscription iPhone film camera built around a native Metal 3D LUT engine:

- **25 Photo Film Stocks + 4 Cinema Video Presets** — all 65³ `.cube` LUTs with optical bloom, warm halation, and luminance-masked organic grain.
- **4K 10-bit Apple Log Live Grading** — single-pass Metal compute shader with hardware `MTLTextureType.type3D` trilinear lookup (`~0.8 ms` per 4K frame).
- **Custom `.cube` Import** — load your own desktop `.cube` LUTs directly into the live iPhone viewfinder.
- **Free Darkroom Proof Borders & Retro Quartz Date Stamp** — try all presets free with unlimited white/black darkroom proof-border exports; one-time lifetime Pro unlock (`$9.99` / `¥58`, Family Sharing supported, **no subscription, no tracking SDK**).

- **Download on App Store**: https://apps.apple.com/app/apple-store/id6840242159?pt=129029796&ct=github&mt=8
- **Official Website & Full 29-LUT Pro Pack**: https://ilutcam.com/?ref=github

---

## Upgrade to the Complete 29-LUT Desktop Pro Pack / 完整 29 款桌面专业版

Need the entire library (all **25 Photo Film LUTs** including `N-Neon / Neon 32`, `35-Street`, `D-Film / Terra 23`, `V-Cine / Dye 58`, `R-Film / Analog 28`, plus **4 Cinema Video LUTs** including native 10-bit `Apple Log` `I-Log`, `Super 8`, `N-Cine`, and `HK-87`) with full commercial grading rights?

- Explore all 29 looks & desktop pack info: **https://ilutcam.com/?ref=github**
- Chinese Creator Page / 爱发电中文主页（桌面 29 款专业版）：**https://afdian.com/a/ilutcam**
- Get the iPhone app (all 29 looks built in): **https://apps.apple.com/app/apple-store/id6840242159?pt=129029796&ct=github&mt=8**

---

## License / 许可说明

Free for personal & non-commercial photo/video grading (see [`LICENSE`](./LICENSE)). Please do not resell or redistribute the raw `.cube` files. Graded photos and videos are 100% yours to share.

---

<sub>Keywords: free 35mm film lut cube, 65 point 3d lut, davinci resolve film lut, capcut cinema lut, final cut pro film lut, premiere pro cube lut, iphone live lut camera, apple log lut, monochrome film lut.</sub>
