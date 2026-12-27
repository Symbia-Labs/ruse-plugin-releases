# Ruse example plugins

Free Audio Unit and CLAP effect plugins that Symbia Labs built with [Ruse](https://github.com/Symbia-Labs/ruse), the open source framework for building audio plugins with an AI agent.

This repository holds the downloads and release notes. The "Source code" archives GitHub attaches to each release contain only this README.

**[Download the plugins](https://github.com/Symbia-Labs/ruse-plugin-releases/releases)**. The newest release is at the top. Every release from v0.3.0 carries all fourteen plugins.

## Plugins

| Plugin | What it does |
| --- | --- |
| Plugin Host | Runs another Audio Unit effect inside it, so an AI agent can read and set that effect's parameters. Audio Unit only. Needs Ruse 0.3.0 or later. |
| Env Auto Wah | A resonant band-pass filter that sweeps with the input level, driven by an envelope follower with separate attack and release. |
| Env Saturator | A waveshaper whose drive rises or falls with the input level, driven by an envelope follower with separate attack and release. |
| Fractal Delay | Every echo spawns a smaller copy of the whole delay pattern, four levels deep. |
| Bus Compressor | A feed-forward compressor with a soft knee, a parallel mix and a gain reduction meter. |
| Harmonic EQ | Parametric bands placed on the harmonics of one fundamental. |
| Warm Saturator | A soft or hard clipper followed by a one-pole low-pass. |
| Multiband Compressor | Compresses low, mid and high bands on separate thresholds. |
| Ducker | Turns a track down while its sidechain plays. |
| Ring Mod | Multiplies the input by a carrier tone. |
| Clean Clipper | Clips at four times the sample rate to reduce aliasing. |
| Maximizer | Pushes the level into a brickwall limiter with 1.5 ms of lookahead. |
| De-Esser | Turns the highs down only while sibilance rises above the threshold. |
| Meters | Measures loudness, peaks, stereo width and octave bands, and passes the audio through unchanged. |

Controls and ranges for each plugin are on the [examples page](https://www.symbia-labs.com/ruse/plugins/examples/).

## Requirements

- A Mac with Apple silicon, running macOS 11 or later.
- A host that loads Audio Unit v2 or CLAP plugins, such as Logic.

## Installing

The plugins are signed with our Developer ID and notarized by Apple, so they open without a Gatekeeper warning.

1. Unzip a download. Each zip holds an Audio Unit (`.component`) and a CLAP (`.clap`). Plugin Host has only the Audio Unit.
2. Copy the `.component` to `~/Library/Audio/Plug-Ins/Components` and the `.clap` to `~/Library/Audio/Plug-Ins/CLAP`.
3. Rescan plugins in your host.

Each release lists SHA-256 checksums in `SHA256SUMS.txt`.

## Questions and requests

Open an issue here or write to hello@symbia-labs.com. To ask for a plugin, use the same address with the subject "Plugin request".
