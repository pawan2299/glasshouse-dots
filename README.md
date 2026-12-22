# Aura

An ultra-lightweight OLED home screen for LG webOS TVs running [Glasshouse](https://github.com/rorygallagher2024/glasshouse), inspired by [Dots](https://github.com/alharethh/glasshouse-dots), [Ink](https://github.com/alharethh/glasshouse-ink), and [Capsule](https://github.com/alharethh/glasshouse-capsule).

Designed specifically for low-RAM TVs (such as the LG 50UR7500PSC on webOS TV Lite 10.3.2 with ~1222 MB usable RAM): single ES5 HTML file (~116 KB with embedded Outfit font), zero `backdrop-filter: blur()`, zero extra `<canvas>` loops, zero WebGL overhead, and GPU `transform`/`opacity` compositing only.

## Layout (3-Shelf Vertical Navigation)

- **Shelf 1 — Apps (Default Home):** Crisp straight horizontal app row with auto-stripped logos and an ambient cross-fading aura tinted in the focused app's extracted brand colour.
- **Shelf 2 — Cameras (`↓`):** Favourite IPTV channels from `Glasshouse.iptv.favourites` (e.g., 3 Tapo cameras via `go2rtc`).
- **Shelf 3 — Inputs & LG Home (`↓` again):** HDMI inputs and the LG Home shortcut tucked out of sight below Cameras.

## Controls

| Key | Action |
|---|---|
| Left / Right | Move along the active row |
| Down | Next shelf (Apps → Cameras → Inputs) |
| Up / Back | Previous shelf |
| OK / Enter | Open focused app (`PalmServiceBridge` zero-splash, fallback `Glasshouse.open`), camera stream (`iptv`), or input |
| Home | Close overlays and return to Shelf 1 |

## Glasshouse Settings (`launcher.json`)

- **Background style:** `Aura (ambient glow)` / `Clean (pure black)`
- **Clock format:** `Automatic (TV locale)` / `12-hour` / `24-hour`
- **Favourite IPTV row (Cameras):** On / Off
- **Inputs & LG Home row:** On / Off

## Compliance

- Single-page ES5 JavaScript (keeps Glasshouse start-page heartbeat intact).
- Hooks `Glasshouse.onHome`, `Glasshouse.onCovered`, guarded `Glasshouse.onBeat` (`covered` / `saver` / `screenOff`), `Glasshouse.onChanged`, guarded `Glasshouse.onWheel`, and `Glasshouse.storage`.
- No 60s blank idle/ambient takeover (Glasshouse screensaver handles idle); subtle 2-minute pixel shift for OLED/panel care.

## Credits

- Outfit font: [Outfit](https://github.com/Outfitio/Outfit-Fonts) (SIL Open Font Licence 1.1).
- Icon background-removal & colour extractor and demo SVG logos: [alharethh/glasshouse-dots](https://github.com/alharethh/glasshouse-dots) (Simple Icons CC0 & Wikimedia Commons public domain).
