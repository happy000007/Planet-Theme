# Golden Horizon — Planets Theme

A warm midnight dark UI theme plugin for **Google Antigravity**, featuring animated SVG wallpapers of the **9 planets (Navagraha)** shining blessing rays down on a kid gazing up in wonder on both the **Home** and **Chat** screens.

## Features

- **Dark mode palette (`Golden Horizon`):** Deep cosmic background (`#0c0b14`), warm parchment foreground (`#f7efe2`), golden solar accent (`#ffae42`), and carefully balanced syntax highlighting.
- **Animated Home & Chat SVG wallpapers:**
  - `assets/sun-home.svg` — full Home view backdrop (`opacity: 1`).
  - `assets/sun-chat.svg` — subtle Chat view backdrop (`opacity: 0.5`).
  - Includes a synchronized 90-second cycle across all 9 planets:
    1. **Surya** (Sun)
    2. **Chandra** (Moon)
    3. **Mangala** (Mars)
    4. **Budha** (Mercury)
    5. **Brihaspati** (Jupiter)
    6. **Shukra** (Venus)
    7. **Shani** (Saturn)
    8. **Rahu** (North Node)
    9. **Ketu** (South Node)
  - Respects `prefers-reduced-motion: reduce`.
  - Pure self-contained SVG (no external subresources or scripts).

## Installation

1. Clone or download this repository into your Antigravity plugins directory:

   **Windows (PowerShell):**
   ```powershell
   git clone https://github.com/happy000007/planets-theme.git "$env:USERPROFILE\.gemini\config\plugins\golden-horizon"
   ```

   **macOS / Linux:**
   ```bash
   git clone https://github.com/happy000007/planets-theme.git ~/.gemini/config/plugins/golden-horizon
   ```

2. Open **Customizations / Plugins** in Antigravity, find **Golden Horizon — Planets Theme**, and click **Apply** under **Themes**.
3. You can switch themes or revert anytime under **Settings > Appearance > Preset**.

## Structure

```text
planets-theme/
├── plugin.json
├── themes/
│   └── golden-horizon.json
├── assets/
│   ├── sun-home.svg
│   └── sun-chat.svg
├── LICENSE
└── README.md
```

## License

[MIT](LICENSE)
