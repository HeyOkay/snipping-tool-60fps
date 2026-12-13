# Snipping Tool 60 FPS

A Windhawk mod that records new Microsoft Snipping Tool videos at 60 FPS using
the app's built-in capture, audio and MP4 encoding pipeline.

**Supported app: Microsoft.ScreenSketch 11.2609.15.0, x64 only.** Other executable
builds are left unchanged. This is a deliberately narrow compatibility target,
not a mod for every Snipping Tool release.

## Installation

Requires [Windhawk](https://windhawk.net/) and the supported Snipping Tool version.
Import [the complete mod source](mods/snipping-tool-60fps.wh.cpp) into Windhawk's
mod editor, compile it and enable it. Start a **new recording** in Snipping Tool.
Once accepted, the mod will also be available through Windhawk's official catalog.

Disable the mod in Windhawk to restore stock behavior for subsequent recordings.
Existing video files are not changed.

## How it works

Snipping Tool normally creates a 30 FPS profile and derives a 33 ms frame-selection
interval from it. The mod changes the shared profile to `60/1` before Snipping
Tool calculates its bitrate and initializes the frame generator. The app then
calculates the corresponding bitrate and a 16 ms interval itself.

The public `CreateMp4` hook is scoped to the recorder's synchronous initialization
on the calling thread. Frame queues, audio processing and sample timestamps use
the original app behavior. There are no per-frame hooks or additional workers.

Private native hooks are guarded by the executable SHA-256, PE identity and entry
bytes. The supported executable SHA-256 is:

```text
6cc3304ea2a1fb4528049c9c305692b6009c9b1f9f30367fef28c0bae9732852
```

## Verification

Version 0.1.1 was installed and enabled in the actual app. Cold startup, exact DLL
loading, responsiveness, disabling and re-enabling were checked. The user also
confirmed that the mod works.

Four saved H.264 recordings made with this implementation were checked with
FFprobe. All report `60/1` average and nominal frame rates:

| Resolution | Frames | Video duration |
| --- | ---: | ---: |
| 962 × 580 | 623 | 10.383317 s |
| 710 × 580 | 1,045 | 17.416650 s |
| 910 × 670 | 1,028 | 17.133317 s |
| 852 × 636 | 665 | 11.083317 s |

Matching recorder logs confirm the profile was changed from `30/1` to `60/1` before
initialization. Actual capture cadence still depends on display updates, the
selected area, hardware and encoder throughput. Nominal frame rate alone does
not establish that every frame contains a different image.

The publication source changes only author/GitHub metadata from the tested local
source. Everything after the metadata block, including code line numbers, is
identical. Private recordings and crash dumps are not included.

## Diagnostics and limitations

A small `status-<PID>.log` in the mod's Windhawk storage records initialization
and recording profiles, without screen pixels or audio. Each file is capped at
1 MiB. If a Store update replaces the supported executable, the mod will refuse
to install its hooks until that build has been reviewed and added.

ARM64, other app versions, all HDR/encoder combinations and preservation through
every editing/export workflow have not been verified.

## License and authorship

[MIT](LICENSE). Maintained by [HeyOkay](https://github.com/HeyOkay).
Developed with ChatGPT assistance; runtime video checks were performed by the user.
