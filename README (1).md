<div align="center">

# 3RDgT

**A glass-style Chrome new tab dashboard.**
Search, plan, focus, decorate and use handy tools without leaving the new tab.

[![Download](https://img.shields.io/badge/%E2%AC%87%20Download-3RDgT.zip-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/YOUR_USERNAME/YOUR_REPO/releases/latest/download/3RDgT.zip)

![Latest release](https://img.shields.io/github/v/release/YOUR_USERNAME/YOUR_REPO?style=flat-square&color=34A853)
![Manifest V3](https://img.shields.io/badge/Manifest-V3-4285F4?style=flat-square)
![No tracking](https://img.shields.io/badge/Tracking-none-34A853?style=flat-square)
![Made by](https://img.shields.io/badge/Made%20by-3RDgTA-9775FA?style=flat-square)

[Features](#features) | [Install](#install) | [Shortcuts](#shortcuts) | [Privacy](#privacy)

</div>

---

Turn the empty new tab into a dashboard you arrange yourself. Search, plan, focus, decorate and use handy tools without opening another app or website.

Everything is stored in your browser. No account, no ads, no analytics.

## Features

**Home canvas**
- Drag to move and pull a corner to resize any widget.
- Switch each widget's glass container on or off.
- Ready-made layouts: Minimal, Focus, Dashboard, Creative.

**Search and command bar**
- Search with one or several engines at once (Google, YouTube, ChatGPT, Claude and more). Add your own engines.
- Press `Ctrl+K` or `/` for the command bar: `timer 10`, `t buy milk`, `yt lofi`, `12*(3+4)`.
- It also finds your bookmarks, open tabs, history, notes and tasks.

**Bookmarks**
- Live Chrome bookmarks, always in sync.
- Your own collections, like To do lists.
- Pin favorites to Quick links.

**Productivity**
- To do lists, notes, calendar and habit tracker.
- Pomodoro, countdown timers with notifications, stopwatch with laps, world clocks.
- Today view, days-left counters, snippets, tab manager (save a session, close duplicates, reopen closed tabs).

**Toolbox**
- Calculator, unit and currency converter, dictionary, password maker, color picker (with screen eyedropper), text tools (word count, case, Base64, JSON), random picker, date calculator, focus sounds, breathing guide, system monitor.

**Library**
- Emoji, cartoons, doodles, shapes, icons.
- 3D items (cube, coin, atom, globe and more) and live items (clocks, radar, gears, matrix rain and more).
- Text styles: neon, gradient, glitch, retro, typewriter, marquee.
- Add your own images by upload, link, paste or drag and drop. GIFs stay animated.

**Look**
- Themes: Midnight, Frost, Aurora, Dusk, Mono, Cyber, Holo, plus auto theme by time of day.
- Any image as background, with drag-to-reposition and zoom like a Facebook cover.
- Glass blur, opacity, corners, neon glow, 3D tilt.
- Background effects: stars, snow, rain, sakura, fireflies, network, matrix, warp, bubbles, embers.
- Zen mode (`Z`) hides everything except the calm items.

**Weather**
- Detects your location automatically, or pick a place on a map.

**About page** in Bangla, English and Banglish.

## Install

The extension is not on the Chrome Web Store yet. Install it manually:

1. Click the **Download** button above and unzip the file.
2. Open `chrome://extensions`.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and select the unzipped folder (the one containing `manifest.json`).
5. Open a new tab.

If another new tab extension is active, disable it first.

To update, replace the files and press the reload icon on the extension card. Your data stays.

## Shortcuts

| Key | Action |
| --- | --- |
| `Ctrl+K` or `/` | Command bar |
| `Z` | Zen mode |
| `Esc` | Close panel or leave zen mode |

## Permissions

| Permission | Why |
| --- | --- |
| `storage`, `unlimitedStorage` | Save your settings, notes, tasks and images on your device |
| `bookmarks` | Show and edit live Chrome bookmarks |
| `tabs`, `sessions` | Tab manager, tab search, recently closed tabs |
| `history`, `topSites` | Command bar history search and "Most visited" |
| `alarms`, `notifications` | Timer alerts while the tab is closed |
| `geolocation` | Detect your location for weather |

Network requests (only when you use the feature):
- Weather: `api.open-meteo.com`, `geocoding-api.open-meteo.com`
- Location fallback and place names: `get.geojs.io`, `api.bigdatacloud.net`
- Currency: `open.er-api.com`
- Dictionary: `api.dictionaryapi.dev`
- Map tiles (map picker): CARTO basemaps, data by OpenStreetMap contributors
- Bookmark icons: Google favicon service

## Privacy

All data stays in `chrome.storage.local` on your device. Nothing is sent to any server owned by the author. Use **Settings > Export backup** to move your data.

## Project structure

```
manifest.json     Extension manifest (Manifest V3)
newtab.html       New tab page
style.css         All styles
app.js            Core: state, themes, widgets, layout, settings
library.js        Library engine, particle effects, item toolbar
library2.js       More library content
tools.js          Time hub, toolbox, command bar, presets
polish.js         Custom dropdowns, photo reposition, weather map, About page
features.js       Live bookmarks, tabs, Today, currency, dictionary, zen mode
background.js     Service worker for timer notifications
icon16/48/128.png Icons
```

No build step and no dependencies. It is plain HTML, CSS and JavaScript.

## Notes

- Live Chrome bookmarks, tabs, history and quick links work only inside the installed extension.
- 3D and live library items work only inside this extension. Emoji, cartoons and your own images can be downloaded or copied.
- Weather, currency, dictionary and the map need an internet connection.

## License

Add the license you prefer (for example MIT) as a `LICENSE` file.

---

Made by **3RDgTA**
