# Essential Load Indicator

A minimal, CSS-only Zen Browser mod that displays a tiny white circular dot on every loaded, inactive Essential tab — with a configurable indicator position.

## What It Does

- Places a `5px × 5px` circular `#FFFFFF` indicator on loaded, inactive Essential tabs (default position: **Bottom Centre**, centered beneath the favicon).
- Uses a pure CSS `::after` pseudo-element positioned relative to `.tab-content` with `pointer-events: none` so clicking and hovering are unaffected.
- Supports 8 configurable positions via Zen Mods settings using `-moz-pref()` CSS media queries (no JavaScript).
- Leaves favicons, opacity, tab dimensions, spacing, animations, normal tabs, and Zen's native active-tab border completely unchanged.
- Works in both the expanded and collapsed vertical Essentials sidebar.

## Essential Tab Behavior

| Tab state | Selector match | Indicator |
| --- | --- | --- |
| Loaded, inactive Essential | `.tabbrowser-tab[zen-essential="true"]:not([pending]):not([selected])` | White `5px` dot at selected position |
| Active Essential | `[zen-essential="true"][selected]` | None (preserves native active border) |
| Unloaded Essential | `[zen-essential="true"][pending]` | None |
| Normal / non-Essential tab | without `[zen-essential="true"]` | None (untouched) |

## Configuration: Indicator Position

When installed as a Zen Mod with `preferences.json`, an **Indicator Position** dropdown appears in Zen Mods settings (`mod.99b04fcb-3c55-49a2-8984-5fafc056843e.position`).

| Label | Value | Default |
| --- | --- | --- |
| Top Centre | `top-centre` | |
| Top Left | `top-left` | |
| Top Right | `top-right` | |
| Centre Left | `centre-left` | |
| Centre Right | `centre-right` | |
| Bottom Centre | `bottom-centre` | Yes |
| Bottom Left | `bottom-left` | |
| Bottom Right | `bottom-right` | |

If the preference is unset or cleared, the mod falls back to `bottom-centre`.

## Installation & Updating

### Option 1: Manual Local Install (`userChrome.css`)

1. Open Zen Browser and navigate to `about:support`.
2. Next to **Profile Folder**, open the directory (on macOS, typically `~/Library/Application Support/zen/Profiles/<profile-name>/`).
3. Open `about:config`, search for `toolkit.legacyUserProfileCustomizations.stylesheets`, and set it to `true`.
4. Copy `chrome.css` into `<profile-folder>/chrome/essential-load-indicator.css` (overwriting the previous version when updating).
5. Ensure `<profile-folder>/chrome/userChrome.css` contains:
   ```css
   @import "essential-load-indicator.css";
   ```
6. *(Optional)* To change the position when using `userChrome.css` alone, open `about:config`, create a **String** preference named `mod.99b04fcb-3c55-49a2-8984-5fafc056843e.position`, and set it to one of the values above (e.g. `top-right`).
7. Restart Zen Browser.

### Option 2: Zen Mods Folder (with Settings Dropdown)

1. Copy both `chrome.css` and `preferences.json` into:
   ```text
   <profile-folder>/chrome/zen-themes/99b04fcb-3c55-49a2-8984-5fafc056843e/
   ```
2. Ensure the mod's entry in `<profile-folder>/zen-themes.json` includes a truthy `"preferences"` field (for example, the URL from `theme.json`).
3. Restart Zen Browser and choose your preferred position from **Settings → Zen Mods → Essential Load Indicator → Indicator Position**.

## Screenshots

![Essential Load Indicator preview placeholder](./image.png)

> **Note:** `image.png` is currently a `600×400` placeholder illustration. Replace it with a real `600×400` PNG screenshot captured from Zen Browser before publishing or submitting to a registry.

## Credits

Created by **Srikanth J.** ([srikanthj13](https://github.com/srikanthj13)).

## License

Released under the [MIT License](./LICENSE).
