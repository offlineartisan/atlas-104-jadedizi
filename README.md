# atlas-104-jadedizi

**Bamboo film** · Play a bamboo flute with a buzzing membrane.

![Atlas 104 Bamboo film CLAP editor with Jet, Membrane, Breath and Bore controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [lipd/JadeDizi](https://github.com/lipd/JadeDizi) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Physically modeled Chinese bamboo flute (dizi) with membrane/bamboo resonance

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-104-jadedizi/releases) page:

- **Linux (`x86_64`)**: `atlas-104-jadedizi-linux-x86_64.clap.tar.gz` — extract `atlas-104-jadedizi.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-104-jadedizi-macos-arm64.clap.tar.gz` — extract `atlas-104-jadedizi.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=104 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_104_jadedizi.so` to `atlas-104-jadedizi.clap`.
On macOS, package `target/release/libatlas_104_jadedizi.dylib` into `atlas-104-jadedizi.clap/Contents/MacOS/atlas-104-jadedizi`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
