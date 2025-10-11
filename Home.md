## Pacsea

Fast TUI for searching, inspecting, and queueing pacman/AUR packages on Arch Linux—keyboard-first, written in Rust.

### Features
- Unified search: official repos + AUR
- Three panes: Results, Recent/Install, Package Info
- One‑key queueing, batch install, dry‑run
- Repo filters and relevance/alpha/popularity sort
- PKGBUILD preview and copy‑to‑clipboard
- News/status indicators, system update dialog

### Installation
- Stable (prebuilt): `paru -S pacsea-bin` or `yay -S pacsea-bin`
- Latest (git): `paru -S pacsea-git` or `yay -S pacsea-git`
- From source:
```bash
git clone https://github.com/Firstp1ck/Pacsea
cd Pacsea
cargo build --release
```

### Quick start
```bash
# Run optimized binary
./target/release/Pacsea
# Or use dry-run mode (no changes)
./target/release/Pacsea --dry-run
```
- Type to search, ↑/↓ to navigate, Space to queue, Enter to install.
- Press F1 or ? for the in‑app help and keybindings.

### Links
- Repository: [Pacsea](https://github.com/Firstp1ck/Pacsea)
- README (full docs): [Overview, usage, config, keybindings](https://github.com/Firstp1ck/Pacsea#readme)
- AUR: [`pacsea-bin`](https://aur.archlinux.org/packages/pacsea-bin) · [`pacsea-git`](https://aur.archlinux.org/packages/pacsea-git)
- Roadmap vote: [Feature discussion](https://github.com/Firstp1ck/Pacsea/discussions/4)
- License: MIT