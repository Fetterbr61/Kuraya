# Third-party notices

Kuraya itself is free to use, but it may not be copied, changed or passed on (see `LICENSE`). The parts below come with Kuraya and keep their own licences.

## In the Kuraya program folder

| File | What it is | Licence |
|---|---|---|
| `libmpv-2.dll` | The video player (mpv v0.36.0 with FFmpeg), built by the media_kit project | **LGPL version 3 or later** (FFmpeg is built with `--disable-gpl --enable-version3`, as the library itself states) |
| `media_kit_*.dll` | The link between Kuraya and the video player | MIT |
| `flutter_windows.dll`, `data\` | Flutter, the framework Kuraya is built with | BSD-3-Clause |
| `libEGL.dll`, `libGLESv2.dll` | ANGLE graphics layer | BSD-3-Clause |
| `vk_swiftshader.dll`, `vulkan-1.dll` | SwiftShader and the Vulkan loader | Apache-2.0 |
| `objectbox.dll` | ObjectBox, the library database | Apache-2.0 |
| `zlib.dll` | zlib compression | zlib licence |
| `d3dcompiler_47.dll`, `WebView2Loader.dll` | Microsoft redistributable files | Microsoft redistribution terms |
| `msvcp140.dll`, `vcruntime140.dll`, `vcruntime140_1.dll` | Microsoft Visual C++ runtime, so Kuraya starts on a Windows without it | Microsoft Visual C++ redistributable terms |
| other `*_plugin.dll` | Flutter plugins | their own open-source licences (see below) |

Every Dart and Flutter package in Kuraya, with its full licence text, is listed in the app: **About > View licenses**. The package list with versions is `docs/PACKAGES.md`.

## libmpv (LGPL version 3)

- Kuraya uses `libmpv-2.dll` as a separate library. Kuraya does not change it. You may replace it with your own build of the same library.
- Where it comes from: <https://github.com/media-kit/libmpv-win32-video-build/releases/tag/2023-09-24> (with the build scripts).
- Source code: mpv <https://github.com/mpv-player/mpv>, FFmpeg <https://ffmpeg.org/download.html>.
- Licence texts: `docs/licenses/LGPL-3.0` and `docs/licenses/GPL-3.0` (the LGPL is an addition to the GPL).

## Helper tools that Kuraya's Setup downloads for you

FFmpeg, Whisper and the other helper tools are **not** part of Kuraya. Setup downloads them from their own project pages when you ask it to, and each keeps its own licence. The list with each licence: <https://fetterbr61.github.io/Kuraya/third-party.html>.
