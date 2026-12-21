# Saient · Offline AI image and video generator for Android

**Saient 0.2.1 is on Google Play.** In one run, Saient turned a text prompt into a short video in **27 seconds**. The new Wan 2.2 5B engine uses the phone’s neural processing unit (NPU) on supported Android devices. Chat, images and video work offline after model setup.

**[Get Saient on Google Play](https://play.google.com/store/apps/details?id=uk.co.saient.app)** · [Check your phone](https://saient.co.uk/mobile#requirements) · [Android benchmarks](https://saient.co.uk/android-ai-benchmarks)

## Try text-to-video

Install Wan 5B in **Models**, open **Video** and describe your shot. Leave the start and end images empty. Tap **Generate video**, check that **Source** says **Text** and tap **Generate**.

The [27-second result](https://saient.co.uk/android-ai-benchmarks#text-to-video) covers generation for one clip. The phone checks every frame before you can save it. Clip length, resolution and cooling affect how long you wait. A start or end image uses the CPU, and Saient can fall back to the CPU if the NPU is unavailable.

[Copy a sample prompt](https://saient.co.uk/mobile#text-to-video) · [Read the release notes](https://saient.co.uk/changelog#android-021)

## Earlier image-to-video test · Saient 0.2.0

[![The opening image of a white origami sailboat at dusk, made on a Galaxy S26 Ultra](https://saient.co.uk/assets/saient-020/boat.webp)](https://saient.co.uk/android-ai-benchmarks#motion)

On a Galaxy S26 Ultra, SDXL-Lightning drew this still in **31.85 seconds**. Wan 2.2 TI2V 5B took **8 minutes 56 seconds** to turn it into 33 frames. The sail changed shape. We brushed the water and applied a **14.6-second edit** to the existing clip. That kept the sail steadier and softened the ripples.

[Compare the clips frame by frame](https://saient.co.uk/android-ai-benchmarks#motion) · [Repeat both prompts](https://saient.co.uk/android-ai-benchmarks#recipe) · [Watch the separate 720p render](https://saient.co.uk/wan-5b-on-android)

These are individual Saient 0.2.0 Android test runs from 14 December 2026. The [nine timings, settings and file hashes](https://saient.co.uk/assets/saient-020/android-runs.csv) and [33 frame measurements](https://saient.co.uk/assets/saient-020/motion-frames.csv) are available as CSV files. Video needs arm64 Snapdragon SM8850 and at least 10 GiB of RAM.

## What runs offline?

- **Chat and Agent** can draft a scene, a photo edit or a shot. Review the plan before generating.
- **Image** can compare prompts at a shared seed, redraw a selection or recolour part of a picture. Open the Lantern example to try Recolour before downloading an image model.
- **Video** can generate new motion from text or a still using Wan 2.2 TI2V 5B on supported phones. Brush over the area that should move, continue a shot from its final frame or join compatible clips.
- **Build** lets you preview a small local web project and undo style changes.

Local generation needs no Saient account, API key or paid cloud credits. Catalogue checks, model downloads, requested web searches, external links and sending a report use the network.

## What does a phone render look like?

We made these silent clips in Android 0.2.0 test builds on a Samsung Galaxy S26 Ultra (SM-S948B). Each link opens the original MP4. The times cover individual runs up to preview, including any cooling pauses. They vary with the phone, scene and settings.

| Example | Output at 16 fps | Time to preview |
| --- | --- | ---: |
| [Kingfisher](https://saient.co.uk/assets/saient-020/kingfisher.mp4) | 624 × 352 · 81 frames | 17 min 43 s |
| [Paper sailboat](https://saient.co.uk/assets/saient-020/boat.mp4) | 624 × 352 · 33 frames | 8 min 56 s |
| [Paper sailboat in HD](https://saient.co.uk/assets/saient-020/boat-hd.mp4) | 1280 × 720 · 33 frames | 44 min 22 s |

The bird opens its wings but stays close to the branch. [Get the kingfisher prompt, seed and opening frame](https://saient.co.uk/mobile#wan-research). In the boat clip, the sail flexes with the water. [Compare the original with a motion edit](https://saient.co.uk/wan-5b-on-android) to see what the brush changes.

### One prompt, four outputs

> A red ceramic mug on the left and a blue ceramic teapot on the right, both on a wooden table, a plain green wall behind them, sunlight from the left.

| Lightning Fast | Lightning Quality | Lightning Ultra | FLUX.2 Klein 4B |
| --- | --- | --- | --- |
| ![Two cups stacked together](https://saient.co.uk/assets/saient-020/table-fast.webp) | ![Striped mug against red and green](https://saient.co.uk/assets/saient-020/table-quality.webp) | ![Striped mug with fabric behind it](https://saient.co.uk/assets/saient-020/table-ultra.webp) | ![Red mug to the left of a blue teapot](https://saient.co.uk/assets/saient-020/table-klein.webp) |
| 12.52 s | 17.05 s | 24.10 s | 74.79 s |

These are compressed previews of one run per setting in Android 0.2.0 test builds on 14 December 2026. Each native request used seed 1210 and a 512 × 512 canvas; image timings include native generation and review. They are examples, not averages or a comparison against another app. [See the settings](https://saient.co.uk/android-image-generator).

## Check before downloading

The app is free for ages 16 and over. Check Google Play for app compatibility, then open **Models** to see which models fit your phone. Allow extra space for setup and your creations.

| Tool | Requirements |
| --- | --- |
| Chat | A local language model that fits available memory |
| SDXL-Lightning | Compatible graphics and sufficient free memory |
| FLUX.2 Klein 4B | Galaxy SM-S948B with a successful graphics check · about 5.3 GB |
| Wan 2.2 5B | Arm64 Snapdragon SM8850 with at least 10 GiB system RAM · about 13.7 GB transferred and 6.5 GB stored |

Use an unmetered connection for Wan and Klein setup. Longer clips and image-to-video jobs can take minutes and use significant battery power. Local checks may block requests or results. Use Report in the app to flag a problem.

## Compare apps and share a device result

Choosing a local Android AI app? Read [Saient vs Local Dream](SAIENT-VS-LOCAL-DREAM.md) for a sourced comparison of workflows, hardware and the evidence available for each app.

To repeat an image example, use the [benchmark guide](BENCHMARKS.md). It separates first-run setup from repeated generation and records unsuccessful runs as well as successful ones. The [published example data](benchmarks/published-examples.json) preserves the original single-run results and marks fields that were not recorded.

If you choose to share your own test, [open a device report](https://github.com/SaientAI/saient-mobile-showcase/issues/new?template=benchmark-report.yml). State your connection to Saient, if any. A useful report can include a slow run, an unsupported device or a failure; favourable feedback is not required. Share only material you are comfortable making public.

## Release and links

**Saient: Offline AI & Video** · Android 0.2.1 (105) · 21 December 2026 · `uk.co.saient.app`

[Google Play](https://play.google.com/store/apps/details?id=uk.co.saient.app) · [Release notes](https://saient.co.uk/changelog#android-021) · [Screenshots and media](https://saient.co.uk/mobile#press) · [Help](https://saient.co.uk/help#android) · [Privacy](https://saient.co.uk/mobile-privacy) · [Terms](https://saient.co.uk/terms)

This repository is the public product showcase. The [earlier Wan 2.1 Android experiment](https://github.com/SaientAI/saient) documents the previous implementation. The current app is distributed through Google Play.

