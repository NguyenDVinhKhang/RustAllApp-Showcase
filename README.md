# RustAllApp

**A lightweight, local-first Windows desktop media workspace, built in Rust.**

RustAllApp is my independent software engineering project: a native desktop application designed to keep media playback and communication responsive while reducing unnecessary memory and GPU overhead on modest PCs.

## Product highlights

- **RustTube:** native YouTube browsing, search, playback queue and local playlists, with audio-only and video modes.
- **Discord workspace:** integrated WebView2-based view with resource-aware modes.
- **Local-first data:** SQLite-backed state, on-demand recommendations, and preserved playback settings.
- **Windows compatibility:** Win32 and Direct2D UI, libmpv playback with Media Foundation fallback, portable x64 packaging.
- **Quality and reliability:** regression tests, diagnostics, structured error handling, and separation of application, media and provider modules.

## Architecture at a glance

| Layer | Responsibility |
|---|---|
| App / Win32 | Native UI, navigation and integration |
| Core | Configuration, cache, queue and local storage |
| Media player | Playback engines and hardware-aware operation |
| Providers | YouTube and Discord integration |
| Distribution | Versioned Windows portable packages |

## Development milestones

| Version | Engineering focus |
|---|---|
| v0.3.1 | Resource-use improvements and playback-mode testing |
| v0.4.1 | On-demand recommendations, interactive controls and reliability improvements |
| v0.4.2 | Recommendation error classification and preserving the previous list if a refresh fails |

### Latest verification (23 December 2026)

- 236 automated tests passed on the recommendation fix before the version bump.
- v0.4.2 release build and portable packaging succeeded; the packaged executable matched the release binary's SHA-256.
- Public YouTube search was smoke-tested successfully. Personalized recommendations still require a signed-in end-to-end check.

## Availability

This public showcase documents the product and engineering progress. The application source code is maintained separately and is not published here. The Windows x64 portable release is being prepared for public distribution, including review of bundled third-party dependencies and licensing. No private user data is included here.

## Roadmap

- Validate personal recommendations in a signed-in test profile.
- Extend regression coverage and measure resource usage across different GPUs.
- Improve documentation and maintain reproducible portable builds.

**Developer:** Khang Nguyen · Windows desktop / Rust / software testing


## Third-party dependencies and acknowledgments

RustAllApp integrates established external components; the native application, integration logic, resource management and testing are the project's own engineering work. These runtime components are separate files, not all statically compiled into the Rust executable.

| Component | Role | Upstream |
|---|---|---|
| libmpv (local build v0.42.0-38-gbcde6b93c) | Media playback library | [mpv](https://github.com/mpv-player/mpv) / [license information](https://github.com/mpv-player/mpv/blob/master/Copyright) |
| yt-dlp (2026.11.23) | Media metadata and stream helper | [yt-dlp](https://github.com/yt-dlp/yt-dlp) / [third-party licenses](https://github.com/yt-dlp/yt-dlp/blob/master/THIRD_PARTY_LICENSES.txt) |
| QuickJS-NG | JavaScript runtime helper | [QuickJS-NG](https://github.com/quickjs-ng/quickjs) |
| Microsoft WebView2 (loader 1.0.3650.58) | Embedded web UI | [WebView2 distribution guide](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution) |
| Vulkan Loader (1.4.341.0) | Graphics compatibility | [Khronos Vulkan-Loader](https://github.com/KhronosGroup/Vulkan-Loader) |
| Velopack (1.2.161) | Windows portable packaging and updates | [Velopack](https://github.com/velopack/velopack) |

The upstream projects retain their own licenses. The exact build configuration and corresponding notices for bundled dependencies must be verified before publishing a binary distribution; upstream links alone do not substitute for license compliance.
