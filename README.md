# Compact Bookmarks

<p align="center">
  <img src="https://raw.githubusercontent.com/not-right-now/zen-compact-bookmarks/main/compact-bookmark-showcase.gif" alt="Compact Bookmarks demo" width="448" />
</p>

A lightweight Zen Browser mod that keeps the bookmarks toolbar hidden until you need it, letting you reclaim vertical space without losing quick access. Hovering over the top bar, opening the New Tab Quick Search popup, or focusing the URL bar reveals your bookmarks smoothly, with customizable timings.

## Features

- Keeps the bookmarks toolbar hidden with zero layout shift or webpage movement.
- Your real bookmarks bar expands dynamically and matches your active Zen theme automatically.
- Expands when hovering the top bar, opening the New Tab Quick Search popup, or focusing the URL bar.
- Adjustable hover, hide, and animation timings.

## Setup

Set Zen's bookmarks toolbar to **Always Show** (press `Ctrl+Shift+B` or right-click the toolbar → **Bookmarks Toolbar** → **Always Show**).

If it is set to **Only Show on New Tab** or **Never Show**, the entire mod is disabled internally via `@media (-moz-pref(...))` and does nothing.

## Installing

The official `zen-browser/theme-store` repository is currently archived, so this mod is not listed on the Zen Mods Registry yet.

### Via [Sine](https://github.com/CosmoCreeper/Sine) (Recommended)

1. Install [Sine](https://github.com/CosmoCreeper/Sine/releases/latest) and restart Zen Browser.
2. Open Zen's **Settings** → **Sine Mods**.
3. Enter `not-right-now/zen-compact-bookmarks` and install it.

## Install Locally

### Option A: As a Zen Mod

1. Open `about:support` → **Profile Folder** → **Open Folder**.
2. Create `chrome/zen-themes/compact-bookmarks/` and copy `chrome.css` and `preferences.json` into it.
3. Add this entry to `<profile>/zen-themes.json` (with a comma `,` after any previous entry — invalid JSON causes Zen to reset the file to `{}`):

```json
"compact-bookmarks": {
  "id": "compact-bookmarks",
  "name": "Compact Bookmarks",
  "description": "Auto-hiding bookmarks bar revealed on top-bar hover, New Tab Quick Search, or URL focus.",
  "author": "not-right-now",
  "version": "1.0.0",
  "enabled": true,
  "style": "https://raw.githubusercontent.com/not-right-now/zen-compact-bookmarks/main/chrome.css",
  "readme": "https://raw.githubusercontent.com/not-right-now/zen-compact-bookmarks/main/README.md",
  "preferences": "https://raw.githubusercontent.com/not-right-now/zen-compact-bookmarks/main/preferences.json"
}
```

4. Restart Zen Browser.

### Option B: Quick `userChrome.css`

1. Open `about:config` and set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Paste `chrome.css` into `<profile>/chrome/userChrome.css` and restart Zen.

Timings fall back to their defaults automatically. To enable the New Tab Quick Search or URL bar focus triggers without `preferences.json`, create `mod.compact-bookmarks.show-on-newtab-popup` or `mod.compact-bookmarks.show-on-urlbar-focus` as `true` in `about:config`.

## License

Licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
