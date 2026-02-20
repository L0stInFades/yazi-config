# Yazi Config (macOS)

My yazi file manager configuration, adapted for macOS.

## Quick Setup

```bash
# Install dependencies
brew install yazi glow unar mpv zoxide

# Clone and deploy
git clone https://github.com/L0stInFades/yazi-config.git
mkdir -p ~/.config/yazi
cp yazi-config/*.toml ~/.config/yazi/
```

## Files

| File | Description |
|---|---|
| `yazi.toml` | Main config - layout, opener, preview settings |
| `keymap.toml` | Keybindings (Windows Explorer style) |
| `theme.toml` | Color theme |

## Keybindings

| Key | Action |
|---|---|
| `Enter` | Open file / Enter directory |
| `Backspace` | Go back |
| `Delete` | Delete |
| `Ctrl+C` | Copy path |
| `Ctrl+X` | Cut |
| `Ctrl+V` | Paste |
| `Ctrl+A` | Select all |
| `Ctrl+N` | New file/directory |
| `F2` | Rename |
| `F5` | Refresh |
| `t` | Open terminal here |
| `z` | Zoxide jump |
| `g` | Choose open method |
| `s + n/N` | Sort by name (asc/desc) |
| `s + s/S` | Sort by size (asc/desc) |
| `s + m/M` | Sort by mtime (asc/desc) |
| `v + s/m/p/n` | View: size/mtime/permissions/name only |

## macOS Adaptations

Changes from the Linux version:

- `xdg-open` → `open` (macOS native)
- `xdg-open "$(dirname "$1")"` → `open -R "$1"` (Reveal in Finder)

## Dependencies

| Package | Purpose |
|---|---|
| [yazi](https://github.com/sxyazi/yazi) | File manager |
| [glow](https://github.com/charmbracelet/glow) | Markdown preview |
| [unar](https://theunarchiver.com/command-line) | Archive extraction |
| [mpv](https://mpv.io/) | Media playback |
| [zoxide](https://github.com/ajeetdsouza/zoxide) | Smart directory jumping |
