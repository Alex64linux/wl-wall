# wl-wall

Lightweight Wayland wallpaper selector with `wofi`, camera RAW preview caching, and `awww` / `swaybg` backends.

## Usage
- `wl-wall menu`: open the `wofi` picker
- `wl-wall random`: pick a random wallpaper
- `wl-wall last`: restore the last selected wallpaper

## Supported Formats
- **Standard:** `.jpg`, `.jpeg`, `.png`, `.webp`
- **RAW (preview cached in `$XDG_CACHE_HOME/wl-wall/raw`):** `.cr2`, `.cr3`, `.crw`, `.nef`, `.nrw`, `.arw`, `.raf`, `.dng`, `.orf`, `.rw2`, `.pef`, `.raw`

## Dependencies
- **Required:** `wofi`, and either `awww` (`awww-daemon`) or `swaybg`
- **Optional (for RAW previews, used in order):** `exiftool`, `python3`, `ffmpeg`

## Setup

    mkdir -p ~/.local/bin ~/.config/wl-wall
    chmod +x bin/wl-wall
    ln -sf "$(pwd)/bin/wl-wall" ~/.local/bin/wl-wall
    cp config.example.toml ~/.config/wl-wall/config.conf

## Configuration

Edit `~/.config/wl-wall/config.conf`:

    WALL_DIR="$HOME/Pictures/wallpaper"
    MAX_DEPTH=2
    TRANSITION_TYPE="none"
    RESIZE_MODE="crop"
    FILTER_MODE="Lanczos3"

## Keybinding

Bind a shortcut in your Wayland compositor config to run:

    wl-wall menu
