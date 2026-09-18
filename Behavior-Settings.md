# Behavior Settings Configuration

The `[behavior]` section configures runtime display logic, monitor positioning, and wallpaper filtering.

---

## ⚙️ Configuration Reference

```toml
[behavior]
follow_cursor            = true   # Open gallery on monitor where mouse currently resides
show_excluded            = false  # Initial visibility of soft-hidden wallpapers on launch
include_default_projects = false  # Filter out stock Wallpaper Engine demo wallpapers
```

---

## 🖥️ Multi-Monitor Tracking (`follow_cursor`)

- **Default**: `true`
- **Options**: `true` / `false`

When `follow_cursor = true`:
1. Whenever you press your global summon hotkey (`toggle_gallery`), `we-gallery` queries the Win32 cursor position across all connected displays.
2. The overlay instantly opens on the physical monitor where your mouse is currently pointing.
3. The active monitor tab is set to match that monitor.

When `follow_cursor = false`:
The overlay will always open on the primary display (Monitor 0) or retain the last manually selected monitor index.

---

## 👁️ Soft-Hidden Initial State (`show_excluded`)

- **Default**: `false`
- **Options**: `true` / `false`

Controls whether wallpapers in your `[excluded_wallpapers]` list (Layer 1) are shown or hidden when the application starts:
- **`false`** *(Recommended)*: Soft-hidden wallpapers are concealed on launch. You can reveal them on demand by pressing **`h`** (or clicking the eye button in the top bar).
- **`true`**: Soft-hidden wallpapers are visible immediately upon opening the gallery, marked with `[HIDDEN]` pill badges.

> [!NOTE]
> When you press **`h`** while browsing, `we-gallery` toggles this setting and automatically persists the updated value to `config.toml`.

---

## 🚫 Stock Projects Filter (`include_default_projects`)

- **Default**: `true`
- **Options**: `true` / `false`

Wallpaper Engine ships with several built-in default/demo wallpapers located in:
`steamapps/common/wallpaper_engine/projects/defaultprojects/`
*(e.g., "Fantastic Car", "Deep Space", "Neon Sunset", "Techno", etc.)*

- **`true`**: Scans and displays both built-in default projects and your subscribed Steam Workshop wallpapers.
- **`false`**: **Completely filters out all built-in stock projects**. The gallery will only display your personal Steam Workshop subscriptions.
