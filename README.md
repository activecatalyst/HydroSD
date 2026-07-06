# Hydro SD

A climate-aware water tracker. Single-file, vanilla HTML/CSS/JS, no build step, no backend — everything lives in your browser's `localStorage`. Installable as a home-screen PWA.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire app — markup, styles, and logic in one file |
| `manifest.json` | PWA manifest (name, icons, theme colors) for home-screen install |
| `sw.js` | Service worker — caches the app shell so it loads offline |
| `icon-192.png`, `icon-512.png` | App icons (home-screen install) |
| `favicon.svg`, `favicon-32x32.png`, `favicon-16x16.png`, `favicon.ico` | Browser tab favicon |

## Deploying

No build step. Push these five files to a GitHub repo and enable GitHub Pages (Settings → Pages → deploy from branch). That's it — visit the Pages URL, and on mobile use "Add to Home Screen" to install it.

If you also run **GrindFlow** (the workout tracker) for the training-day auto-sync feature below, host both apps under the *same* GitHub Pages domain — e.g. `username.github.io/hydro-sd/` and `username.github.io/grindflow/` — since browsers isolate `localStorage` per domain, not per folder.

## How the daily target is calculated

```
target = base + heat adjustment + training adjustment
```

- **Base**: set in Settings, defaults to 80 oz.
- **Heat**: pulled once a day from [Open-Meteo](https://open-meteo.com) (free, no API key) using the lat/lon set in Settings (defaults to San Diego). Adds +8 oz for every full 5°F the day's forecast high sits above 75°F, capped at +32 oz. If the network is unavailable, the last successful forecast is reused and marked **stale** rather than silently guessing.
- **Training**: add manually via the training toggle (tap to turn on/off, long-press to pick intensity — light +12 / normal +20 / brutal +32), or read automatically from GrindFlow if sync is enabled (see below).

The full breakdown is always visible by tapping the target line at the top, e.g. `80 base + 24 heat (91°F) + 20 training = 124 oz` — nothing about the number is hidden.

## Logging water

Tap a container button to log it instantly. A 5-second undo chip appears after every log. Add your own containers (name + oz) in Settings; there's always a "Custom" button for one-off amounts.

## The vessel

The SVG vessel fills as you log, with a soft glowing animated wave. A faint dashed line marks where you "should" be by this point in your day, calculated linearly between your wake and sleep times (also set in Settings). If you're behind that pace the wave just dims slightly — no red, no warnings, no shame copy.

Your day rolls over at your **wake time**, not midnight, so a bottle at 1am still counts toward yesterday if you haven't gone to sleep yet.

## History & weekly summary

The last 14 days render as bars colored by how close you got to *that day's* target (targets change day to day, so this isn't a flat percentage). A streak counter tracks consecutive 90%+ days. Below that, a weekly card shows your 7-day average %, best day, and what share of your target was heat-driven that week.

## Evening cutoff nudge

Logging 24 oz or more within two hours of your set sleep time triggers a brief, non-judgmental toast — a reminder, not a warning.

## Optional pace nudges

Off by default. If enabled in Settings, the app requests browser notification permission and checks three times a day (noon, 3pm, 6pm) — if you're behind pace at that moment, you get one gentle nudge per checkpoint, never more.

## Training day auto-sync (GrindFlow / Volume)

If you use GrindFlow for strength training, enable "Training day auto-sync" in Settings. Hydro SD reads GrindFlow's own `forge_state` localStorage record, looks for a workout session dated today (finished or in-progress with at least one completed exercise), and maps the average logged RPE to an intensity:

- avg RPE ≤ 5 → light (+12 oz)
- avg RPE 6–7 → normal (+20 oz)
- avg RPE ≥ 8 → brutal (+32 oz)

Two important notes:

- **Same-origin requirement**: this only works if both apps are opened from the same web address (same domain), since browsers never share `localStorage` across origins. If they're on different domains, sync silently finds nothing and the manual toggle keeps working exactly as before.
- **Manual always wins**: tapping the training toggle yourself on any given day marks that day "manual" and auto-sync will not override it until the next day.

## Data & privacy

Everything — settings, daily logs, forecast cache — is stored locally in your browser via `localStorage`. Nothing is sent anywhere except the one daily request to Open-Meteo for the forecast high. There's no account, no server, no analytics.

## Customizing

Open Settings (gear icon, top right) to change: base ounces, location (or tap "Use my current location"), wake/sleep times, default training intensity, your container list, pace nudges, and training auto-sync.
