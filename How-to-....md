## How to use Pacsea

A practical, step‑by‑step guide for getting productive with Pacsea’s keyboard‑first TUI on Arch Linux.

### Prerequisites
- Arch Linux (or derivative) with pacman
- For AUR features: `paru` or `yay` on PATH (auto‑detected)
- Optional: `wl-clipboard` (Wayland) or `xclip` (X11) for PKGBUILD clipboard

### Start the app
```bash
cargo run                # dev
./target/release/Pacsea  # release
./target/release/Pacsea --dry-run  # no changes are performed
```

When run for the first time, Pacsea will create a config at `$XDG_CONFIG_HOME/pacsea/pacsea.conf` (fallback `~/.config/pacsea/pacsea.conf`).

---

## Interface tour

Pacsea uses a three‑pane layout designed for speed:

- Results (left): unified search results from official repos and AUR
- Center utility pane: Recent searches, Install list, or Remove list
- Package Info (bottom): details for the currently focused selection

You can toggle panels via the “Panels ▾” dropdown (top‑right) and your choices persist in `pacsea.conf`.

Illustrations:
- Search and status view: `../Images/AppView_v0.3.0_noPKGBUILD.png`
- With PKGBUILD preview open: `../Images/AppView_v0.3.0_withPKGBUILD.png`
- Status/options strip: `../Images/Appview_v0.3.0_Status_Options.png`

---

## Quick start workflow

1) Start typing to search. With an empty query, Pacsea shows the official index (after the first refresh).
2) Use ↑/↓ or PageUp/PageDown to navigate results.
3) Press Space to add the selected package to the Install list.
4) Press Enter to install the selected (in Results) or all queued (in Install).
5) Use the Recent pane to reuse prior queries; Enter loads, Space quickly adds the first match.

Tips:
- Click the URL in Package Info to open it in your browser.
- Click “Show PKGBUILD” to open a side‑by‑side PKGBUILD preview; use Esc to close.

---

## Searching effectively

- Unified search: Pacsea queries both official repositories and the AUR.
- Debounced typing keeps search snappy.
- Prefetching: details for the first few results are prefetched to reduce latency in the Package Info pane.

Sorting and filters:
- Click “Sort ▾” in the Results title to switch between Best matches (relevance), AUR popularity, or Alphabetical (Pacman‑first).
- Toggle repo visibility by clicking badges: [AUR], [core], [extra], [multilib], [EOS].

Focused details:
- The Package Info pane reflects the selection in your currently focused pane (Results, Recent, or Install/Remove).

Find within lists:
- Recent pane and Install/Remove pane support in‑pane find with `/` then Enter=next, Esc=cancel.

---

## Queueing and installing

Add to queue:
- In Results, press Space to queue the selected package into the Install list.

Review the queue:
- Switch focus to the Install pane to see queued items with repo badges and AUR popularity when available.

Install behavior:
- Press Enter in the Install pane to confirm installing all queued packages.
- If any AUR package is present, Pacsea installs the whole queue via your AUR helper (prefers `paru`, falls back to `yay`).
- Otherwise, official packages are installed with `sudo pacman -S --needed --noconfirm`.
- In `--dry-run`, Pacsea prints the exact commands instead of making changes.

Install logging:
- A timestamped `install_log.txt` is written under the XDG state dir.

---

## Installed‑only and removal

Enable installed‑only mode:
- Options → “List installed packages”. The Results switch to installed packages only and the right pane becomes the Remove list.

Queue removals:
- Space adds the selected package to the Remove list. Enter in the Remove list opens a confirmation dialog.

Safety:
- Core packages show a prominent warning. `--dry-run` prints the planned command instead of executing it.

---

## System update dialog

Options → “Update System” opens a checklist to run common maintenance actions in a terminal:
- Update Arch mirrors (optionally pick a country)
- Update system packages (sudo pacman -Syu)
- Update AUR packages (paru/yay)
- Clear pacman and AUR caches

Use Space to toggle items and Enter to execute the selected actions.

---

## Package Info and PKGBUILD viewer

Package Info shows:
- Name, version, description, repo, URL
- AUR popularity (when available)
- Maintainer and metadata for AUR packages

PKGBUILD preview:
- Click “Show PKGBUILD” to open an inline preview. Use the mouse wheel to scroll; press Esc to close.
- AUR: `https://aur.archlinux.org/cgit/aur.git/plain/PKGBUILD?h=<name>`
- Official: Arch GitLab raw `PKGBUILD` (tries `main`, falls back to `master`)

Clipboard helper:
- Click “Check Package Build” to copy the PKGBUILD plus a configurable suffix reminding to review build scripts.

---

## News and status indicators

- Options → “Arch Linux News” shows the latest items. Titles with “critical” or “require(s) manual intervention” are highlighted; Enter opens the link.
- At startup, if there is news dated today (UTC), the News popup opens automatically; otherwise a toast indicates no news.
- A compact AUR/Arch status indicator shows whether services are operational or have incidents today.

---

## Panels visibility and persistence

Panels dropdown:
- Quickly hide/show the Recent pane, the Install/Remove pane, and the Keybinds footer.
- Your choices persist in `pacsea.conf` and are restored on next run.

---

## Keyboard and mouse essentials

Core navigation:
- Help overlay: F1 or `?`
- Switch panes: Tab / Shift+Tab, or ← / →
- Exit: Ctrl+C (Esc does not quit; it cancels/defocuses)

Search pane:
- Move selection: ↑ / ↓ / PageUp / PageDown
- Add to install: Space
- Install selected: Enter
- Toggle Normal/Insert: Esc / `i`
- Normal mode: `h`/`l` to extend select, `d` to delete, `j`/`k` to move list selection

Recent pane:
- Move: `j` / `k`, or ↑ / ↓
- Use query / Add first match: Enter / Space
- Find: `/`, Enter=next, Esc=cancel

Install pane:
- Move: `j` / `k`, or ↑ / ↓
- Confirm install all: Enter
- Remove selected / Clear all: `d` or Delete / Shift+Delete
- Find: `/`, Enter=next, Esc=cancel

Details & PKGBUILD:
- Open URL: Ctrl+Shift+left‑click on URL
- Show/Hide PKGBUILD: Mouse left‑click on label; Esc closes

For a complete, always‑current table, see the README’s Keybindings section.

---

## Configuration quick reference

Location (first match wins):
- `$XDG_CONFIG_HOME/pacsea/pacsea.conf` (fallback: `~/.config/pacsea/pacsea.conf`)
- During development, a repo `config/pacsea.conf` is preferred

Live reload:
- Press Ctrl+R to reload the config while the app is running.

Highlights:
- Layout: `layout_left_pct`, `layout_center_pct`, `layout_right_pct` must sum to 100
- Defaults: `app_dry_run_default`, `sort_mode`
- Visibility: `show_recent_pane`, `show_install_pane`, `show_keybinds_footer`
- Clipboard suffix for PKGBUILD copy: `clipboard_suffix`
- Keybindings: `keybind_*` entries to personalize your workflow

Validation:
- The loader reports precise issues with line numbers and suggestions for typos or invalid colors.

---

## Files Pacsea creates (XDG dirs)

- `official_index.json` — cache of official packages (XDG cache)
- `details_cache.json` — metadata used in Package Info (XDG cache)
- `recent_searches.json` — MRU search queries (XDG state)
- `install_list.json` — persisted install queue (XDG state)
- `install_log.txt` — install history (XDG state)
- `removed_packages.txt` — names of removed packages (XDG config)

XDG locations honor environment overrides.

---

## Troubleshooting

Official details are empty:
- Ensure `pacman` is installed and `LC_ALL=C pacman -Si <pkg>` prints the expected keys. Pacsea enforces `LC_ALL=C` for pacman calls.

AUR search errors:
- Check network connectivity and that AUR RPC is reachable.

Installs don’t start:
- Pacsea opens a terminal for commands. It tries common emulators in order: `alacritty`, `kitty`, `xterm`, `gnome-terminal`, `konsole`, `xfce4-terminal`, `tilix`, `mate-terminal`, then falls back to `bash`. Ensure at least one is installed and `sudo` works in your terminal.

---

## FAQ

Can I use Pacsea without an AUR helper?
- Yes. Official repo installs work via `sudo pacman`. AUR operations require `paru` or `yay`.

Does Esc quit the app?
- No. Use Ctrl+C (or your configured exit key). Esc cancels dialogs or toggles modes.

How do I reset the theme or settings?
- Delete or edit `pacsea.conf`. Pacsea appends missing keys on startup without clobbering comments.

Where is the full list of keybindings?
- Press F1 or `?` in‑app, and see the README’s Keybindings section for the complete table.

---

## See also

- README: overview, full keybindings, configuration details
- Home (Wiki): installation links, quick start, and roadmap