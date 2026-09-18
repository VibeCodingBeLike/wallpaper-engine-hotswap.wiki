# User Interface Configuration

The `[ui]` section controls which interface components are rendered on screen, how mouse clicks interact with the overlay, and what appears on the bottom keyboard shortcut hint bar.

---

## 🎛️ Header Bar Toggles

The top header bar displays information and clickable controls:

```toml
[ui]
show_top_bar       = true  # Master switch: set false to completely hide top header
show_monitor_tabs  = true  # Clickable monitor buttons (e.g. "Monitor 0", "Monitor 1")
show_title         = true  # Center pill displaying the active wallpaper's title
show_hidden_button = true  # Eye button to toggle visibility of soft-hidden wallpapers
show_close_button  = true  # "X" button to dismiss the gallery
```

### Options Description

- **`show_top_bar`** *(Boolean, Default: `true`)*
  - Master toggle. If set to `false`, the entire top navigation bar is omitted, yielding an ultra-clean card-only display.
- **`show_monitor_tabs`** *(Boolean, Default: `true`)*
  - Displays monitor pills on the top left. Clicking a tab switches active monitor target immediately.
- **`show_title`** *(Boolean, Default: `true`)*
  - Shows the title of the currently focused wallpaper in a floating pill at the top center.
- **`show_hidden_button`** *(Boolean, Default: `true`)*
  - Shows a toggle button on the top right allowing mouse users to show or hide Layer 1 excluded items.
- **`show_close_button`** *(Boolean, Default: `true`)*
  - Displays an "X" button on the top right to close the overlay.

---

## 🪟 Cards & Overlay Interaction

```toml
[ui]
show_selection_border   = true  # Draw border outline on active card
show_hidden_badge       = true  # Show "[HIDDEN]" badge on excluded cards
tint_excluded           = true  # Apply red/accent color tint to excluded cards
dim_unselected          = true  # Dim cards that are not currently focused
close_on_backdrop_click = true  # Close overlay when clicking outside cards
close_on_focus_loss     = true  # Close overlay when switching to another window
```

### Options Description

- **`show_selection_border`** *(Boolean, Default: `true`)*
  - Outlines the currently hovered/focused wallpaper card in the theme's accent color.
- **`show_hidden_badge`** *(Boolean, Default: `true`)*
  - When excluded wallpapers are revealed (with `h` or the eye button), displays a prominent pill badge reading `[HIDDEN]` in the corner of the card.
- **`tint_excluded`** *(Boolean, Default: `true`)*
  - Applies a semi-transparent colored overlay to soft-hidden cards to distinguish them at a glance.
- **`close_on_backdrop_click`** *(Boolean, Default: `true`)*
  - Dismisses the gallery window when clicking empty space outside preview cards and buttons.
- **`close_on_focus_loss`** *(Boolean, Default: `true`)*
  - Closes the gallery automatically whenever another window gains focus (e.g. Alt+Tab or taskbar click).

---

## ⌨️ Customizable Hint Bar (`hint_bar_items`)

The bottom hint bar informs you of available shortcuts. You have complete control over **which hints appear**, **in what order**, and **what label they display**.

```toml
[ui]
show_hint_bar = true

hint_bar_items = [
    "scroll",
    "apply",
    "all",
    "exclude",
    "hidden",
    "monitor",
    "explorer",
    "reload",
    "close",
]
```

### Supported Action Keywords

| Action Keyword | Aliases | Displayed Hotkey | Default Label | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`scroll`** | `navigate`, `left_right` | Dynamic (`left`/`right`) | `Scroll` | Card-by-card navigation |
| **`page`** | `page_scroll`, `page_left_right` | Dynamic (`page_left`/`page_right`) | `Page` | Fast 4-card jump scroll |
| **`jump`** | `first_last`, `home_end` | Dynamic (`first`/`last`) | `Jump` | Jump to first / last wallpaper |
| **`apply`** | `apply_wallpaper`, `enter` | Dynamic (`apply_wallpaper`) | `Apply` | Apply to active monitor |
| **`all`** | `apply_all`, `apply_to_all` | Dynamic (`apply_to_all`) | `All` | Apply across all monitors |
| **`exclude`** | `toggle_exclude` | Dynamic (`toggle_exclude`) | `Exclude` | Toggle soft-exclusion |
| **`hidden`** | `toggle_hidden` | Dynamic (`toggle_hidden`) | `Hidden` | Reveal soft-hidden cards |
| **`monitor`** | `switch_monitor` | Dynamic (`switch_monitor`) | `Monitor` | Switch target monitor |
| **`explorer`** | `open_in_explorer`, `folder` | Dynamic (`open_in_explorer`) | `Explorer` | Open folder in Explorer |
| **`reload`** | `reload_config` | Dynamic (`reload_config`) | `Reload` | Reload config and re-scan |
| **`close`** | `exit`, `escape` | Dynamic (`close`) | `Close` | Dismiss gallery |
| **`summon`** | `toggle`, `toggle_gallery` | Dynamic (`toggle_gallery`) | `Summon` | Global summon hotkey |

### Custom Labels (`"action:Custom Label"`)

You can override the displayed label for any action using the `action:Label` syntax:

```toml
[ui]
hint_bar_items = [
    "scroll",
    "apply:Set Active",
    "all:Apply to All Screens",
    "explorer:Open Folder",
    "reload:Refresh",
    "close:Dismiss",
]
```

### Omitting and Reordering

To hide hints you don't need, simply remove them from the array. For example, for a minimalist hint bar:

```toml
[ui]
hint_bar_items = [
    "apply",
    "all",
    "explorer:Folder",
    "close",
]
```
