# Dual-Layer Hiding System

`we-gallery` implements a **two-layer filtering architecture** designed to cleanly separate situational/sensitive wallpapers (such as NSFW content) from permanently incompatible wallpapers (such as portrait items on landscape monitors or broken assets).

---

## 📊 Quick Comparison

| Feature | Layer 1: Soft-Hidden | Layer 2: Permanently Disabled |
| :--- | :--- | :--- |
| **Config Table** | `[excluded_wallpapers]` | `[disabled_wallpapers]` *(or `[blacklist]`)* |
| **In-App Control** | Press **`x`** on any card to toggle | **Config file only** (cannot be toggled in-app) |
| **Reveal with `h`?** | **Yes** (reveals with `[HIDDEN]` badge) | **No** (never displayed under any circumstances) |
| **Scope** | Per-monitor (`Monitor0`, `Monitor1`) | Per-monitor **plus** global wildcards (`global`, `*`) |
| **Ideal Use Cases** | NSFW wallpapers, temporary clutter, situational favorites | Portrait wallpapers on horizontal monitors, broken files |

---

## 🙈 Layer 1: Soft-Hidden (`[excluded_wallpapers]`)

Wallpapers in this category are hidden during everyday browsing, but remain easily accessible whenever you want to see them.

### In-App Controls
- **Toggle Exclusion**: Highlight any wallpaper and press **`x`**. The wallpaper is immediately added to the exclusion list for the active monitor and disappears from view.
- **Reveal Hidden**: Press **`h`** (or click the eye icon in the top bar). Soft-hidden wallpapers reappear, marked with a prominent `[HIDDEN]` pill badge and a subtle colored tint.
- Pressing **`x`** again on a revealed item restores it to normal visibility.

### Configuration Format
```toml
[excluded_wallpapers]
Monitor0 = [
    "3377869625",  # Steam Workshop ID
    "3515304526",
]
Monitor1 = [
    "3113731428",
    "3383063756",
]
```

---

## 🚫 Layer 2: Permanently Disabled (`[disabled_wallpapers]`)

Wallpapers in this category are completely stripped out by the scanner pipeline. They are **never loaded into memory** and **never rendered**, even when pressing `h`.

### Why Use Layer 2?
1. **Aspect Ratio Incompatibilities**: If you have a vertical (portrait) monitor alongside landscape monitors, portrait wallpapers look distorted or heavily cropped on landscape displays. You can permanently disable them on `Monitor0` while leaving them active on `Monitor1`.
2. **Corrupted or Broken Items**: If Steam fails to cleanly delete a workshop item or its files are corrupted, you can permanently disable it globally.

### Configuration Format & Global Wildcards

You can disable wallpapers per-monitor or across all connected displays using `global` or `*`:

```toml
[disabled_wallpapers]
# Permanently hidden only on horizontal display (Monitor 0)
Monitor0 = [
    "Clochard_Portrait_Custom",
    "3137026004",
]

# Permanently hidden only on vertical display (Monitor 1)
Monitor1 = [
    "Ultrawide_Panoramic_City",
]

# Permanently hidden across ALL displays
global = [
    "corrupted_workshop_item_id",
]
```

> [!TIP]
> For convenience, `we-gallery` recognizes several intuitive aliases for this section: `[disabled_wallpapers]`, `[blocked_wallpapers]`, `[always_hidden_wallpapers]`, and `[blacklist]`.

---

## 🔍 How to Find a Wallpaper's ID

Each wallpaper's unique identifier is either:
1. Its **Steam Workshop ID number** (e.g. `3377869625`), or
2. Its **project directory name** for custom/local wallpapers (e.g. `Clochard_Portrait_Custom`).

### Finding the ID with One Keystroke
1. In `we-gallery`, scroll to the wallpaper.
2. Press **`e`** (or your bound `open_in_explorer` key).
3. Windows Explorer will open directly to the wallpaper's folder.
4. The folder name in the address bar is the exact ID string to use in `config.toml`!
