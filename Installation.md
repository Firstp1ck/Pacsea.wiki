
Comprehensive installation options for Pacsea on Arch Linux (and derivatives): prerequisites, AUR helpers, stable/gIT packages, building from source, clipboard support, and verification.

### Prerequisites
- Arch Linux (or derivative) with `pacman`
- Network access for AUR/Arch endpoints
- Optional but recommended: a terminal emulator such as `alacritty`, `kitty`, `xterm`, `gnome-terminal`, `konsole`, `xfce4-terminal`, `tilix`, or `mate-terminal` (Pacsea will try these in order, then fall back to `bash`)

### AUR helpers

Pacsea supports AUR operations via `paru` or `yay`. If neither is found on `PATH`, AUR actions are unavailable.

Install an AUR helper (pick one):
```bash
sudo pacman -S --needed base-devel git rustup

# Setup Rust
rustup default stable

# paru
git clone https://aur.archlinux.org/paru.git
cd paru && makepkg -si

# yay (alternative)
git clone https://aur.archlinux.org/yay.git
cd yay && makepkg -si
```

### Install from AUR

Stable prebuilt binaries (`pacsea-bin`):
```bash
paru -S pacsea-bin     # or: yay -S pacsea-bin
```

Latest development snapshot (`pacsea-git`):
```bash
paru -S pacsea-git     # or: yay -S pacsea-git
```

Upgrade later:
```bash
paru -Syu              # or: yay -Syu
```

Run (AUR installs):
```bash
pacsea                 # default command when installed from AUR
```

### Build from source

1) Install Rust toolchain
```bash
sudo pacman -S rustup && rustup default stable
```

2) Clone and build
```bash
git clone https://github.com/Firstp1ck/Pacsea
cd Pacsea
cargo build --release
```

3) Run
```bash
./target/release/Pacsea
# Dev mode: cargo run
```

### Wayland/X11 clipboard support

The PKGBUILD viewer includes a “Check Package Build” button that copies the PKGBUILD to your clipboard with a configurable safety suffix.

- Wayland: install `wl-clipboard` (provides `wl-copy`)
- X11: install `xclip`

If neither is installed, Pacsea will show a non-fatal notice instead of copying.

### Verify and first run

Run Pacsea and open the help overlay:
```bash
pacsea            # AUR installs
# or, from a local source build:
./target/release/Pacsea
# Press F1 or ? to open Help
```

Optional safe demo mode:
```bash
pacsea --dry-run  # AUR installs; no installs are performed
# or: ./target/release/Pacsea --dry-run
```

Config initialization:
- On first run, Pacsea creates `$XDG_CONFIG_HOME/pacsea/pacsea.conf` (fallback `~/.config/pacsea/pacsea.conf`).
- During development, a repo `config/pacsea.conf` takes precedence.

### Uninstall

Using your AUR helper:
```bash
paru -Rns pacsea-bin    # or: yay -Rns pacsea-bin
# For git package: paru -Rns pacsea-git
```

Manual build artifacts:
- If built from source, remove the cloned repo directory. No system-wide files are installed unless you packaged it yourself.