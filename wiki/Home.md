# SigmaOS-sound

PipeWire/PulseAudio volume and device control — sinks, sources, mute, per-device levels (pavucontrol/KDE-volume-style CLI; wpctl preferred, pactl fallback).

## Overview

`SigmaOS-sound` — PipeWire/PulseAudio volume and device control — sinks, sources, mute, per-device levels (pavucontrol/KDE-volume-style CLI; wpctl preferred, pactl fallback). It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
