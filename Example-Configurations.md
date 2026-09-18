# Example Configurations

Below are several ready-to-use configuration templates for different tastes and hardware setups. You can paste any of these directly into your `~/.config/we-gallery/config.toml`.

---

## 🌸 1. Daily Driver (Rosé Pine Moon + Hyper Key)

The default aesthetic with leaning parallelogram cards, soft bloom, and a Hyper key (`Ctrl+Shift+Win+Alt+Up`) trigger:

```toml
[theme]
preset = "rose-pine-moon"

[style]
card_width           = 300
card_height          = 533
card_shear           = 0.21
border_glow          = true
glow_radius          = 8.0
motion_blur          = true
motion_blur_strength = 1.0

[ui]
show_top_bar            = true
show_monitor_tabs       = true
show_title              = true
show_hint_bar           = true
show_selection_border   = true
close_on_backdrop_click = true
close_on_focus_loss     = true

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

[keybinds]
toggle_gallery   = "hyper+up"
apply_wallpaper  = "return"
apply_to_all     = "ctrl+return"
close            = "escape"
switch_monitor   = "tab"
toggle_exclude   = "x"
toggle_hidden    = "h"
open_in_explorer = "e"
reload_config    = "f5"

[behavior]
follow_cursor            = true
show_excluded            = false
include_default_projects = false
```

---

## 🕶️ 2. The Minimalist (Zen Cards Only)

Hides all headers and footers, removes card slant, darkens background backdrop, and presents only clean wallpaper posters:

```toml
[theme]
preset = "rose-pine-moon"

[style]
card_width           = 360
card_height          = 640
card_shear           = 0.0     # Traditional upright rectangular cards
border_width         = 1.5
dim_unselected       = 0.25    # Dim unselected cards heavily
backdrop_opacity     = 0.85    # Dark focus backdrop
border_glow          = false   # Crisp outline without bloom
motion_blur          = false

[ui]
show_top_bar            = false   # No header bar
show_hint_bar           = false   # No bottom hint bar
show_selection_border   = true
close_on_backdrop_click = true
close_on_focus_loss     = true

[keybinds]
toggle_gallery   = "ctrl+alt+g"
apply_wallpaper  = "return"
apply_to_all     = "ctrl+return"
close            = "escape"

[behavior]
follow_cursor            = true
include_default_projects = false
```

---

## ⚡ 3. Cyberpunk Tokyo Night (High Motion & Neon Bloom)

Vibrant purple/cyan palette with maximum motion blur and aggressive neon glow:

```toml
[theme]
preset = "tokyo-night"

[style]
accent_color         = "#bb9af7"
highlight_color      = "#7aa2f7"
card_width           = 320
card_height          = 540
card_shear           = 0.24    # Aggressive dynamic slant
border_glow          = true
glow_radius          = 14.0    # Massive neon aura
motion_blur          = true
motion_blur_strength = 1.8     # Dramatic cinematic streaks

[ui]
show_top_bar            = true
show_monitor_tabs       = true
show_title              = true
show_hint_bar           = true
show_selection_border   = true
close_on_backdrop_click = true
close_on_focus_loss     = true

hint_bar_items = [
    "scroll",
    "apply:Execute",
    "all:Broadcast All",
    "explorer:Dir",
    "close:Abort",
]

[keybinds]
toggle_gallery   = "win+alt+w"
apply_wallpaper  = "return"
apply_to_all     = "ctrl+return"
close            = "escape"

[behavior]
follow_cursor            = true
include_default_projects = false
```

---

## ❄️ 4. Arctic Nord (Clean & Muted)

Calm, cool pastel tones with vertical upright cards and subtle dimming:

```toml
[theme]
preset = "nord"

[style]
card_width           = 320
card_height          = 500
card_shear           = 0.0     # Flat upright cards
border_width         = 2.0
dim_unselected       = 0.50
backdrop_opacity     = 0.65
border_glow          = true
glow_radius          = 6.0
motion_blur          = true
motion_blur_strength = 0.8

[ui]
show_top_bar            = true
show_monitor_tabs       = true
show_title              = true
show_hint_bar           = true
show_selection_border   = true

hint_bar_items = [
    "scroll",
    "apply",
    "all",
    "monitor",
    "reload",
    "close",
]

[keybinds]
toggle_gallery   = "ctrl+alt+w"
apply_wallpaper  = "return"
apply_to_all     = "ctrl+return"
close            = "escape"

[behavior]
follow_cursor            = true
include_default_projects = false
```

---

## 🖥️ 5. Dual-Monitor Setup (Landscape + Portrait)

Tailored for a horizontal primary display (`Monitor0`) and a vertical secondary display (`Monitor1`), using Layer 2 disabled lists to prevent portrait wallpapers from appearing on the landscape display:

```toml
[theme]
preset = "rose-pine-moon"

[style]
card_width  = 300
card_height = 533
card_shear  = 0.20

[ui]
show_top_bar      = true
show_monitor_tabs = true
show_title        = true
show_hint_bar     = true

[keybinds]
toggle_gallery   = "hyper+up"
switch_monitor   = "tab"
apply_wallpaper  = "return"
apply_to_all     = "ctrl+return"
close            = "escape"
toggle_exclude   = "x"
toggle_hidden    = "h"
open_in_explorer = "e"

[behavior]
follow_cursor            = true
show_excluded            = false
include_default_projects = false

# Layer 1: Soft-hidden (press 'h' to reveal)
[excluded_wallpapers]
Monitor0 = ["nsfw_item_1", "nsfw_item_2"]
Monitor1 = ["nsfw_item_1", "nsfw_item_2"]

# Layer 2: Permanently disabled (NEVER visible)
[disabled_wallpapers]
# Hide portrait-only wallpapers on the landscape monitor
Monitor0 = [
    "Clochard_Portrait_Custom",
    "Mobile_9_16_Artwork",
]
# Hide 32:9 or 21:9 ultrawide wallpapers on the portrait monitor
Monitor1 = [
    "Ultrawide_Panoramic_City",
]
```
