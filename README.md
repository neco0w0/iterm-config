# iTerm2 Config

My iTerm2 appearance: color schemes, font and a theme profile.

## Files

| File | What it is |
| --- | --- |
| `Zhuoyu-Dark.itermcolors` | Dark-mode color preset (background `#15191f`, text `#dcdcdc`) |
| `Zhuoyu-Light.itermcolors` | Light-mode color preset (background `#fafafa`, text `#101010`) |
| `Zhuoyu-Theme.json` | Appearance-only profile: both color sets, font, spacing, cursor, status bar |

## Requirements

- iTerm2 3.5 or later (separate light/dark colors)
- Font **MesloLGL Nerd Font** (`MesloLGLNF-Regular`, 14 pt):

  ```bash
  brew install --cask font-meslo-lg-nerd-font
  ```

## Install

**Whole theme as a profile**

1. Settings → Profiles → Other Actions → **Import JSON Profiles…**
2. Choose `Zhuoyu-Theme.json`.
3. Optional: Other Actions → **Set as Default**.

Or copy the JSON to `~/Library/Application Support/iTerm2/DynamicProfiles/`;
iTerm2 loads it automatically.

**Colors only**

1. Settings → Profiles → Colors → turn on **Use different colors for light mode
   and dark mode**.
2. Color Presets… → **Import…**, pick both `.itermcolors` files.
3. Select `Zhuoyu-Dark` in the Dark tab and `Zhuoyu-Light` in the Light tab.

## Other appearance settings

- Settings → Appearance → General → Theme: **Minimal** (to match my setup).
- Status bar: battery, CPU, memory.
