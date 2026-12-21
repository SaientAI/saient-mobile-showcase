# Saient Android: published examples and independent reports

This page records what Saient has publicly demonstrated and explains how to submit a comparable device report. It is maintained by Saient. The existing results below are **first-party demonstrations**, not independently reproduced benchmarks or estimates of typical performance.

The [machine-readable examples](benchmarks/published-examples.json) preserve the 0.2.0 timings, source links and missing information. An unknown value is `null`. Source pages for that dataset were checked on 17 December 2026.

## Text-to-video in Saient 0.2.1 · 21 December 2026

Saient reports **27 seconds** to generate one short video from a text prompt with the new Wan 2.2 5B engine. [Android 0.2.1 (105)](https://saient.co.uk/changelog#android-021) uses the NPU for text-only input on supported Snapdragon SM8850 phones. The app checks each frame locally before saving.

The figure covers generation. The exact device, clip settings and time to preview for this run have not been published. It stays separate from the earlier image-to-video examples and their downloadable files. Those timings include the wait for a preview. They cannot establish a speedup for the same workload.

[See the timing notes](https://saient.co.uk/android-ai-benchmarks#text-to-video) · [Try a prompt](https://saient.co.uk/mobile#text-to-video)

## Published Galaxy S26 Ultra examples · Saient 0.2.0

These examples used a Samsung Galaxy S26 Ultra, model **SM-S948B**, and Saient Android **0.2.0 test builds**, dated 14 December 2026. The exact test-build identifiers, model hashes, quantization, graphics driver, temperatures and cold/warm state were not published. The current store release is not proof of which individual test build produced each example.

### Images: one run per setting

Each request used **512 × 512 pixels**, seed **1210**, one image, Full detail and an empty negative prompt. The [image comparison page](https://saient.co.uk/android-image-generator) gives the settings and compressed WebP previews.

| Model / setting | Reported passes | Reported time |
| --- | ---: | ---: |
| SDXL-Lightning Fast | 2 | 12.52 s |
| SDXL-Lightning Quality | 4 | 17.05 s |
| SDXL-Lightning Ultra | 8 | 24.10 s |
| FLUX.2 Klein 4B | 4 | 74.79 s |

The source describes these times as **native generation and review**. They are not isolated model-inference timings, and the complete tap-to-preview boundary was not documented. No median, range or failure rate can be calculated from these single published runs.

The shared prompt describes a red mug to the left of a blue teapot. Keeping a seed helps repeat a request within the same model and configuration. Different models interpret seeds differently: seed 1210 does **not** provide identical noise, equal compute or a controlled comparison of overall image quality. Inspect the outputs and judge the specific scene; one prompt cannot establish general quality superiority.

### Video: individual demonstrations

These silent outputs use **Wan 2.2 TI2V 5B** at **16 fps**. The [showcase README](README.md), [kingfisher instructions](https://saient.co.uk/mobile#wan-research) and [boat test](https://saient.co.uk/wan-5b-on-android) link the original MP4s.

| Example | Dimensions | Frames | Time to preview |
| --- | --- | ---: | ---: |
| Kingfisher | 624 × 352 | 81 | 17 min 43 s |
| Paper sailboat | 624 × 352 | 33 | 8 min 56 s |
| Paper sailboat HD | 1280 × 720 | 33 | 44 min 22 s |

The README states that the times include cooling pauses. These are separate examples with different output workloads, not a speed ranking. The boat page also mentions additional runs and cooling, but does not publish a complete run series; the JSON records only the three individually identified examples above. Their independence and reproduction flags remain false.

## A small, repeatable image test

1. **Check support first.** Use the models offered by your installed app. Record the app version/build, device model, SoC, RAM, Android version and model identity. Add quantization, file hash and backend only if you can verify them. Device model names are enough; never include IMEI, serial numbers or account identifiers.
2. **Fix the workload.** Start with the table-scene example, 512 × 512, seed 1210, one image, Full detail and an empty negative prompt. Record the selected model and pass count. Preserve settings for every measured run. If anything changes, start a separate series.
3. **Separate the first run.** After restarting the app, time its first generation separately. Record whether loading occurred within the timing boundary. An app restart is an operational definition, not proof that operating-system caches are cold. Do not mix that run into warmed results.
4. **Collect five warmed attempts.** After the first successful generation, make five attempts with the same model/settings, if practical. Record each outcome and duration, including failures, cancellation, cooling pauses and any delay between attempts. Fewer runs are welcome when labelled with their actual count.
5. **Describe conditions.** Note whether charging, battery percentage, case/fan use, power mode and other significant workloads. Record starting/ending temperature only when available, including the sensor and unit; otherwise write “unknown”. Do not disable thermal protections or force long runs.
6. **Report the whole series.** Calculate median and minimum–maximum only from successful runs; report attempted, successful and failed counts separately. Keep the first-run timing separate. A faster successful subset does not erase failures.

For video, **one clearly documented run is sufficient**. Long renders need not be repeated five times. Report resolution, frames, fps, seed, input-example name, motion settings and cooling pauses. Do not compare different frame counts or resolutions as equivalent workloads.

## Timing and offline evidence

For a new end-to-end measurement, start at **Generate** and stop when the output is visible and usable in preview. Say whether model loading is included. Report model-only timing separately only when logs actually measure that boundary; never derive it by guessing what to subtract. Screen recording itself may affect performance, so disclose its use.

Download the app and model beforehand. To demonstrate offline operation, enable airplane mode, explicitly turn **Wi-Fi off**, confirm mobile data is disconnected, and disconnect other network paths such as USB Ethernet. Then record the settings, start, generation and result continuously, or provide a clearly described capture. Hide notifications and personal material. A finished image or airplane icon alone does not establish the network state throughout a run. These are instructions for new evidence, not a claim that the published examples already have independently checked offline captures.

## Submit a report

Open a [benchmark report](https://github.com/SaientAI/saient-mobile-showcase/issues/new?template=benchmark-report.yml). State your relationship to Saient. Prompts, outputs, logs and recordings are **optional**; share only material you want public. Reports without attachments are welcome and remain labelled self-reported. Maintainers should link accepted reports and their evidence, preserve limitations, and mark independent reproduction only after checking the reporter's affiliation, matched settings and results. Filing an issue does not automatically verify it.
