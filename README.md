# Snipping Tool 60 FPS

A Windhawk mod that sets new MP4 encoding profiles created directly by Microsoft
Snipping Tool to 60 FPS through the public Windows Runtime API.

## Installation

Requires [Windhawk](https://windhawk.net/) and x64 Snipping Tool. Import
[the complete mod source](mods/snipping-tool-60fps.wh.cpp) into Windhawk's mod
editor, compile it and enable it. Start a **new recording** in Snipping Tool.
Once accepted, the mod will also be available through Windhawk's official catalog.

Disable the mod to restore the original behavior for subsequent operations.
Existing recordings and saved files are not changed.

## How it works

Version 0.2.0 hooks the public `IMediaEncodingProfileStatics::CreateMp4` interface
and changes the returned video profile's frame rate to `60/1` when the caller's
return address belongs to the main `SnippingTool.exe` module. Calls from other
DLLs retain their original profiles. There are no private function addresses,
object offsets, executable hashes or per-version allowlists.

The caller check distinguishes modules, not recording from editing. MP4 export
profiles created directly by the app may also be affected. It does not force
already recorded content to contain 60 distinct images per second.

Capture, audio, frame queues, sample timestamps and saving use the app's original
pipeline. There are no per-frame hooks, polling loops or additional workers.
The activation factory is local and obtained without C++/WinRT's static factory
cache; an independent module reference keeps the hooked code mapped until the
hook has been removed. Diagnostics use Windhawk's optional logging, with no
custom log files.

## Compatibility

Compatibility depends on Snipping Tool continuing to create profiles through
this public API and calling it from the main executable. There is no dependency
on a particular executable version. An update that changes the recording path
may still require adaptation.

The actual app checked was Microsoft.ScreenSketch 11.2609.15.0 on x64. Other
versions, ARM64, HDR/encoder combinations and every editing/export workflow have
not been tested. Capture cadence depends on display updates, the source content,
the selected area, hardware and encoder throughput.

## Verification

The exact 0.2.0 source was built, installed and enabled in the actual app. Cold
startup, exact DLL loading, window responsiveness, disabling with unload and
re-enabling with reload passed, with no new crash/hang events during those checks.

A separate x64 test host loaded the installed DLL and performed 20 pairs of
public API calls: calls from its main executable returned `60/1`; calls from a
helper DLL retained the original `30/1`.

The user then made a new recording with the installed version. Local FFprobe and
FFmpeg checks found:

- H.264, 512 × 672, 815 frames over 13.583317 seconds.
- Nominal and average frame rate `60/1`; measured timestamp cadence 60 FPS.
- Strictly increasing presentation timestamps, spaced 16.666–16.667 ms apart.
- AAC stereo at 48 kHz; video and audio decoded without reported errors.
- 813 distinct decoded frame hashes, with two exact adjacent repeats.

Decoded hashes and nominal frame rate do not establish the original source's
frame rate or prove every source image is unique. The recording, extracted
frames, local logs and crash dumps are not included in this repository.

## License and authorship

[MIT](LICENSE). Maintained by [HeyOkay](https://github.com/HeyOkay).
Developed with ChatGPT assistance. The agent checked startup and lifecycle;
the user performed the live recording.
