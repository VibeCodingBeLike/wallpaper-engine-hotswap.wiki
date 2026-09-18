# Welcome to the Wallpaper Engine Hotswap Wiki

**Wallpaper Engine Hotswap (`we-gallery`)** is a lightning-fast, zero-overhead companion overlay for [Wallpaper Engine](https://www.wallpaperengine.io/). It lets you instantly preview, browse, and hot-swap your installed Steam Workshop wallpapers across all monitors using customizable hotkeys, fluid momentum scrolling, and a polished aesthetic.

This wiki provides comprehensive documentation for configuring every feature and parameter supported by the application.

---

## 📑 Wiki Contents

1. **[[Configuration Overview|Configuration-Overview]]**
   - Config file location, resolution priority, and directory structure.
   - Automatic live hot-reloading (apply changes without restart).
   - TOML syntax guidelines and flexible boolean values.
   - Legacy configuration migration.

2. **[[Theme & Styling (`[theme]` & `[style]`)|Theme-and-Styling]]**
   - Built-in color presets (`rose-pine-moon`, `catppuccin-mocha`, `tokyo-night`, `nord`, etc.).
   - Custom hexadecimal color overrides (accent, surface, background, text, borders).
   - Card dimensions, aspect ratios, and parallelogram shear angle (`card_shear`).
   - Neon bloom selection aura (`border_glow`, `glow_radius`).
   - ReelSmart-style directional motion blur (`motion_blur`, `motion_blur_strength`).

3. **[[User Interface (`[ui]`)|User-Interface]]**
   - Top header bar toggles (monitor tabs, wallpaper titles, action buttons).
   - Card presentation options (selection borders, exclusion badges, unselected card dimming).
   - Focus and click behavior (`close_on_backdrop_click`, `close_on_focus_loss`).
   - **Customizable Hint Bar (`hint_bar_items`)**: Keywords, custom labels, and item ordering.

4. **[[Keybinds & Hotkeys (`[keybinds]`)|Keybinds-and-Hotkeys]]**
   - System-wide global summon hotkey (`toggle_gallery`) with Win32 `RegisterHotKey`.
   - In-app navigation, rapid scrolling, jump keys, and monitor cycling.
   - Modifier keys supported: `Ctrl`, `Alt`, `Shift`, `Win` / `Super`, and `Hyper`.
   - Complete list of recognized key names and virtual key codes.

5. **[[Behavior Settings (`[behavior]`)|Behavior-Settings]]**
   - Multi-monitor cursor tracking (`follow_cursor`).
   - Initial visibility state of excluded wallpapers (`show_excluded`).
   - Stock demo project filtering (`include_default_projects`).

6. **[[Dual-Layer Hiding System (`[excluded_wallpapers]` & `[disabled_wallpapers]`)|Dual-Layer-Hiding]]**
   - Understanding **Layer 1 (Soft-Hidden)**: In-app toggling (`x`) and reveal (`h`) for NSFW or situational wallpapers.
   - Understanding **Layer 2 (Permanently Disabled)**: Config-only hard blocking for incompatible aspect ratios or broken wallpapers.
   - Per-monitor configurations and global wildcards (`"global"` / `"*"`).

7. **[[Example Configurations|Example-Configurations]]**
   - Pre-made configuration files: Minimalist, Cyberpunk Tokyo Night, Vertical / Portrait Monitors, and Ultrawide Setups.

---

## 🚀 Quick Start

If you are new to configuring `we-gallery`, simply open your configuration file:

```powershell
notepad $HOME\.config\we-gallery\config.toml
```

Whenever you save changes in `config.toml`, `we-gallery` reloads the settings immediately in real time—no restart needed!
