# atlas-034-rustortion

**Bass furnace** · Saturate separate frequency bands on bass.

![Atlas 034 Bass furnace CLAP editor with Gain, Tight, Growl and Speaker controls](docs/screenshot.png)

[More in Saturation and distortion](https://github.com/offlineartisan/gedk-atlas#saturation-and-distortion) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [OpenSauce/rustortion](https://github.com/OpenSauce/rustortion) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Low-latency Rust guitar/bass amp sim (1–16x OS, NAM/IR)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-034-rustortion/releases) page:

- **Linux (`x86_64`)**: `atlas-034-rustortion-linux-x86_64.clap.tar.gz` — extract `atlas-034-rustortion.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-034-rustortion-macos-arm64.clap.tar.gz` — extract `atlas-034-rustortion.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=34 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_034_rustortion.so` to `atlas-034-rustortion.clap`.
On macOS, package `target/release/libatlas_034_rustortion.dylib` into `atlas-034-rustortion.clap/Contents/MacOS/atlas-034-rustortion`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
