# Essential Load Indicator

A minimal, CSS-only Zen Browser mod that displays a tiny white circular dot underneath the favicon of every loaded, inactive Essential tab.

## What It Does

- Places a `5px × 5px` circular `#FFFFFF` indicator centered beneath the favicon of loaded, inactive Essential tabs.
- Uses a pure CSS `::after` pseudo-element positioned relative to `.tab-content` with `pointer-events: none` so clicking and hovering are unaffected.
- Leaves favicons, opacity, tab dimensions, spacing, animations, normal tabs, and Zen's native active-tab border completely unchanged.
- Works in both the expanded and collapsed vertical Essentials sidebar.

## Essential Tab Behavior

| Tab state | Selector match | Indicator |
| --- | --- | --- |
| Loaded, inactive Essential | `.tabbrowser-tab[zen-essential="true"]:not([pending]):not([selected])` | White `5px` dot shown below favicon |
| Active Essential | `[zen-essential="true"][selected]` | None (preserves native active border) |
| Unloaded Essential | `[zen-essential="true"][pending]` | None |
| Normal / non-Essential tab | without `[zen-essential="true"]` | None (untouched) |

## Installation

### Manual Local Install (`userChrome.css`)

1. Open Zen Browser and navigate to `about:support`.
2. Next to **Profile Folder**, open the directory (on macOS, typically `~/Library/Application Support/zen/Profiles/<profile-name>/`).
3. Open `about:config`, search for `toolkit.legacyUserProfileCustomizations.stylesheets`, and set it to `true`.
4. Inside your profile folder, open or create the `chrome` directory.
5. Copy `chrome.css` from this repository into `<profile-folder>/chrome/essential-load-indicator.css`.
6. Open or create `<profile-folder>/chrome/userChrome.css` and add:
   ```css
   @import "essential-load-indicator.css";
   ```
   *(Alternatively, paste the contents of `chrome.css` directly into `userChrome.css`.)*
7. Restart Zen Browser.

## Screenshots

![Essential Load Indicator preview placeholder](./image.png)

> **Note:** `image.png` is currently a `600×400` placeholder illustration. Replace it with a real `600×400` PNG screenshot captured from Zen Browser before publishing or submitting to a registry.

## Credits

Created by **Srikanth J.** ([srikanthj13](https://github.com/srikanthj13)).

## License

Released under the [MIT License](./LICENSE).
