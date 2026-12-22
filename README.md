# Aura Studio

An ultra-lightweight OLED home screen for LG webOS TVs running [Glasshouse](https://github.com/rorygallagher2024/glasshouse), built specifically for tight-memory hardware (such as the LG 50UR7500PSC on webOS TV Lite 10.3.2 with ~1222 MB usable RAM).

## Single-Active Visual Engine Switcher

Open the small **Settings Gear (`⚙`)** at the bottom-right corner (click, press `↓` from the bottom shelf, or press `S` / `Info` on the remote) — or change it from **Home → Home customisation → Launcher settings** in Glasshouse.

Strictly **one** engine lives in memory/GPU at any time; switching immediately disposes the previous WebGL context (`WEBGL_lose_context`) or unmounts the previous DOM assets:

| Mode | Engine | Overhead |
|---|---|---|
| **Aura** *(default)* | Dual CSS radial-gradient ambient glow | Zero WebGL, zero `<canvas>`, 0% CPU at rest |
| **Dots** | WebGL 1 dot-matrix logo ([alharethh/glasshouse-dots](https://github.com/alharethh/glasshouse-dots), MIT) | Starts at 1280×720, auto-scales FPS/res, pauses when covered |
| **Ink** | WebGL 2 live fluid swirl ([alharethh/glasshouse-ink](https://github.com/alharethh/glasshouse-ink), MIT) | Starts at 800×450 at 30fps alternating steps, auto-scales |
| **Capsule** | Lazy 2D tinted WebP glass pill ([alharethh/glasshouse-capsule](https://github.com/alharethh/glasshouse-capsule), MIT) | Zero WebGL; loads 232 KB WebPs only while active |
| **Off** | Pure OLED black | Zero FX, lowest possible RAM |

## Layout (3-Shelf Vertical Navigation)

- **Shelf 1 — Apps (Default Home):** Straight horizontal app row with bundled offline HD icons (toggleable) for installed apps (`JioHotstar`, `Stremio`, `Stremio Origin`, `Nuvio TV`, `YouTube AdFree`, `NetFlixWeb`, `Media Player`, `Glasshouse IPTV`, `Glasshouse`, `Home Assistant Bar`, `Homebrew Channel`, `HotsOff`, `Web Browser`, and `Outdoor` shortcuts) plus automatic `Icons` background-removal fallback for any other TV app.
- **Shelf 2 — Cameras (`↓`):** Favourite IPTV channels from `Glasshouse.iptv.favourites` (e.g., 3 Tapo cameras via `go2rtc`).
- **Shelf 3 — Inputs & LG Home (`↓` again):** HDMI inputs and the LG Home shortcut neatly tucked underneath.

## Controls

| Key | Action |
|---|---|
| Left / Right | Move along the active row |
| Down | Next shelf (Apps → Cameras → Inputs → Settings gear) |
| Up / Back | Previous shelf / close Settings |
| OK / Enter | Open focused app (`PalmServiceBridge` zero-splash, fallback `Glasshouse.open`), camera (`iptv`), input, or toggle setting |
| `S` / Info | Toggle the bottom-right Settings popover directly |
| Home | Close overlays and return to Shelf 1 |

## Glasshouse Compliance

- Single ES5 `index.html` (no external network requests, no `backdrop-filter: blur()`).
- Keeps Glasshouse start-page heartbeat intact.
- Hooks `Glasshouse.onHome`, `Glasshouse.onCovered`, guarded `Glasshouse.onBeat` (`covered` / `saver` / `screenOff`), `Glasshouse.onChanged`, guarded `Glasshouse.onWheel`, and `Glasshouse.storage` (all settings declared in root `launcher.json`).
- No 60s blank idle/ambient takeover (Glasshouse screensaver handles idle); subtle 2-minute pixel shift for panel care.

## Credits

- Outfit font: [Outfit](https://github.com/Outfitio/Outfit-Fonts) (SIL Open Font Licence 1.1).
- Dots, Ink, Capsule engines & `Icons` extractor: [alharethh](https://github.com/alharethh) (MIT).
- Official app icons (stored under `icons/`, 96 KB total, toggleable with fallback to the TV's own icons): [homarr-labs/dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Netflix, Stremio, YouTube), [rorygallagher2024/glasshouse](https://github.com/rorygallagher2024/glasshouse) (Glasshouse, Glasshouse IPTV, Home Assistant Bar), [webosbrew/webos-homebrew-channel](https://github.com/webosbrew/webos-homebrew-channel), [NuvioMedia/NuvioTVSmart](https://github.com/NuvioMedia/NuvioTVSmart), [stremio-origin/webos](https://github.com/stremio-origin/webos), [Shantil-K/hotsoff](https://github.com/Shantil-K/hotsoff), and Wikimedia Commons (JioHotstar).
