# Dependencies

This repository contains configuration for a Niri + Noctalia desktop environment with Kitty as the terminal emulator.

## Core components

| Component | Purpose | Required |
|---|---|---|
| Niri | Wayland compositor and window management | Yes |
| Noctalia | Desktop shell, launcher and control center | Yes |
| Kitty | Terminal emulator | Yes |
| JetBrains Mono | Configured font | Recommended |

## Additional applications

These applications are referenced by the Niri configuration:

| Application | Purpose | Required |
|---|---|---|
| Firefox ESR | Browser (`Mod+F`) | Optional |
| Thunar | File manager (`Mod+E`) | Optional |
| PeriHub | Hardware management, started automatically with Niri | Optional |

The following commands are used by the configuration:

- `niri`
- `noctalia`
- `kitty`
- `firefox-esr`
- `thunar`
- `perihub` (only if keeping the PeriHub startup command)

If you don't use PeriHub, remove or comment out `spawn-at-startup "perihub"` in `niri/config.kdl`.

## Keyboard layouts

The Niri configuration enables two keyboard layouts:

- US English (`us`)
- Estonian (`ee`)

Use `Mod + Shift + Space` to cycle between them.

## Compatibility

The configuration is designed around Debian 13 running Niri on Wayland. Other distributions may require different package names or installation methods.

Some settings, including application rules and startup commands, may need adapting to your hardware and installed applications.
