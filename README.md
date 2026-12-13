# Snipping Tool 60 FPS

Set the recording frame rate in Microsoft Snipping Tool with [Windhawk](https://windhawk.net/).
The default is **60 FPS**. Version 0.2.0 supports manual rates from 30 to 120 FPS
and an optional monitor refresh rate setting.

## Getting started

1. Open Windhawk's mod editor and import the [complete source](mods/snipping-tool-60fps.wh.cpp).
2. Compile and enable the mod. If you have an earlier copy labeled 0.2.0, replace
   its source and recompile it to get the new settings.
3. Choose your settings in Windhawk and start a new recording in Snipping Tool.

| Setting | Default | Behavior |
| --- | --- | --- |
| Target frame rate | 60 FPS | Enter an integer from 30 to 120. Values above 120 use 120. Values below 30 use 60. |
| Match monitor refresh rate | Off | Use the refresh rate of the monitor under the pointer, rounded to the nearest integer and capped at 120 FPS. If the query fails, use the manual setting. |

The mod reads settings when Snipping Tool creates a profile or capture session.
For multi-monitor setups, keep the pointer on the intended monitor while starting
the recording. Changes apply without restarting the app. An ongoing recording
keeps its profile. Disable the mod to restore the original behavior for new recordings.

## How it works

The mod hooks the public WinRT method `IMediaEncodingProfileStatics::CreateMp4`
and sets the frame rate when the caller belongs to `SnippingTool.exe`. Calls
from other DLLs keep their original profiles. MP4 exports initiated directly
by the executable may also use the selected rate. The mod leaves saved files intact.

Above 60 FPS, the mod also shortens `GraphicsCaptureSession.MinUpdateInterval`
for new app-created sessions when Windows supports it. Otherwise Windows keeps
its original capture cadence. Snipping Tool handles audio, sample timestamps,
frame queues and encoding. The mod uses optional Windhawk logging and has no
per-frame hooks, private offsets or executable version checks.

## Why stop at 120 FPS?

The encoder can repeat frames when capture falls behind. In testing, requesting
240 FPS with Snipping Tool's own audio processing led to dropped or repeated
frames. The 120 FPS cap applies to both settings and reflects what we could
reproduce with system audio using public APIs. Actual results depend on display
refresh rate, motion, capture area, hardware and encoder throughput.

## Verification and compatibility

The mod builds for x64 and ARM64. Live testing covered Snipping Tool
11.2609.15.0 on x64. With a 960 × 540 animated counter on a 240 Hz display,
the installed 0.2.0 build recorded 1,151 distinct counter values in 1,152
frames over 9.6 seconds at a target of 120 FPS. The AAC track contained the
system audio test signal at a sample rate of 48 kHz.

ARM64 runtime behavior, microphone input, long-term audio sync and editor
exports remain unverified. Compatibility depends on Snipping Tool continuing
to use the same public APIs from its main executable.

## License and authorship

[MIT](LICENSE). Maintained by [HeyOkay](https://github.com/HeyOkay).
Developed with ChatGPT assistance.
