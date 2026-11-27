# Overlap — spec

Web rebuild (installable on iPhone) of an Android app `com.overlap.clock` ("Time Zone Overlap").
Read this file first before changing anything. Everything lives in `index.html` (HTML + CSS + JS, no build step).

## What it does
A world clock that answers one question: **when are all my locations at work at the same time?**

- Up to **6 locations**. One is **Home**; the dial and "ahead/behind" are relative to Home.
- **24-hour dial** (Home time). Midnight top, 6 right, noon bottom, 18 left.
  - Light/dark wedge = daylight 06:00–18:00 vs night.
  - One thin coloured ring per location = that location's working hours, mapped onto Home's day (handles DST, weekends, hours past midnight).
  - **Green band** = overlap: every location at work.
  - Coloured dots on the outer edge = each other location's own clock position.
  - **Knob** (Home colour, shows Home's 3-letter code) = selected time. Drag it round the ring (or tap the ring) to scrub; snaps to 15 min. Dashed trail shows offset from now.
- Centre: selected Home time, weekday + "X h later/earlier" when scrubbing, "N of M at work".
- **Next overlap** button: jumps to the start of the next window where everyone is at work (searches 8 days, 15-min steps). **Now** resets.
- **List rows**: colour dot, name, phase icon (briefcase = at work, sun = day, moon = night), home icon, "X h ahead/behind", local time, weekday chip (+ "tomorrow/yesterday" if the date differs from Home).
  - Tap row → actions: Set as home, Rename (name + 3-letter dial label), Colour (12 swatches), Working hours (own override), Remove.
  - Swipe left → remove, with **Undo** toast (4 s). Last location can't be removed.
- **Add location**: search sheet. Curated city list grouped by region; typing also searches every IANA time zone ("Other time zones"). Duplicate → "already in your list".
- **Working hours** (clock icon, top right): standard start/end for everyone (default 09:00–17:00, ±30 min steppers), "Mon–Fri only" toggle (default on). Locations can override with own hours. End < start = runs past midnight (counts toward the day it started).
- **Settings** (sliders icon, top left): 24-hour clock toggle, theme Auto/Light/Dark, reset everything.

## Data model (localStorage key `overlap.v1`)
```json
{
  "cities": [{"name":"Salzburg","zone":"Europe/Vienna","code":"SZG","color":"#5fb8ff","hours":null}],
  "home": 0,
  "work": {"start": 540, "end": 1020, "weekdaysOnly": true},
  "h24": true,
  "theme": "auto"
}
```
Minutes are minutes after local midnight. `hours: null` = use standard `work` hours; otherwise `{start,end}`.
First launch: Home = device time zone (+ New York, Tokyo as starters).
Storage is per device/browser. No server, no account, no tracking.

## Key functions (in `index.html`)
| Function | Purpose |
|---|---|
| `parts(zone, ms)` | Local date/time pieces via `Intl.DateTimeFormat` (cached per zone) |
| `offsetMin(zone, ms)` | UTC offset in minutes at that instant (DST-correct) |
| `atWork(city, ms)` | Within hours + weekday rule, incl. past-midnight shifts |
| `runs(dayStart, pred)` | 15-min slots across Home's day → arcs for dial |
| `drawDial()` | Builds the SVG dial (radii constants `R_*`) |
| `renderList()` / `attachSwipe()` | Rows, tap → actions, swipe → remove |
| `nextOverlap()` | Finds next all-at-work window |
| `PLACES` | Curated city list `[name, zone, code, region]` — add cities here |
| `PALETTE` | 12 location colours |

## Files
- `index.html` — the app
- `manifest.json` — name, icons, standalone display (for Add to Home Screen)
- `sw.js` — offline cache. **Bump `VERSION` after any change** so installed copies update.
- `icons/` — app icons (180 = iPhone home screen)
- `fonts/` — Bitcount (pixel digits) + JetBrains Mono, both SIL Open Font License, subset to Latin-1 woff2. Taken from the original APK.

## Not carried over from Android (platform limits)
- Home-screen widget (iOS widgets need a native app).
- Ambient light sensor colour shift and "glass" tilt/drift effect (no sensor API in iOS Safari). Replaced by Auto light/dark theme.
- Original exact colours/radii: the APK couldn't be fully decompiled, so layout and colours are a faithful reinterpretation from strings/resources, not a pixel copy.

## Ideas / backlog
- Drag to reorder rows.
- Share a meeting time (copy "15:00 Salzburg / 14:00 London / 09:00 NYC").
- Per-location weekend (e.g. Fri–Sat for Dubai/Tel Aviv).
- Export/import settings as JSON (move between phones).
