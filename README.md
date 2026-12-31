# ARCH / DOTFILES

> Arch Linux. My machine, my rules.

A personal collection of dotfiles, terminal configurations, shell customizations, and Hyprland desktop setups. This repository is a living backup of my Arch Linux environment and a collection of configurations worth sharing.

[![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)](https://archlinux.org/)
[![Hyprland](https://img.shields.io/badge/Hyprland-101113?style=for-the-badge&logo=hyprland&logoColor=white)](https://hyprland.org/)
[![GitHub Pages](https://img.shields.io/badge/Configuration_Gallery-1793D1?style=for-the-badge&logo=github&logoColor=white)](https://atulbhartiproff.github.io/arch-configs/)

## Configuration gallery

**[Browse the showcase →](https://atulbhartiproff.github.io/arch-configs/)**

The GitHub Pages site provides a visual, searchable gallery of the configurations in this repository. Each showcase folder can have its own desktop screenshot or preview image.

## What's inside

| Configuration | Description |
| :--- | :--- |
| [Ghostty](./ghostty) | Terminal configuration and Catppuccin Mocha theme |
| [Kitty](./kitty) | Kitty terminal configuration |
| [Oh My Posh](./ohmyposh) | Shell prompt theme |
| [Ambxst](./Rice%20Configs/Ambxst) | Hyprland rice configuration |
| [Vantage](./Rice%20Configs/Vantage) | Hyprland setup, keybindings and Lua keybinding example |

## Repository structure

```text
arch-configs/
├── ghostty/
│   ├── config
│   └── themes/
│       └── catppuccin-mocha
├── kitty/
│   └── kitty.conf
├── ohmyposh/
│   └── viet.omp.json
├── Rice Configs/
│   ├── Ambxst/
│   │   └── hypr/
│   │       └── hyprland.conf
│   └── Vantage/
│       └── hypr/
│           ├── hyprland.conf
│           ├── keybinds.conf
│           └── vantage-keybinds-example.lua
├── docs/
│   ├── index.html
│   ├── style.css
│   └── script.js
└── README.md
```

Preview images can be added to the showcase folders as `wallpaper.png`.

## Getting started

Clone the repository:

```bash
git clone https://github.com/atulbhartiproff/arch-configs.git
cd arch-configs
```

Install the applications you intend to configure using your preferred Arch Linux package sources.

Review the configuration files and back up your existing dotfiles before copying anything. These configurations reflect my personal preferences and may need changes to fonts, monitor names, paths, installed packages, or keybindings.

### Configuration locations

| Application | Typical destination |
| :--- | :--- |
| Ghostty | `~/.config/ghostty/` |
| Kitty | `~/.config/kitty/` |
| Oh My Posh | A theme path referenced by your shell initialization |
| Hyprland | `~/.config/hypr/` |

For Hyprland, choose either Ambxst or Vantage rather than merging the two blindly. Check all referenced components and paths before reloading your compositor.

## Adding a configuration

The showcase is discovered dynamically using the GitHub API. No changes to the website's HTML, CSS, or JavaScript are required for ordinary configuration additions.

For a new configuration, use a structure such as:

```text
new-config/
├── wallpaper.png
└── config
```

- Top-level configuration folders are discovered automatically.
- Add a `wallpaper.png` directly inside a folder to display a preview.
- Nested folders with their own wallpaper can appear as showcase cards. A parent container without a preview is hidden when it contains such cards.
- Folders without a preview display a terminal-style placeholder.
- Internal directories and the `docs/` website directory are excluded from the ordinary gallery.

Commit and push your changes to the repository's default branch. The gallery discovers them on a subsequent page load.

## Website

The frontend is intentionally simple:

- Vanilla HTML, CSS and JavaScript
- Static hosting on GitHub Pages
- Automatic repository discovery
- Wallpaper-based configuration cards
- Search and cached fallback when the GitHub API is unavailable
- Responsive, dark, Arch-inspired design without gradients

For local development, serve the website from the repository root:

```bash
python -m http.server 8000 --directory docs
```

Open `http://localhost:8000`. Live configuration discovery requires access to the public GitHub repository.

To deploy the site, configure **Settings → Pages → Deploy from a branch**, select the repository's default branch and choose `/docs` as the source folder.

## Notes

This is a personal configuration archive, not a universal installer. Configurations may change over time as my setup evolves. Feel free to explore them and adapt them to your own environment.

---

Maintained by [Atul Bharti](https://github.com/atulbhartiproff).
