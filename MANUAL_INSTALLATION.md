# Manual Installation Guide

This guide explains how to install **Essential Load Indicator** (`v1.1.0`) manually into Zen Browser using `userChrome.css`, without using Zen's native Mods interface.

> **Manual vs. Native Zen Mods:**
> - **Manual installation (this guide)** loads `chrome.css` through `<profile-folder>/chrome/userChrome.css`. It does not add an entry to **Settings → Zen Mods**, so position changes are made in `about:config` (optional).
> - **Native Zen Mods installation** (documented in [README.md](./README.md#installation-and-configuration)) registers the mod inside `<profile-folder>/chrome/zen-themes/99b04fcb-3c55-49a2-8984-5fafc056843e/` and `zen-themes.json`, which enables the **Indicator Position** dropdown in **Settings → Zen Mods**.

---

## Compatibility

- **Browser:** Zen Browser `1.28b` · macOS, Windows and Linux.
- **Dynamic position switching:** Requires `@media (-moz-pref())` support (Gecko 137 or newer). Without it, the indicator uses its default `bottom-centre` position.

Essential Load Indicator is CSS-only and uses no platform-specific APIs, so it is intended to work on macOS, Windows and Linux:

| Platform | Status |
| --- | --- |
| macOS | Tested |
| Windows | Expected to work; not independently verified |
| Linux | Expected to work; not independently verified |

---

## 1. Download and extract the release archive

Download `Essential-Load-Indicator-v1.1.0-manual-install.zip` from the [v1.1.0 GitHub Release](https://github.com/srikanthj13/Essential-Load-Indicator-MOD/releases/tag/v1.1.0) and extract it.

The archive contains:

```text
Essential-Load-Indicator-v1.1.0-manual-install/
├── chrome.css
└── MANUAL_INSTALLATION.md
```

Only `chrome.css` is required for manual `userChrome.css` installation.

---

## 2. Locate your active Zen Browser profile directory

The most reliable way on any OS is inside Zen Browser:

1. Type `about:support` in the address bar and press **Enter**.
2. Find the **Profile Folder** row in the **Application Basics** table.
3. Click **Open Folder** (or **Show in Finder** on macOS).

Default profile locations by operating system:

- **macOS:** `~/Library/Application Support/zen/Profiles/<profile-name>/`
- **Windows:** `%APPDATA%\zen\Profiles\<profile-name>\` (typically `C:\Users\<username>\AppData\Roaming\zen\Profiles\<profile-name>\`)
- **Linux:** `~/.zen/<profile-name>/` (or `~/.var/app/app.zen_browser.zen/.zen/<profile-name>/` if installed via Flatpak)

---

## 3. Create the `chrome` directory

Inside your active profile folder, check whether a folder named `chrome` already exists. If it does not, create it (all lowercase):

```text
<profile-folder>/chrome/
```

---

## 4. Copy the stylesheet and import it

1. Copy `chrome.css` from the extracted archive into `<profile-folder>/chrome/` and rename it to:

   ```text
   <profile-folder>/chrome/essential-load-indicator.css
   ```

2. Inside `<profile-folder>/chrome/`, open `userChrome.css` in a plain text editor (create the file if it does not exist).
3. Add this line at the very top of `userChrome.css` (CSS `@import` statements must appear before other rules):

   ```css
   @import "essential-load-indicator.css";
   ```

4. Save `userChrome.css`.

> **Existing `userChrome.css` customizations:** Keep your existing rules below the `@import` line. Do not overwrite your existing `userChrome.css`.

---

## 5. Enable custom stylesheets (and optionally set position)

1. Type `about:config` in Zen Browser's address bar and press **Enter**.
2. Accept the risk warning if prompted.
3. Search for:

   ```text
   toolkit.legacyUserProfileCustomizations.stylesheets
   ```

4. If it is `false`, double-click it (or click the toggle button) to set it to **`true`**.

### Optional: Change the indicator position

By default, the indicator appears at **`bottom-centre`**. To pick another placement while using the manual `userChrome.css` installation:

1. In `about:config`, search for:

   ```text
   mod.99b04fcb-3c55-49a2-8984-5fafc056843e.position
   ```

2. Select **String**, click the **+** button, and enter one of these exact values:

| Position | Value | Default |
| --- | --- | --- |
| Bottom Centre | `bottom-centre` | Yes |
| Top Centre | `top-centre` | |
| Top Left | `top-left` | |
| Top Right | `top-right` | |
| Centre Left | `centre-left` | |
| Centre Right | `centre-right` | |
| Bottom Left | `bottom-left` | |
| Bottom Right | `bottom-right` | |

3. Save the value (press **Enter** or click the checkmark). Changes apply immediately via `@media (-moz-pref())`. If the preference is unset or cleared, the indicator falls back to `bottom-centre`.

---

## 6. Restart Zen Browser

Fully quit Zen Browser and reopen it:

- **macOS:** `Cmd + Q`, then reopen Zen Browser.
- **Windows / Linux:** `Ctrl + Q` (or close all Zen Browser windows via the menu), then reopen Zen Browser.

---

## 7. Verify the indicator

1. Ensure you have at least two Essential tabs in your sidebar.
2. Click one Essential tab so it finishes loading, then switch to another Essential tab or a regular tab.
3. Confirm the expected behaviour for each tab state:
   - **Loaded, inactive Essential tab** (`.tabbrowser-tab[zen-essential="true"]:not([pending]):not([selected]) .tab-content::after`): shows a `5px × 5px` circular `#FFFFFF` dot at the selected position (`bottom-centre` by default).
   - **Active Essential tab** (`[selected]`): retains Zen's native active-tab border with no dot.
   - **Pending / unloaded Essential tab** (`[pending]`): no dot.
   - **Regular tab** (without `[zen-essential="true"]`): unaffected.

### Troubleshooting

- Confirm `toolkit.legacyUserProfileCustomizations.stylesheets` is set to `true` in `about:config`.
- Verify the file is named exactly `essential-load-indicator.css` inside `<profile-folder>/chrome/`.
- Verify `@import "essential-load-indicator.css";` is at the top of `<profile-folder>/chrome/userChrome.css` with no typos (filename is case-sensitive on Linux).
- Confirm Zen Browser was completely quit and restarted, not just closed and restored.
- If the position preference does not move the dot, verify the preference type is **String** and the exact key/value spelling matches the table above.

---

## 8. Uninstalling the manual installation

1. Open `<profile-folder>/chrome/userChrome.css` and remove this line:

   ```css
   @import "essential-load-indicator.css";
   ```

2. Delete `<profile-folder>/chrome/essential-load-indicator.css`.
3. *(Optional)* In `about:config`, click the trash/reset icon next to `mod.99b04fcb-3c55-49a2-8984-5fafc056843e.position` if you created it.
4. *(Optional)* If you have no other `userChrome.css` customizations, you may set `toolkit.legacyUserProfileCustomizations.stylesheets` back to `false`.
5. Fully restart Zen Browser.

---

## Switching to Zen's native Mods interface

If you later install Essential Load Indicator through Zen's native Mods system (`chrome/zen-themes/99b04fcb-3c55-49a2-8984-5fafc056843e/`), avoid loading the stylesheet twice:

1. Remove or comment out `@import "essential-load-indicator.css";` in `<profile-folder>/chrome/userChrome.css`.
2. Delete `<profile-folder>/chrome/essential-load-indicator.css`.
3. Keep your `mod.99b04fcb-3c55-49a2-8984-5fafc056843e.position` preference if desired — Zen's native **Indicator Position** dropdown uses the exact same preference key.
4. Restart Zen Browser and confirm the mod is enabled under **Settings → Zen Mods**.

Otherwise, both `userChrome.css` and Zen's compiled `chrome/zen-themes.css` will inject identical `::after` rules into your browser chrome.

---

## License

MIT License — Created by Srikanth J.
