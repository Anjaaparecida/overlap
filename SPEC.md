# Overlap — spec

Web rebuild (installable on iPhone) of an Android app `com.overlap.clock` ("Time Zone Overlap").
Read this file first before changing anything. Everything lives in `index.html` (HTML + CSS + JS, no build step).

## What it does
A world clock that answers one question: **when are all my locations at work at the same time?**

- Up to **10 locations** (was 6 in v1). One is **Home**; the timeline and "ahead/behind" are relative to Home.
- **Timeline** (replaced the original round dial in v2 for readability):
  - Every city row has a 24-hour bar. All bars use the **Home day (00–24 Home time)**, so columns line up and you read straight down.
  - Bar layers: dark = night, lighter = local daylight 06–18, city colour = that city's working hours (handles DST, weekends, hours past midnight). Guide lines at 06/12/18 sit behind the colour.
  - Weekends (when Mon–Fri only is on): usual hours shown as a **dashed outline** in the city colour; row subtitle adds "· weekend"; top says "weekend · no working hours" when every location is in its weekend.
  - Legend under the axis explains the layers ("usual hours (weekend)" only appears when relevant).
  - **Green frame** (repeated on every bar) = overlap: every location at work.
  - **White line** = selected time; dashed line = now (only while scrubbing on the same day).
  - Drag horizontally on any bar to scrub; snaps to 15 min; within ~7 min of now snaps back to live. Axis below the list: 00/06/12/18/24 (or 12a/6a/12p/6p).
- Top: big selected Home time, weekday + "X h later/earlier" when scrubbing, "N of M at work".
- **Next overlap** button: jumps to the start of the next window where everyone is at work (searches 8 days, 15-min steps). **Now** resets.
- **List rows**: colour dot, name, phase icon (briefcase = at work, sun = day, moon = night), home icon, "X h ahead/behind", local time, weekday chip (+ "tomorrow/yesterday" if the date differs from Home).
  - Tap row → actions: Set as home, Rename (name + 3-letter code, shown in the options sheet title), Colour (12 swatches), Working hours (own override), Remove.
  - Swipe left (on the row, not the bar) → remove, with **Undo** toast (4 s). Last location can't be removed.
  - **Hold ~0.4 s, then drag up/down → reorder.** Order is saved; Home stays Home.
- **Add location**: search sheet. Curated city list grouped by region; typing also searches every IANA time zone ("Other time zones"). Duplicate → "already in your list".
- **Working hours** (clock icon, top right): standard start/end for everyone (default 09:00–17:00, ±30 min steppers), "Mon–Fri only" toggle (default on). Locations can override with own hours. End < start = runs past midnight (counts toward the day it started).
- **Settings** (sliders icon, top left): 24-hour clock toggle, theme Auto/Light/Dark, **Export / Import settings**, reset everything.
  - Export: JSON file `overlap-settings-YYYY-MM-DD.json` via iOS share sheet (Save to Files / iCloud), download fallback elsewhere. Format `{app:"overlap", format:1, exported, state}`.
  - Import: picks a JSON file, validates every field (unknown zones dropped, max 10), asks before replacing.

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
| `atWork(city, ms, ignoreWeekday)` / `inHours()` / `weekendNow()` | Within hours (+ weekday rule unless ignored), incl. past-midnight shifts |
| `runs(dayStart, pred)` | 15-min slots across Home's day → bar segments |
| `renderList()` | Rows + timeline bars + axis |
| `startScrub()` | Horizontal drag on a bar → selected time |
| `attachRowGestures()` / `beginLift()` / `moveLift()` / `endLift()` | Tap → actions, swipe → remove, long-press drag → reorder |
| `exportSettings()` / `sanitize()` | Backup file out / validated import |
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

## Changelog
- v4 (sw `overlap-v4`): UI fixes — Undo toast fully hidden, Next overlap centred, weekend outline + label, legend, stronger day/night contrast, guide lines behind work colour.
- v3 (sw `overlap-v3`): max locations 6 → 10.
- v2 (sw `overlap-v2`): timeline replaces dial; long-press reorder; export/import settings.
- v1: first web rebuild (dial).

## Ideas / backlog (discussed with Anja)
- Declined for now: share a meeting time as text; per-location weekend (Fri–Sat); extra curated places (Fortaleza/Cumbuco/Puerto Vallarta/Lo de Marcos — add via search + rename; Lo de Marcos = America/Bahia_Banderas, NOT Mazatlan).
