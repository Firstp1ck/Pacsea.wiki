## How to use Pacsea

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

For a complete, always‑current keybindings table, see the README’s Keybindings section.