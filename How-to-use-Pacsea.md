
A practical, step‑by‑step guide for getting productive with Pacsea’s keyboard‑first TUI on Arch Linux.

### 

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
- **Preflight modal**: By default, Pacsea shows a Preflight confirmation modal (unless `skip_preflight = true` in `settings.conf`). This allows you to:
  - Inspect dependencies and files that will be installed/removed
  - Review config conflicts
  - **For AUR packages**: Press S to run security scans before installing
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

## Security scans for AUR packages

Pacsea includes a comprehensive security scanning workflow for AUR packages:

**Available scanners**:
- **ClamAV**: Antivirus scanning for malware
- **Trivy**: Filesystem vulnerability scanning
- **Semgrep**: Static analysis checks
- **ShellCheck**: Linting for PKGBUILD and .install scripts
- **VirusTotal**: Hash lookups (requires API key configuration)
- **Custom patterns**: Suspicious pattern scanning
- **aur-sleuth**: LLM-based audit tool

**How to use**:
1. Queue AUR packages for installation
2. Press Enter to open the Preflight confirmation dialog
3. Press **S** to open the Scan Configuration modal
4. Toggle scanners on/off with Space
5. Press Enter to run selected scans
6. Review the comprehensive scan summary showing:
   - Infections found (ClamAV)
   - Vulnerabilities by severity (Trivy)
   - Semgrep findings count
   - VirusTotal statistics
   - ShellCheck results
   - Custom pattern matches
   - aur-sleuth audit results

**VirusTotal API Setup**: Configure your VirusTotal API key directly from the Optional Deps modal. Press Enter on the "Security: VirusTotal API" entry to open the API key page, then paste and save your key.

## TUI Optional Deps

Options → "Optional Deps" opens a dedicated view to install and verify recommended helper tools:

**Features**:
- Environment-aware defaults (detects Wayland/X11, desktop environment, distro)
- Desktop-aware preferences (e.g., GNOME Terminal on GNOME, Klipper on KDE)
- Shows installation status for each tool
- Press Enter on any entry to install missing packages
- Categories include:
  - Editors (nvim, vim, helix, emacs/emacsclient, nano)
  - Terminals (alacritty, kitty, ghostty, xterm, gnome-terminal, konsole, xfce4-terminal, tilix, mate-terminal)
  - Clipboard utilities (wl-clipboard for Wayland, xclip for X11)
  - Mirror updaters (reflector, pacman-mirrors, eos-rankmirrors, cachyos-rate-mirrors)
  - AUR helpers (paru, yay)
  - Security utilities (ClamAV, Trivy, Semgrep, ShellCheck, VirusTotal API setup, aur-sleuth)
  - Package downgrade (downgrade)

The modal blocks main UI interactions to prevent accidental clicks/keys while configuring.

## System update dialog

Options → "Update System" opens a checklist to run common maintenance actions in a terminal:
- Update Arch mirrors (optionally pick a country, distro-aware tool selection)
- Update system packages (sudo pacman -Syu)
- Update AUR packages (paru/yay)
- Clear pacman and AUR caches

**Distro-aware behavior**: Pacsea automatically detects your distribution and uses the appropriate mirror tool:
- **Manjaro**: Uses `pacman-mirrors`
- **EndeavourOS**: Uses `eos-rankmirrors`
- **CachyOS**: Uses `cachyos-rate-mirrors`
- **Standard Arch**: Uses `reflector`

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

- Options → "Arch Linux News" shows the latest items. Titles with "critical" or "require(s) manual intervention" are highlighted; Enter opens the link.
- **News actions**: Press `r` to mark an item as read, `CTRL+R` to mark all as read
- At startup, if there is news dated today (UTC), the News popup opens automatically; otherwise a toast indicates no news.
- A compact AUR/Arch status indicator shows whether services are operational or have incidents today.

---

## Panels visibility and persistence

Panels dropdown:
- Quickly hide/show the Recent pane, the Install/Remove pane, and the Keybinds footer.
- Your choices persist in `settings.conf` (`show_recent_pane`, `show_install_pane`, `show_keybinds_footer`) and are restored on next run.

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
- Normal mode: `h`/`l` to extend select, `d` to delete, `j`/`k` to move list selection, `Shift+Del` to clear
- Normal mode menus: `Shift+C` (Config), `Shift+O` (Options), `Shift+P` (Panels)
- Normal mode actions: `Shift+S` (open Arch status), `Shift+I` (import packages), `Shift+E` (export Install list)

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
- Show/Hide PKGBUILD: Mouse left‑click on label or `CTRL+X`; Esc closes
- Copy PKGBUILD: Click "Copy PKGBUILD" button (requires `wl-clipboard` on Wayland or `xclip` on X11)

For a complete, always‑current keybindings table, see the README's Keybindings section.

---

## CLI Commands

Pacsea supports powerful command-line operations, allowing you to manage packages without launching the TUI.

### Search packages
```bash
pacsea -s <query>          # or: pacsea --search <query>
```
Searches for packages in both official repositories and AUR, then exits.

### Install packages
```bash
pacsea -i <package1> <package2>          # or: pacsea --install <package1> <package2>
pacsea -I <filename.txt>                 # Install from file (supports comments with #)
```
Installs packages directly from the command line. Supports both official and AUR packages. The `-I` flag reads package names from a file (one per line, comments with `#` are ignored).

### Remove packages
```bash
pacsea -r <package1> <package2>          # or: pacsea --remove <package1> <package2>
```
Removes packages with a confirmation prompt. After removal, shows any remaining config directories in `$HOME` and `$HOME/.config`.

### System update
```bash
pacsea -u          # or: pacsea --update
```
Updates both official packages (`sudo pacman -Syyu`) and AUR packages (via `paru` or `yay`). Results are logged to `~/.config/pacsea/logs/update.log`.

### List installed packages
```bash
pacsea -l                    # Explicitly installed (default)
pacsea -l --exp              # Explicitly installed
pacsea -l --imp              # Implicitly installed
pacsea -l --all              # All installed packages
```
Lists installed packages to stdout, one per line.

### Arch News
```bash
pacsea -n                    # All news (default)
pacsea -n --unread           # Unread news only
pacsea -n --read             # Read news only
pacsea -n --all              # All news
```
Displays Arch Linux news items with date, title, and URL. Outputs a link to the website at the end.

### Clear cache
```bash
pacsea --clear-cache
```
Removes all cache files (dependencies, files, services, sandbox, details) and exits.

### Getting help
For a complete list of all available options and flags, run:
```bash
pacsea --help
```

> **Note**: All CLI commands exit after completion and don't launch the TUI interface.