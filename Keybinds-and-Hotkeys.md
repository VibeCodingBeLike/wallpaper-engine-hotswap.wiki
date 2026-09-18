# Keybinds & Hotkeys Configuration

The `[keybinds]` section configures both the system-wide global summon shortcut and in-app navigation keys.

---

## 🌐 Global Summon Hotkey (`toggle_gallery`)

`toggle_gallery` registers a system-wide hotkey using the Windows `RegisterHotKey` API. When pressed, `we-gallery` will instantly appear on your active screen without interrupting other fullscreen games or applications.

```toml
[keybinds]
toggle_gallery = "hyper+up"   # Example: Hyper + Up Arrow
# toggle_gallery = "ctrl+alt+g" # Example: Classic Ctrl + Alt + G
# toggle_gallery = "win+alt+w"  # Example: Windows + Alt + W
```

### Supported Modifiers

Modifiers can be combined in any order with `+`:

| Modifier | Accepted Names | Notes |
| :--- | :--- | :--- |
| **Hyper** | `hyper` | Special compound modifier representing **`Ctrl + Shift + Win + Alt`** pressed simultaneously. Ideal for users of keyboard layers (QMK/VIA/Kanata/KMonad). |
| **Control** | `ctrl`, `control` | Windows Control key. |
| **Alt** | `alt` | Windows Alt key. |
| **Shift** | `shift` | Windows Shift key. |
| **Windows / Super** | `win`, `super`, `windows` | Windows logo key. |

---

## 🎮 In-App Navigation & Actions

All in-app actions can be rebound to any key combination:

```toml
[keybinds]
# Wallpaper Application
apply_wallpaper  = "return"       # Apply to current monitor and close
apply_to_all     = "ctrl+return"  # Apply to ALL connected monitors and close
close            = "escape"       # Smooth fade-out and dismiss

# Navigation
left             = "left"         # Scroll 1 card left (Arrow Left)
right            = "right"        # Scroll 1 card right (Arrow Right)
page_left        = "pageup"       # Fast jump scroll 4 cards left
page_right       = "pagedown"     # Fast jump scroll 4 cards right
first            = "home"         # Jump to first wallpaper
last             = "end"          # Jump to last wallpaper
switch_monitor   = "tab"          # Switch active monitor target

# Management & Tools
toggle_exclude   = "x"            # Toggle soft-exclusion on selected card
toggle_hidden    = "h"            # Reveal / conceal soft-hidden cards
open_in_explorer = "e"            # Open wallpaper folder in Windows Explorer
reload_config    = "f5"           # Force re-read config.toml and re-scan Workshop
```

> [!TIP]
> In addition to `reload_config`, **`Ctrl + R`** is permanently wired as an alternate reload hotkey.

---

## 🔤 Recognized Key Names

You can bind any of the following key names:

### Special & Navigation Keys
- `escape` (or `esc`)
- `return` (or `enter`)
- `space`
- `tab`
- `backspace` (or `back`)
- `delete` (or `del`)
- `insert` (or `ins`)
- `home`
- `end`
- `pageup` (or `page_up`, `pgup`)
- `pagedown` (or `page_down`, `pgdn`)
- `up` (or `arrowup`, `arrow_up`)
- `down` (or `arrowdown`, `arrow_down`)
- `left` (or `arrowleft`, `arrow_left`)
- `right` (or `arrowright`, `arrow_right`)

### Alphanumeric & Function Keys
- Letters: `a` through `z` (case-insensitive)
- Numbers: `0` through `9`
- Function keys: `f1` through `f24`

---

## 🖱️ Mouse Controls

| Mouse Action | Effect |
| :--- | :--- |
| **Mouse Wheel** | Fluid momentum scroll with frame-rate independent exponential velocity decay. |
| **Left Click (on card)** | **Instant Apply**: Immediately applies the clicked wallpaper to the active monitor and closes the gallery. |
| **Left Click (on monitor tab)** | Switches active target monitor. |
| **Left Click (on eye button)** | Toggles visibility of soft-hidden wallpapers. |
| **Left Click (on backdrop)** | Closes gallery if `close_on_backdrop_click = true`. |
