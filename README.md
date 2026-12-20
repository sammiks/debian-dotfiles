# Debian Desktop Dotfiles

A personal Linux desktop configuration built around **Niri**, **Noctalia** and **Kitty**.

This repository contains my configuration for a keyboard-driven Wayland desktop on Debian 13, featuring a dark Tokyo Night-inspired aesthetic and a glass-style desktop shell.

## Desktop

| Component | Configuration |
|---|---|
| Operating system | Debian 13 |
| Display protocol | Wayland |
| Window manager | Niri |
| Desktop shell | Noctalia |
| Terminal emulator | Kitty |
| Font | JetBrains Mono |
| Colour scheme | Tokyo Night-inspired |

## Features

- Keyboard-driven window management with Niri
- Noctalia launcher and control center
- Custom Kitty colour scheme
- US English and Estonian keyboard layouts
- Glass-style desktop appearance
- Five configured workspaces
- Custom window rules and opacity settings

## Preview

![Niri desktop with Noctalia and Kitty] (assets/desktop.png)

## Repository structure
debian-dotfiles/
├── assets/
│   └── desktop.png
├── docs/
│   ├── DEPENDENCIES.md
│   └── KEYBINDINGS.md
├── kitty/
│   ├── themes/
│   │   └── noctalia.conf
│   └── kitty.conf
├── niri/
│   └── config.kdl
├── noctalia/
│   └── config.toml
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
└── README.md

## Dependencies

Main components:

- [Niri](https://github.com/YaLTeR/niri)
- [Noctalia](https://github.com/noctalia-dev/noctalia-shell)
- [Kitty](https://github.com/kovidgoyal/kitty)
- JetBrains Mono

Additional applications referenced by the configuration:

- Firefox ESR
- Thunar
- PeriHub

See [DEPENDENCIES.md](docs/DEPENDENCIES.md) for details.

## Installation

These configurations are designed for Debian 13 with Niri and Noctalia installed.

**Back up your existing configurations before proceeding.**

### 1. Clone the repository

```bash
git clone https://github.com/sammiks/debian-dotfiles.git
cd debian-dotfiles
```

### 2. Back up existing configurations

```bash
mkdir -p ~/dotfiles-backup

cp -a ~/.config/niri ~/dotfiles-backup/ 2>/dev/null || true
cp -a ~/.config/kitty ~/dotfiles-backup/ 2>/dev/null || true
cp -a ~/.config/noctalia ~/dotfiles-backup/ 2>/dev/null || true
```

### 3. Create configuration directories

```bash
mkdir -p ~/.config/niri
mkdir -p ~/.config/kitty/themes
mkdir -p ~/.config/noctalia
```

### 4. Copy configuration files

```bash
cp niri/config.kdl ~/.config/niri/config.kdl
cp kitty/kitty.conf ~/.config/kitty/kitty.conf
cp kitty/themes/noctalia.conf ~/.config/kitty/themes/noctalia.conf
cp noctalia/config.toml ~/.config/noctalia/config.toml
```

### 5. Validate configurations

```bash
niri validate
noctalia config validate
```

Restart the relevant applications or your session if necessary.

## Documentation

- [Dependencies](docs/DEPENDENCIES.md)
- [Keyboard shortcuts](docs/KEYBINDINGS.md)
- [Contributing](CONTRIBUTING.md)

## Customization

Feel free to adapt these configurations to your own system.

Application availability, fonts, hardware and appearance may differ between installations. Review configuration files before applying them, especially startup commands and window rules.

## License

This project is licensed under the [MIT License](LICENSE).
