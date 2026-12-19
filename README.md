# QuietShot

A minimal screenshot tool for **Arch Linux + Hyprland**, built with **GPUI**.

QuietShot keeps the interface small: choose a capture mode, take the screenshot, and get back to work.

## Features

- **Select area** — select a region with `slurp`, capture it with `grim`.
- **Full screen** — capture the current desktop outputs with `grim`.
- **Active window** — read the focused window geometry from `hyprctl` and capture that region.
- **Clipboard** — copy the PNG with `wl-copy` when it is installed.
- **Save location** — write screenshots to `~/Pictures/QuietShot/`.

## Requirements

- Arch Linux running a Hyprland Wayland session
- Rust stable toolchain
- `grim`, `slurp`, `hyprctl`
- `wl-clipboard` (optional, for copying the image)
- GPUI build dependencies (installed by the helper script)

## Build and run

```bash
chmod +x install-arch.sh
./install-arch.sh
cargo run --release
```

The first Cargo build downloads and compiles GPUI and its dependencies.

## Project layout

```text
quietshot/
├── Cargo.toml
├── README.md
├── LICENSE
├── install-arch.sh
└── src/
    └── main.rs
```

## Design

The UI follows the Apple Design Skill's cross-platform guidance: clarity, restraint, hierarchy, and comfortable pointer targets, translated into a native-feeling Linux desktop app rather than copying macOS chrome.

- Design guidance: https://github.com/dickwu/apple-design-skill
- GPUI: https://github.com/zed-industries/gpui

## Notes

- This project targets GPUI 0.3.
- Active-window capture uses the geometry reported by Hyprland. It is intended for ordinary, non-special workspace windows.
- GPUI is pre-1.0 and its APIs may change between releases.
