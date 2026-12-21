# Saient vs Local Dream: choosing local AI on Android

**Comparison reviewed on 17 December 2026 · Saient video update added on 21 December 2026**

**Disclosure:** Published by Saient, the developer of one of the apps compared here. This page uses public documentation and Saient’s published examples. It is a developer comparison; we have not completed a controlled speed comparison between the apps.

Saient and Local Dream both bring AI generation onto Android hardware. The useful choice depends on the models you want, your phone and whether you need images alone or a broader creative workflow. Downloading models still requires a connection before you can use them locally. [Saient requirements](https://saient.co.uk/mobile) · [Local Dream guide](https://ld-guide.chino.icu/)

## What each app documents

| Capability | Saient | Local Dream |
|---|---|---|
| Android image generation | SDXL-Lightning and FLUX.2 Klein 4B on supported devices | SD1.5 and SDXL, including custom model import |
| Local chat | Documented | Not described in the documentation reviewed |
| Local video generation | Wan 2.2 TI2V 5B on eligible devices | Not described in the documentation reviewed |
| Acceleration | Quartz uses Vulkan for SDXL-Lightning. Saient 0.2.1 uses the NPU for text-to-video on supported phones. | Snapdragon NPU acceleration, plus CPU/GPU paths |
| Other platforms | Windows and Linux products also available | The reviewed app and repository focus on Android |
| Public implementation information | Product showcase, engine documentation and a public Quartz runtime repository; these do not establish that every component of the shipping app is public | Public source repository; its current LICENSE is CC BY-NC 4.0 |

Sources: [Saient Android](https://saient.co.uk/mobile), [Quartz documentation](https://saient.co.uk/quartz-engine), [Quartz source](https://github.com/SaientAI/saient-quartz), [Saient platforms](https://saient.co.uk/), [Local Dream repository](https://github.com/xororz/local-dream), [Local Dream guide](https://ld-guide.chino.icu/), [Local Dream licence](https://github.com/xororz/local-dream/blob/master/LICENSE).

“Not described” means we did not establish that capability from these sources. It should not be read as proof that a feature is impossible, unavailable in every build or absent from future releases.

## Where Local Dream fits

Local Dream is a dedicated Android image-generation app with substantial native execution support. Its documentation specifies SD1.5 NPU support on Hexagon V68 or newer and SDXL NPU support on Snapdragon 8 Gen 3 or newer. CPU/GPU inference provides another path; model size and available memory still matter. The repository credits Qualcomm QNN, MNN and other native libraries. [Read the implementation overview](https://github.com/xororz/local-dream).

Its public code and model-import documentation make it worth considering if image generation is your priority. Check its actual licence and the relevant model licences for your intended use; public source availability and unrestricted commercial reuse are different questions. [Model guide](https://ld-guide.chino.icu/) · [Licence](https://github.com/xororz/local-dream/blob/master/LICENSE).

## Where Saient fits

Saient brings local chat, image tools and supported short-video generation into one Android app. You can develop an idea, create a still, use it as a video starting frame and continue compatible shots. Its Android app is free and local generation requires no Saient account, API key or paid cloud credits. [See the current app](https://saient.co.uk/mobile).

Hardware limits are significant. Klein currently requires a compatible Galaxy SM-S948B that passes the graphics check and about 5.3 GB for the model. Wan requires an arm64 Snapdragon SM8850 device with at least 10 GiB system RAM; setup transfers about 13.7 GB and stores about 6.5 GB. Allow additional space for setup and outputs. These requirements do not apply to every Saient workflow. [Check device requirements](https://saient.co.uk/mobile).

Quartz’s public documentation describes chat/image execution separately from the native Wan video engine. We do not use the existence of a custom runtime, or a list of programming languages, as evidence that Saient is faster than another app. [Engine scope](https://saient.co.uk/quartz-engine).

## What our published examples establish

Our S26 Ultra image comparison used a 512 × 512 canvas and reports individual runs: Lightning Fast **12.52 s**, Quality **17.05 s**, Ultra **24.10 s**, and Klein **74.79 s**. These were Android 0.2.0 test builds on 14 December 2026. They are not averages, a general quality ranking or a Local Dream benchmark. [Inspect the outputs and settings](https://saient.co.uk/android-image-generator).

In Saient 0.2.1, we reported **27 seconds** to generate one short video from text with Wan 2.2 5B. [What the timing covers](https://saient.co.uk/android-ai-benchmarks#text-to-video).

The earlier 0.2.0 image-to-video example started with a still and produced 33 frames at 1280 × 720 and 16 fps, reaching preview in **44 min 22 s**. Local video can involve a long wait and cooling pauses. [Watch the original clip and read the test](https://saient.co.uk/wan-5b-on-android).

## How we would compare performance fairly

A direct test should identify both app builds, use the same phone and disclose each model, precision, resolution, prompt and generation setting. Where those cannot match, the comparison should say so. Record cold and warm runs separately, repeat each workload, report a median and range, and include failed runs, thermal conditions and output quality. Define whether timing includes model loading, checks and saving.

Local execution also deserves a clear test: download everything first, disable network connectivity and record the run. Offline inference alone is not a complete privacy audit; consult each app’s current privacy information for other network activity. [Saient privacy](https://saient.co.uk/mobile-privacy) · [Local Dream Play listing](https://play.google.com/store/apps/details?id=io.github.xororz.localdream).

For dedicated Android image generation, compare Local Dream’s model and accelerator support with your phone. For chat, images and supported video in one app, explore Saient’s examples and requirements before downloading large models. [Try Saient](https://play.google.com/store/apps/details?id=uk.co.saient.app) · [Try Local Dream](https://play.google.com/store/apps/details?id=io.github.xororz.localdream).
