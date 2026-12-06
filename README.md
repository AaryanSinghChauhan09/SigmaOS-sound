# SigmaOS-sound

Audio device control for SigmaOS — a pavucontrol/KDE-volume-style CLI for
PipeWire and PulseAudio.

- **Category:** System
- **Kind:** system_tool
- **Language:** Bash

## Usage

```sh
sigmaos-sound                  # sinks + sources with volume bars
sigmaos-sound volume get       # default sink volume %
sigmaos-sound volume set 75    # set default sink to 75%
sigmaos-sound mute             # toggle mute
sigmaos-sound mute get         # query mute state
sigmaos-sound sink 54          # switch default output by id or name
sigmaos-sound source "Mic"     # switch default input by name substring
sigmaos-sound outputs          # list sinks only
sigmaos-sound inputs           # list sources only
```

Prefers `wpctl` (WirePlumber, what SigmaOS ships); falls back to `pactl`
for read-only queries when wpctl is absent.

## See Also

- `sigmaos-settings` — desktop settings hub (volume pane)
- `sigmaos-doctor` — audio health checks
