# Horizon

Ultra-lightweight, Apple tvOS-inspired home screen launcher for rooted LG webOS TVs running [Glasshouse](https://github.com/rorygallagher2024/glasshouse).

**Live Preview:** https://pawan2299.github.io/glasshouse-dots/

> Built specifically for memory-constrained TVs such as the **LG 50UR7500PSC** (`webOS TV Lite 10.3.2`, Chromium 120, `1920x1080p-60`, `1.2 GB` usable RAM). Zero runtime `backdrop-filter: blur()`, zero WebGL, zero `requestAnimationFrame` loops, zero 60s blank idle takeover.

![Horizon Home](preview.jpg)

## Design Highlights

- **Floating Liquid Glass Dock (Zero Runtime Blur):** On load, `wallpaper.jpg` is drawn once onto a temporary `240×135` canvas with a soft blur, converted to a tiny JPEG texture, and immediately discarded. That gives authentic frosted-glass refraction matching any wallpaper—including custom wallpapers picked in Glasshouse—with zero per-frame GPU blur overhead.
- **Pure GPU Motion:** Only `translate3d` and `opacity` transitions. Subtle wallpaper parallax tracks focus horizontally across the dock and shifts vertically between shelves.
- **Real Official App Icons:** Ships lightweight official logos in `icons/` (96 KB total) matched to their exact tile corner colors (`JioHotstar`, `Stremio`, `Stremio Origin`, `Nuvio TV`, `YouTube AdFree`, `Netflix`, `Glasshouse IPTV`, `Glasshouse`, `Home Assistant Bar`, `Homebrew Channel`, `HotsOff`), with automatic TV-icon and monogram fallbacks.
- **Clean 3-Shelf Vertical Layout:**
  1. **Apps Dock** — Straight horizontal row of wide rounded tiles; focused tile lifts with a crisp rim and diagonal glint sweep.
  2. **Cameras (Favourite IPTV)** — Pulls `Glasshouse.iptv.favourites` directly below the dock (e.g., Tapo cameras via `go2rtc`).
  3. **Inputs & System** — HDMI inputs (showing a subtle green dot for connected ports) and `LG Home`, automatically filtering out the virtual `Glasshouse Home` (`com.tvweb.homeinput`) self-input.
- **Clean Clock & Date:** Top-right Outfit typography with no overlapping hint text and no weather clutter.
- **Compact Settings Popover:** Bottom-right gear icon (or `S` / `Info` key) opens an opaque Control Center-style panel for quick adjustments.

## Screenshots

| Cameras Shelf | Inputs & LG Home | Settings Popover |
| :---: | :---: | :---: |
| ![Cameras](docs/cams.jpg) | ![Inputs](docs/inputs.jpg) | ![Settings](docs/settings.jpg) |

## Remote & Keyboard Controls

| Input | Action |
| :--- | :--- |
| `←` / `→` | Move across apps, cameras, or inputs |
| `↓` / `↑` | Switch shelves (`Apps` → `Cameras` → `Inputs` → Settings gear) |
| `OK` / `Enter` | Launch focused app, camera, or input (or toggle setting) |
| `Back` / `Esc` | Step up a shelf or close Settings |
| `S` / `Info` | Open / close Settings popover |
| Magic Remote Wheel | Scroll horizontally through the app dock |

## `launcher.json` Settings

All options are declared in [`launcher.json`](launcher.json) and persisted via `Glasshouse.storage`:

- **Backdrop:** `Architectural Dusk (wallpaper)` (`wallpaper.jpg`, customizable via Glasshouse *Home → Home customisation → Launcher wallpaper*) or `Midnight Gradient (lowest RAM)`
- **Dock style:** `Floating Glass Dock` or `Borderless Tiles`
- **Curated official app icons:** Toggle official color-matched tiles vs. TV icons
- **Clock format:** `Automatic (TV locale)`, `12-hour`, or `24-hour`
- **Favourite IPTV row (Cameras):** Show / hide shelf 2
- **Inputs & LG Home row:** Show / hide shelf 3

## Glasshouse Compatibility

- Pure ES5 JavaScript (no build step required)
- Preserves Glasshouse start-page heartbeat and handles `onCovered`, `onBeat` (`covered` / `saver` / `screenOff`), `onHome`, `onChanged`, and guarded `onWheel`
- Keys app tiles by `id + title` so shared-ID web apps (`com.webos.app.browser`) never collide
- Uses `PalmServiceBridge` zero-splash launch (`noSplash: true, spinner: false`) with automatic `Glasshouse.open` fallback
- Demo mode (`!window.Glasshouse`) uses `localStorage` purely for GitHub Pages previewing; the real TV exclusively uses `Glasshouse.storage`

## Icon & Base Credits

- **Base launcher lineage & monogram fallback:** [alharethh/glasshouse-dots](https://github.com/alharethh/glasshouse-dots)
- **Glasshouse platform:** [rorygallagher2024/glasshouse](https://github.com/rorygallagher2024/glasshouse)
- **Official logos:** [homarr-labs/dashboard-icons](https://github.com/homarr-labs/dashboard-icons), Wikimedia Commons (`JioHotstar`), [stremio-origin/webos](https://github.com/stremio-origin/webos), [NuvioMedia/NuvioTVSmart](https://github.com/NuvioMedia/NuvioTVSmart), [webosbrew/webos-homebrew-channel](https://github.com/webosbrew/webos-homebrew-channel), [Shantil-K/hotsoff](https://github.com/Shantil-K/hotsoff), and [rorygallagher2024/glasshouse](https://github.com/rorygallagher2024/glasshouse).

## License

[MIT](LICENSE)
