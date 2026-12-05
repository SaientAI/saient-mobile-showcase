<div align="center">

# Saient Mobile

### Your phone. Your AI. No cloud inference required.

**Offline AI chat · On-device SDXL-Lightning images · Local video editing · Experimental Android AI video research**

[![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=uk.co.saient.app)
[![Local-first](https://img.shields.io/badge/Inference-On--Device-2563eb)](https://saient.co.uk/mobile)
[![Google Play](https://img.shields.io/badge/App-Google%20Play-111827?logo=googleplay)](https://play.google.com/store/apps/details?id=uk.co.saient.app)

**[See Saient on Google Play](https://play.google.com/store/apps/details?id=uk.co.saient.app)**

[Official Android page](https://saient.co.uk/mobile) · [Mobile privacy policy](https://saient.co.uk/mobile-privacy)

</div>

---

## AI on your Android phone

Saient Mobile is a local-first Android AI app. Download supported models, then run chat and image generation on your own phone rather than sending prompts to a cloud inference service. It also includes a local video maker for editing your existing media.

| Feature | Current Google Play release |
| --- | --- |
| **Offline AI chat** | Run supported local GGUF language models |
| **On-device AI image generation** | Create images with SDXL-Lightning presets on supported Vulkan-capable devices |
| **Offline video maker** | Combine existing music, images, clips or animated visuals and export MP4 |
| **Wan text-to-video / image-to-video generation** | **Experimental development; not included in the current Play release** |

## On-device AI video generation: development

Saient is actively experimenting with **local Wan AI video generation on Android**, including short clips and mobile GPU optimisation on Samsung Galaxy hardware. The goal is to generate AI video directly on a phone without a cloud rendering service.

**Important:** The video maker in the current Play release edits existing media; it does **not** generate new AI motion from a text prompt or still image. The Wan video-generation work is experimental. Device support, resolution, rendering times and public availability are not yet guaranteed.

We intend to add verified Android screen recordings, sample clips, device specifications and measured results as development builds are validated.

## Why local-first?

- **Your device does the inference.** Supported chat and image models run locally after download.
- **No account or API key required** for the current mobile app.
- **Keep control of your output.** Save and share generated content when you choose.
- **Optional connectivity.** Model catalogues and downloads, requested web lookups, opened links and optional safety reports use the network. See the [mobile privacy policy](https://saient.co.uk/mobile-privacy) for details.

## Requirements

Saient Mobile is built for supported **ARM64 Android** devices. Image generation needs a compatible **Vulkan GPU**, available memory and storage for the model you select. Performance differs between phones and model presets. The experimental Wan video pipeline may require substantially more resources than the currently released features.

For current functionality and supported downloads, consult the [official Saient Mobile page](https://saient.co.uk/mobile).

## Download and learn more

- **[Saient Mobile on Google Play](https://play.google.com/store/apps/details?id=uk.co.saient.app)**
- [Saient Mobile product page](https://saient.co.uk/mobile)
- [Saient privacy policy](https://saient.co.uk/mobile-privacy)
- [Saient website](https://saient.co.uk)

## About this repository

This public repository is **a product showcase and download landing page only**. It does **not** publish the Saient Mobile application source code, signing keys, build configuration, private assets or model weights.

For authoritative release status, use [saient.co.uk/mobile](https://saient.co.uk/mobile) and the Google Play listing.

---

<div align="center">

**AI that runs where you do.**

</div>
