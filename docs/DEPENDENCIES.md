# Dependencies

This repository contains configuration for a Niri + Noctalia desktop
environment with Kitty as the terminal emulator.

## Core components

| Component | Purpose | Required |
|---|---|---|
| Niri | Wayland compositor and window management | Yes |
| Noctalia | Desktop shell, launcher and control center | Yes |
| Kitty | Terminal emulator | Yes |
| JetBrains Mono | Configured font | Recommended |

## Additional applications

These applications are referenced by the Niri configuration:

| Application | Purpose |
|---|---|
| Firefox ESR | Browser (`Mod+F`) |
| Thunar | File manager (`Mod+E`) |
| PeriHub | Started automatically with Niri |

The following commands must be available:

- `niri`
- `noctalia`
- `kitty`
- `firefox-esr`
- `thunar`
- `perihub`

## Keyboard layouts

The Niri configuration enables two keyboard layouts:

- US English (`us`)
- Estonian (`ee`)

Use `Mod + Shift + Space` to cycle between them.

## Compatibility

The configuration is designed around Debian 13 running
Niri on Wayland. Other distributions may require different
package names or installation methods.
