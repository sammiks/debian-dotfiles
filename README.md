# Debian Desktop Dotfiles

Personal desktop configuration built around Niri, Noctalia and Kitty.

A keyboard-driven Wayland desktop with a dark aesthetic,
Tokyo Night-inspired colours and a glass-style desktop shell.

## Desktop

- OS: Debian 13
- Session: Wayland
- Window manager: Niri
- Desktop shell: Noctalia
- Terminal: Kitty
- Font: JetBrains Mono

## Features

- Keyboard-driven window management
- Noctalia launcher and control center
- Custom Kitty colour scheme
- US English and Estonian keyboard layouts
- Glass-style window appearance
- Five configured workspaces

## Documentation

- [Dependencies](docs/DEPENDENCIES.md)
- [Keyboard shortcuts](docs/KEYBINDINGS.md)

## Installation

Back up existing configurations before installing.

Create the configuration directories:

    mkdir -p ~/.config/niri
    mkdir -p ~/.config/kitty/themes
    mkdir -p ~/.config/noctalia

Copy the configuration files:

    cp niri/config.kdl ~/.config/niri/config.kdl
    cp kitty/kitty.conf ~/.config/kitty/kitty.conf
    cp kitty/themes/noctalia.conf ~/.config/kitty/themes/noctalia.conf
    cp noctalia/config.toml ~/.config/noctalia/config.toml

Validate the configurations:

    niri validate
    noctalia config validate

## Notes

These are personal configurations. Application availability,
fonts and appearance may differ between systems.
