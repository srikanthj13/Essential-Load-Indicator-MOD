<div align="center">

# Essential Load Indicator

A subtle visual cue for loaded Essential tabs in Zen Browser.

<p align="center">
  <code>v1.1.0</code> &nbsp;&middot;&nbsp;
  <code>MIT</code> &nbsp;&middot;&nbsp;
  <code>Zen Browser 1.28b</code> &nbsp;&middot;&nbsp;
  <code>CSS-only</code>
</p>

<br />

<img src="./hero-preview.webp" alt="Minimalist dark Zen Browser window showing a 5px white circular indicator on loaded, inactive Essential tabs alongside a magnified detail view" width="100%" />

</div>

---

## What it does

A crisp `5px × 5px` circular `#FFFFFF` indicator marks Essential tabs that are loaded in the background. Active tabs retain Zen's native border, while unloaded and regular tabs stay untouched.

<p align="center">
  <img src="./indicator-behavior.webp" alt="Three-state comparison of Essential tabs: loaded inactive with indicator visible, active Essential with indicator hidden, and unloaded pending with indicator hidden" width="100%" />
</p>

---

## Indicator positions

Choose from eight placements through Zen's native **Settings → Zen Mods → Essential Load Indicator** dropdown. Defaults to `bottom-centre`.

<p align="center">
  <img src="./indicator-positions.webp" alt="Spatial 3×3 matrix illustrating all eight configurable indicator positions around an Essential tab tile, with Bottom Centre marked as default" width="100%" />
</p>

<p align="center">
  <img src="./position-settings.webp" alt="Zen Mods native settings panel with the Indicator Position dropdown expanded showing all eight options" width="100%" />
</p>

<p align="center">
  <img src="./customization-overview.webp" alt="Overview showing Top Left, Bottom Centre, Top Right expanded sidebars alongside a compact collapsed vertical rail using Centre Right" width="100%" />
</p>

---

## Behaviour

| Tab state | Indicator | Notes |
| --- | --- | --- |
| Loaded, inactive Essential | Visible | `5px` white dot at configured position |
| Active Essential | Hidden | Native active-tab border preserved |
| Pending / unloaded Essential | Hidden | No visual change |
| Regular tab | Unaffected | Scoped strictly to `[zen-essential="true"]` |

<p align="center">
  <img src="./active-tab-exclusion.webp" alt="Active tab exclusion diagram showing an Essential tab transitioning from inactive with dot to active with its native border retained and no dot" width="100%" />
</p>

<p align="center">
  <img src="./normal-tab-isolation.webp" alt="Sidebar isolation diagram showing the indicator scoped strictly to Essential tabs while regular workspace tabs remain untouched" width="100%" />
</p>

---

## Lightweight by design

Pure CSS via a `::after` pseudo-element inside `.tab-content` with `pointer-events: none` and `@media (-moz-pref())` rules. No JavaScript, animations, filters, or layout shifts.

<p align="center">
  <img src="./css-only-architecture.webp" alt="Technical schematic showing the CSS-only pipeline from Zen Mods preferences.json through @media (-moz-pref()) to the 5px ::after dot, with zero JavaScript, animations, or layout shift" width="100%" />
</p>

---

## Installation and configuration

Installed locally through Zen Browser's native Zen Mods system.

1. Open `about:support` in Zen Browser and open your **Profile Folder**.
2. Create `<profile-folder>/chrome/zen-themes/99b04fcb-3c55-49a2-8984-5fafc056843e/`.
3. Copy `chrome.css`, `preferences.json`, and `README.md` (renamed to `readme.md`) into that directory.
4. Back up `<profile-folder>/zen-themes.json` and add the entry below to the top-level object:

```json
"99b04fcb-3c55-49a2-8984-5fafc056843e": {
  "id": "99b04fcb-3c55-49a2-8984-5fafc056843e",
  "name": "Essential Load Indicator",
  "description": "Shows a 5px white dot on loaded, inactive Essential tabs with configurable position.",
  "homepage": "",
  "style": "",
  "readme": "",
  "image": "",
  "author": "srikanthj13",
  "preferences": true,
  "version": "1.1.0",
  "tags": ["essentials", "tabs", "indicator", "minimal"],
  "createdAt": "2026-12-29",
  "updatedAt": "2026-12-29",
  "enabled": true
}
```

5. Restart Zen Browser, then open **Settings → Zen Mods**, toggle **Essential Load Indicator** **Off → On** once to compile `chrome/zen-themes.css`, and select a position from the **Indicator Position** dropdown.

<sub>If previously installed via <code>userChrome.css</code>, remove that <code>@import</code> to avoid loading the stylesheet twice. To update later, replace the files in the mod directory, restart Zen, or toggle the mod Off → On.</sub>

---

## Project information

| Field | Value |
| --- | --- |
| Version | `1.1.0` |
| Compatibility | Zen Browser `1.28b` · macOS, Windows and Linux |
| Requirement | Gecko 137+ for `@media (-moz-pref())` position switching |
| License | [MIT License](./LICENSE) |
| Mod ID | `99b04fcb-3c55-49a2-8984-5fafc056843e` |
| Preference key | `mod.99b04fcb-3c55-49a2-8984-5fafc056843e.position` |

Essential Load Indicator is CSS-only and uses no platform-specific APIs, so it is intended to work on macOS, Windows and Linux.

| Platform | Status |
| --- | --- |
| macOS | Tested |
| Windows | Expected to work; not independently verified |
| Linux | Expected to work; not independently verified |

```text
chrome.css                   CSS-only indicator and -moz-pref() rules
preferences.json             Native Zen Mods dropdown preference
theme.json                   Mod metadata
README.md                    Project homepage
LICENSE                      MIT License
hero-preview.webp            Hero illustration
indicator-behavior.webp      Core tab-state comparison
indicator-positions.webp     Eight-position matrix
position-settings.webp       Native settings dropdown
customization-overview.webp  Expanded and compact sidebar overview
active-tab-exclusion.webp    Active tab exclusion
normal-tab-isolation.webp    Normal tab isolation
css-only-architecture.webp   CSS-only architecture schematic
```

---

<p align="center">
  <sub>Created by Srikanth J. &middot; MIT License</sub>
</p>
