## Configuration

Configure Pacsea’s theme, layout, behavior, and keybindings through a simple `key = value` file. This page documents locations, precedence, live‑reload, diagnostics, keys, and examples.

### Locations and precedence
- Primary: `$XDG_CONFIG_HOME/pacsea/pacsea.conf` (fallback: `~/.config/pacsea/pacsea.conf`)
- Development preference: repo `config/pacsea.conf` is preferred while running with `cargo run`
- On first run, Pacsea creates a config and appends any missing known keys non‑destructively

### Format
- Lines: `key = value`
- Comments: lines starting with `#` or `//`
- Colors: `#RRGGBB` or `R,G,B` (0‑255), e.g. `text_primary = 205,214,244`
- Modifiers for keybindings: `SUPER`, `CTRL`, `SHIFT`, `ALT`

### Live reload
- Press `Ctrl+R` to reload `pacsea.conf` at runtime

### Validation and diagnostics
The loader reports precise issues with line numbers and suggestions:
- Unknown keys with did‑you‑mean hints
- Missing required theme keys (preferred names listed)
- Missing `=` or missing key before `=`
- Duplicate keys
- Invalid color values

### Application settings
- `layout_left_pct`, `layout_center_pct`, `layout_right_pct` — middle row pane widths; must sum to 100
- `app_dry_run_default` — `true`/`false`; default dry‑run behavior at startup
- `sort_mode` — `alphabetical` | `aur_popularity` | `best_matches`
- `show_recent_pane`, `show_install_pane`, `show_keybinds_footer` — pane/footer visibility
- `clipboard_suffix` — text appended when copying PKGBUILD from the viewer

### Sorting persistence
When you change sorting from the UI, Pacsea persists `sort_mode` back to `pacsea.conf`, preserving comments.

### Pane visibility persistence
Toggling the Recent/Install panes or the Keybinds footer from the UI persists `show_recent_pane`, `show_install_pane`, `show_keybinds_footer` to `pacsea.conf`.

### Keybindings

Format examples:
```ini
keybind_help = F1
keybind_reload_theme = CTRL+R
keybind_exit = CTRL+Q
keybind_show_pkgbuild = CTRL+X
```

Defaults (comprehensive):
```ini
# GLOBAL — App
keybind_help = F1
# Alternative help shortcut
keybind_help = ?
keybind_reload_theme = CTRL+R
keybind_exit = CTRL+Q
keybind_show_pkgbuild = CTRL+X

# GLOBAL — Pane switching
keybind_pane_left = Left
keybind_pane_right = Right
keybind_pane_next = Tab

# GLOBAL — Sorting
keybind_change_sort = BackTab

# SEARCH — Navigation
keybind_search_move_up = Up
keybind_search_move_down = Down
keybind_search_page_up = PgUp
keybind_search_page_down = PgDn

# SEARCH — Actions
keybind_search_add = Space
keybind_search_install = Enter

# SEARCH — Focus/Edit
keybind_search_focus_left = Left
keybind_search_focus_right = Right
keybind_search_backspace = Backspace

# SEARCH — Normal Mode (Focused Search Window)
keybind_search_normal_toggle = Esc
keybind_search_normal_insert = i
keybind_search_normal_select_left = h
keybind_search_normal_select_right = l
keybind_search_normal_delete = d

# RECENT — Navigation
keybind_recent_move_up = k
keybind_recent_move_down = j

# RECENT — Actions
keybind_recent_use = Enter
keybind_recent_add = Space
keybind_recent_remove = d
keybind_recent_remove = Del

# RECENT — Find/Focus
keybind_recent_find = /
keybind_recent_to_search = Esc
keybind_recent_focus_right = Right

# INSTALL — Navigation
keybind_install_move_up = k
keybind_install_move_down = j

# INSTALL — Actions
keybind_install_confirm = Enter
keybind_install_remove = Del
keybind_install_remove = d
keybind_install_clear = Shift+Del

# INSTALL — Find/Focus
keybind_install_find = /
keybind_install_to_search = Esc
keybind_install_focus_left = Left
```

Recognized aliases (compatibility):
- `keybind_help_overlay`, `keybind_reload`, `keybind_quit`, `keybind_pkgbuild`, `keybind_toggle_pkgbuild`, `keybind_sort`, `keybind_next_pane`, `keybind_switch_pane`, `recent_visible`, `install_visible`, `show_install_list`, `keybinds_visible`, `copy_suffix`, `results_sort`

### Theme keys

Preferred names (with legacy aliases in parentheses):
- Background: `background_base` (`base`, `background`), `background_mantle` (`mantle`), `background_crust` (`crust`)
- Surfaces: `surface_level1` (`surface1`, `surface_1`), `surface_level2` (`surface2`, `surface_2`)
- Overlays: `overlay_primary` (`overlay1`, `border_primary`), `overlay_secondary` (`overlay2`, `border_secondary`)
- Text: `text_primary` (`text`), `text_secondary` (`subtext0`), `text_tertiary` (`subtext1`)
- Accents/Semantics: `accent_interactive` (`sapphire`, `accent_info`), `accent_heading` (`mauve`, `accent_primary`), `accent_emphasis` (`lavender`, `accent_border`), `semantic_success` (`green`), `semantic_warning` (`yellow`), `semantic_error` (`red`)

Example theme block:
```ini
background_base = #1e1e2e
background_mantle = #181825
background_crust = #11111b
surface_level1 = #45475a
surface_level2 = #585b70
overlay_primary = #7f849c
overlay_secondary = #9399b2
text_primary = #cdd6f4
text_secondary = 166,173,200
text_tertiary = #bac2de
accent_interactive = #74c7ec
accent_heading = #cba6f7
accent_emphasis = #b4befe
semantic_success = #a6e3a1
semantic_warning = #f9e2af
semantic_error   = #f38ba8
```

### Persistence and auto‑append
On startup, Pacsea appends any missing known keys to `pacsea.conf` (non‑destructive) so you always have a complete, self‑documenting config.

### Troubleshooting configuration
- If you see an alert about unknown/missing/duplicate keys, check the reported line numbers and fix the entries.
- If pane widths don’t add up to 100, Pacsea falls back to defaults at runtime.
- Colors must be `#RRGGBB` or `R,G,B` (0‑255). Invalid values are reported.