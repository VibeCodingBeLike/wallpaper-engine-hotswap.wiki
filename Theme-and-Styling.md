# Theme & Styling Configuration

The visual appearance of `we-gallery` is completely customizable through the `[theme]` and `[style]` sections of `config.toml`.

---

## 🎨 Built-in Color Presets (`[theme]`)

The `[theme]` section allows you to select a cohesive, professionally curated color palette with a single setting.

```toml
[theme]
preset = "rose-pine-moon"
```

### Available Presets

| Preset | Accent | Background | Surface | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`rose-pine-moon`** *(Default)* | `#eb6f92` (Love) | `#232136` (Base) | `#2a273f` (Surface) | Softer, modern variant of Rosé Pine with deep indigo backdrops. |
| **`rose-pine`** | `#eb6f92` (Love) | `#191724` (Base) | `#26233a` (Surface) | Classic Rosé Pine dark aesthetic with midnight undertones. |
| **`catppuccin-mocha`** | `#f5c2e7` (Pink) | `#1e1e2e` (Base) | `#313244` (Surface0) | Popular warm dark theme from the Catppuccin palette. |
| **`tokyo-night`** | `#bb9af7` (Purple) | `#1a1b26` (Base) | `#24283b` (Surface) | Cyberpunk-inspired Japanese night aesthetic. |
| **`nord`** | `#88c0d0` (Frost) | `#2e3440` (Polar Night) | `#3b4252` (Surface) | Arctic, north-bluish clean pastel palette. |
| **`custom`** | *User-defined* | *User-defined* | *User-defined* | Ignores presets and relies purely on `[style]` colors. |

> [!NOTE]
> Presets automatically set default values for all color fields in `[style]`. However, any individual color specified explicitly under `[style]` will override the preset.

---

## 🖌️ Custom Palette Overrides (`[style]`)

You can override any individual color using standard 6-character hexadecimal RGB strings (`#RRGGBB`).

```toml
[style]
accent_color    = "#eb6f92"  # Highlight color for focused card border & active tabs
bg_color        = "#232136"  # Canvas background color behind cards
surface_color   = "#2a273f"  # Placeholder color for cards while images load
overlay_color   = "#393552"  # Pill background for top bar and hint bar
muted_color     = "#6e6a86"  # Subtitle text, inactive tabs, and subtle borders
text_color      = "#e0def4"  # Main text color for titles and keyboard shortcuts
highlight_color = "#44415a"  # Hover state background for clickable UI buttons
```

---

## 📐 Card Geometry & Layout

Customize the size, aspect ratio, and slope of wallpaper preview cards:

```toml
[style]
card_width       = 300   # Width of each card in pixels
card_height      = 533   # Height of each card in pixels
card_shear       = 0.21  # Parallelogram leaning slope
border_width     = 2.0   # Outline thickness in pixels
dim_unselected   = 0.40  # Dimming factor for inactive cards (0.0 to 1.0)
backdrop_opacity = 0.72  # Opacity of the background dimming over the desktop
```

### Parameter Details

- **`card_width`** *(Integer, Default: `300`)*
  - Horizontal width of the preview cards in screen pixels.
  - Recommended range: `200` to `600`.
- **`card_height`** *(Integer, Default: `533`)*
  - Vertical height of the preview cards in screen pixels.
  - `300` width by `533` height matches the modern 9:16 vertical poster aspect ratio.
  - Recommended range: `300` to `800`.
- **`card_shear`** *(Float, Default: `0.21`)*
  - Controls the slant / parallelogram slope of the cards.
  - `0.21`: Stylish italicized leaning cards.
  - `0.00`: **Traditional vertical rectangular cards** (no slant).
  - Recommended range: `0.0` to `0.35`.
- **`border_width`** *(Float, Default: `2.0`)*
  - Border line width in pixels drawn around the currently selected/hovered card.
- **`dim_unselected`** *(Float, Default: `0.40`)*
  - Brightness multiplier applied to non-selected cards.
  - `0.0`: Completely blacks out inactive cards.
  - `1.0`: No dimming; all cards display at full brightness.
- **`backdrop_opacity`** *(Float, Default: `0.72`)*
  - Translucency of the background overlay covering your desktop when the gallery is summoned.
  - `0.0`: Fully transparent (desktop remains completely clear).
  - `1.0`: Fully opaque solid background.

---

## ✨ Bloom Aura & Motion Blur Effects

`we-gallery` includes a custom software rendering engine with SIMD-accelerated effects:

```toml
[style]
border_glow          = true  # Bloom aura around selected card
glow_radius          = 8.0   # Spread radius in pixels
motion_blur          = true  # Velocity-adaptive directional motion blur
motion_blur_strength = 1.0   # Multiplier for motion streak length
```

### Parameter Details

- **`border_glow`** *(Boolean, Default: `true`)*
  - Renders a multi-pass neon bloom aura in the accent color around the active wallpaper card.
- **`glow_radius`** *(Float, Default: `8.0`)*
  - Controls how far the bloom aura spreads beyond the card edge (in pixels).
  - Recommended range: `2.0` to `20.0`.
- **`motion_blur`** *(Boolean, Default: `true`)*
  - Enables ReelSmart-style directional motion blur (RSMB) during rapid scrolling and flicking.
  - Automatically scales with scrolling velocity and falls back to zero blur when stationary.
- **`motion_blur_strength`** *(Float, Default: `1.0`)*
  - Multiplier for the horizontal streak length.
  - `0.5`: Subtle blur.
  - `1.0`: Natural cinematic motion blur.
  - `2.0`: Heavy dynamic streak effect.
