# StandBy for Wayland (Quickshell)

A Material 3 StandBy desk display for Wayland compositors (Hyprland, Sway, Niri) featuring:
- **60fps Mechanical Tourbillon Clock** with oscillating 4Hz balance wheel & meshing gears
- **Live MPRIS Now Playing Card** with album art, seekable progress bar, and playback controls
- **OLED Burn-In Protection** (`#000000` true black + 45s orbital pixel-shift)
- **Low-Light Red Night Mode** (press `N` or click `☀`/`☾`)

## Requirements
- Any Wayland compositor supporting `wlr-layer-shell` (Hyprland, Sway, Niri, River)
- **Quickshell** (`pacman -S quickshell` or `yay -S quickshell-git`)

## Quick Run & Install
```bash
chmod +x standby
./standby

# Optional global install:
sudo install -Dm755 standby /usr/local/bin/standby
```

## Controls
- **`N`** — Toggle Night Mode (red low-light tint)
- **`Space`** — Play / Pause media
- **`Esc` / Click background** — Exit StandBy

## One-Line Install
```bash
mkdir -p ~/.local/bin && curl -fsSL "https://github.com" -o ~/.local/bin/standby && chmod +x ~/.local/bin/standby
```
