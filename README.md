# atlas-050-oxo-synth2

**Unison edge** · Thicken a saw lead with a detuned oscillator bank.

![Atlas 050 Unison edge Studio Heritage CLAP editor with Swarm, Pulse, Spread and Envelope controls](docs/screenshot.png)

[More in Bass and leads](https://github.com/offlineartisan/gedk-atlas#bass-and-leads) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [chab/oxo_synth2](https://github.com/chab/oxo_synth2) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Studio Heritage UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Synth1 recreation (macOS/Windows/Linux/iPad, VST3/AU)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-050-oxo-synth2/releases) page:

- **Linux (`x86_64`)**: `atlas-050-oxo-synth2-linux-x86_64.clap.tar.gz` — extract `atlas-050-oxo-synth2.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-050-oxo-synth2-macos-arm64.clap.tar.gz` — extract `atlas-050-oxo-synth2.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Studio Heritage** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
