# Configuration Overview

All user configuration for `wallpaper-engine-hotswap` (`we-gallery`) is defined in a single [TOML](https://toml.io/) file.

---

## 📂 Configuration Path & Resolution Order

When `we-gallery` launches or checks for settings changes, it resolves the configuration file location according to the following priority:

| Priority | Path | Description |
| :--- | :--- | :--- |
| **1 (Highest)** | `$env:XDG_CONFIG_HOME\we-gallery\config.toml` | Used if the `XDG_CONFIG_HOME` environment variable is defined. |
| **2 (Standard)**| `%USERPROFILE%\.config\we-gallery\config.toml` | Standard user profile `.config` directory (e.g., `C:\Users\<Username>\.config\we-gallery\config.toml`). |
| **3 (Fallback)**| `%APPDATA%\we-gallery\config.toml` | Standard Windows Roaming AppData path. |

### 🔄 Automatic Legacy Migration
If `config.toml` does not yet exist in your `.config` directory, but exists at the legacy `%APPDATA%\we-gallery\config.toml` path, `we-gallery` will **automatically migrate** your existing configuration into `~/.config/we-gallery/config.toml` on startup without losing any of your settings or exclusions.

If no configuration file is found anywhere, `we-gallery` creates a fresh default `config.toml` populated with the default settings.

---

## ⚡ Live Hot-Reloading

`we-gallery` continuously monitors the modification timestamp (`mtime`) of `config.toml`. 

- **Instant Updates**: Whenever you save edits in your text editor (e.g. Notepad, VS Code, Neovim), the application detects the change on the very next render frame and re-reads the file immediately.
- **No Restart Required**: You can tweak colors, dimensions, shear angles, UI toggles, hotkeys, and excluded lists in real time while browsing wallpapers.
- **Manual Force Reload**: You can also force a complete disk reload and re-scan of all Steam Workshop items at any time by pressing **`F5`** or **`Ctrl + R`** while the gallery is open.

---

## 🔍 Flexible Boolean Value Parsing

To prevent configuration errors caused by differing personal syntax habits, all boolean fields in `[ui]` and `[behavior]` support flexible input types:

| Supported Format | Values Parsed as `true` | Values Parsed as `false` |
| :--- | :--- | :--- |
| **Native Booleans** | `true` | `false` |
| **Integers / Numbers** | `1`, `2`, `> 0` | `0` |
| **Quoted Strings** | `"true"`, `"yes"`, `"1"`, `"on"`, `"enable"`, `"enabled"` | `"false"`, `"no"`, `"0"`, `"off"`, `"disable"`, `"disabled"` |

For example, all of the following are completely valid:
```toml
[ui]
show_top_bar = true
show_hint_bar = "false"
show_selection_border = "yes"
close_on_focus_loss = 1
tint_excluded = "off"
```

---

## 🐛 Diagnostic & Debug Logging

If you encounter an issue or want to inspect how hotkeys and workshop items are resolved:
- Log file location: **`~/.config/we-gallery/debug.log`**
- Logs include:
  - Detected Steam installation and workshop folder paths.
  - Active monitors, resolution, and refresh rate detection.
  - Hotkey registration and Win32 error codes (if any conflict occurs).
  - Parser errors or warnings in `config.toml`.
  - Number of scanned wallpapers and filtered assets.
