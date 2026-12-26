# Dot-Files

A small collection of desktop and editor configs for an i3 workflow on Linux.

## Configurations

### i3

`i3-config` provides a streamlined tiling-window setup with:

- **Super** (`Mod4`) as the main modifier
- Vim-style window focus and movement controls
- US/Persian keyboard layout switching with `Alt+Shift`
- Multimedia, microphone, brightness, suspend, screenshot, and lock-style controls
- Bluetooth earbud media controls through `playerctl`
- Optional timer and brightness information in i3status

See the [keybindings](#keybindings) below for the most useful shortcuts.

### i3status

`i3status-config` shows a compact status bar with:

- Battery percentage and charging state
- Volume, network, disk, load, memory, and local time
- Timer output from `/run/user/1000/i3-timer.time`
- Brightness output from `/run/user/1000/brightness`

### Vim

`vimrc` adds a practical Vim baseline:

- Syntax highlighting, filetype plugins, and smart indentation
- Hidden buffers, command-line completion, and visible normal-mode commands
- Persistent undo, line numbers, and smart case-sensitive search
- C++ templates for `sol.cpp`: copies `~/Templates/Makefile` and inserts `~/Templates/sol.cpp`
- Two-space indentation and expanded tabs

## Install

Back up existing configs before replacing them.

```sh
mkdir -p ~/.config/i3 ~/.config/i3status
cp i3-config ~/.config/i3/config
cp i3status-config ~/.config/i3status/config
cp vimrc ~/.vimrc
```

Reload i3 with **Super+Shift+C** after installation.

## Keybindings

| Shortcut | Action |
| --- | --- |
| `Super+Return` | Open a terminal |
| `Super+D` | Open dmenu |
| `Super+Shift+Q` | Close the focused window |
| `Super+H/V` | Split horizontally/vertically |
| `Super+F` | Toggle fullscreen |
| `Super+J/K/L/;` | Focus left/down/up/right |
| `Super+Shift+J/K/L/;` | Move left/down/up/right |
| `Super+1-0` | Switch to workspace 1-10 |
| `Super+Shift+1-0` | Move a window to workspace 1-10 |
| `Super+R` | Enter resize mode |
| `Super+P` | Suspend |
| `Print` | Open Flameshot screenshot tool |
| `Alt+Shift` | Switch keyboard layouts |
| Earbud key 208 | Play/pause |
| Earbud key 171 | Next track |
| Earbud key 173 | Previous track |

## Dependencies

Core i3 usage:

- `i3`
- `i3status`
- `dmenu`
- `dex`
- `network-manager-applet`
- `xss-lock`
- `i3lock`
- `pulseaudio-utils` (`pactl`)

Optional features:

- `brightnessctl` and `flameshot`
- `playerctl` for media controls
- i3 timer and brightness helper scripts

The timer and brightness additions reference:

- `/home/behradm/.local/bin/i3-timer`
- `/run/user/1000/i3-timer.time`
- `/run/user/1000/brightness`
- `~/.config/i3/scripts/brightness.sh`

Replace `behradm` and `1000` with your username and UID where needed.
