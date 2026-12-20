# SigmaOS-sound Component Wiki

PipeWire/PulseAudio volume and device control — sinks, sources, mute, per-device levels (pavucontrol/KDE-volume-style CLI; wpctl preferred, pactl fallback).

## Overview

SigmaOS-sound is a SigmaOS component. **Kind:** system_tool · **Category:** sigmaos

**Provides:** `audio_control`

**Depends on:** (none)

**License:** GPL-3.0-or-later · **Maturity:** Stable

**Test evidence:** bash -n clean; device table, volume get, mute get verified against live wpctl/PipeWire session

## Engineering principles

SigmaOS components follow fleet-wide rules: single responsibility,
fail-fast errors, secure defaults, SOLID/GRASP, DRY/KISS/YAGNI,
AAA + FIRST testing, SigmaOS identity only, GPL-3.0-or-later, and
`#![forbid(unsafe_code)]` outside kernel/driver modules.

## Development & verification

Run the build/test/lint gates before committing:

```sh
cargo build
cargo test
cargo clippy -- -D warnings
cargo fmt --check
```

See `AGENTS.md` and `COMPONENT.toml` for the full contract and agent rules.

## Roadmap

**Next milestone:** Per-application stream volumes; GUI panel frontend

## See Also

- [Home](Home.md)
- [SigmaOS connector](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet registry and hub

---

*This page summarizes registry metadata; implementation details are established from the component repository's source, CI, and release evidence.*
