# atlas-050-oxo-synth2

Synth1 recreation (macOS/Windows/Linux/iPad, VST3/AU)

## Background

Built from [chab/oxo_synth2](https://github.com/chab/oxo_synth2) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-050-oxo-synth2/releases) page:

- **Linux (`x86_64`)**: `atlas-050-oxo-synth2-linux-x86_64.clap.tar.gz` — extract `atlas-050-oxo-synth2.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-050-oxo-synth2-macos-arm64.clap.tar.gz` — extract `atlas-050-oxo-synth2.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=50 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_050_oxo_synth2.so` to `atlas-050-oxo-synth2.clap`.
On macOS, package `target/release/libatlas_050_oxo_synth2.dylib` into `atlas-050-oxo-synth2.clap/Contents/MacOS/atlas-050-oxo-synth2`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
