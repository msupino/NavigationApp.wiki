# Nav-waypoints dataset

## Overview

`docs/nav-waypoints.json` is the file that powers the **Show Navigation Waypoints** overlay, nav-waypoint matches in the toolbar search box, and the snap-on-drop / snap-on-drag behavior on the map. It contains the 256 published Israeli VFR reporting points with their Hebrew and English names and WGS84 coordinates. The file is loaded once on first activation of the overlay or search, then cached by the service worker for offline use.

## Source

The 256 reporting points come from the **ForeFlight Israel Base Pack** by Tomer Goldenberg — https://www.foreflightisrael.xyz/. That pack is itself derived from the official Israel **AIP / VFR chart published by CAAI** (the Civil Aviation Authority of Israel). NavAid extracts the reporting-point subset, normalises field names, and bundles it as a single JSON file at `docs/nav-waypoints.json`.

## File location

`docs/nav-waypoints.json` — bundled with the deployed app, fetched lazily by the browser the first time the overlay or search is activated. URL pattern: `nav-waypoints.json?v=N` (this dataset fetch URL invalidates the service-worker cache when the dataset changes; it is separate from the `docs/index.html` cache-bust placeholders that Deploy rewrites automatically).

## Format

A single top-level object with a `waypoints` array. Each entry is:

```json
{
  "name": "AAKKO",
  "he": "עכו",
  "lat": 32.91861111111111,
  "lng": 35.09638888888889
}
```

Field semantics:

- `name` — published 5-letter ICAO-style identifier (English, ALL CAPS).
- `he` — Hebrew label as printed on Israeli charts (UTF-8).
- `lat`, `lng` — decimal degrees, **WGS84**.

There are exactly 256 entries, verifiable from the repo root via:

```bash
node -e 'console.log(JSON.parse(require("fs").readFileSync("docs/nav-waypoints.json","utf8")).waypoints.length)'
```

The file is unsorted — search and overlay code use linear scans (cheap at this size).

## How NavAid uses it

1. **Overlay** - when **Show Navigation Waypoints** is on (default), every entry is drawn as a small dot on the map. The 5-letter `name` (or `he` in the Hebrew UI) appears at higher zoom levels.
2. **Snap** — drop or drag a waypoint within ~18 px of an entry and NavAid snaps to its `lat` / `lng` and adopts the `name`.
3. **Search** — the toolbar search box matches both `name` and `he`. Results render as `primary / alt` (locale-aware).
4. **Hide-on-overlap** — a placed waypoint at (approximately) the same coordinates as a nav waypoint hides the latter's dot. The check is proximity-based, so a renamed placed waypoint still hides the dot.

## Updating the dataset

When the AIP changes or new reporting points are added by CAAI:

1. Pull the latest pack from https://www.foreflightisrael.xyz/.
2. Re-extract the reporting-point set and convert it to the format above. Keep `name` ALL-CAPS and `he` UTF-8.
3. Replace `docs/nav-waypoints.json` in a PR.
4. **Bump the dataset URL version** - increment `nav-waypoints.json?v=N` in the app defaults / locale strings so existing PWA installs re-fetch.
5. Bump `CACHE = 'navaid-vN'` in `docs/sw.js` only if the service-worker logic itself changes.

Keep the entry count and the format consistent — a clean diff makes review easy.

## License & attribution

- The **ForeFlight Israel Base Pack** is © Tomer Goldenberg / ForeFlight Israel and is published for personal pilot use. NavAid bundles a derivative subset with attribution.
- The underlying **AIP** data is © CAAI / Israeli MoT. ICAO publishes equivalent metadata on its public reporting-point database.
- For commercial / public deploys, secure permission from the chart provider per the same rules as the CVFR chart layers.

## See also

- [Architecture](Architecture)
- [Map Layers](Map-Layers)
- [Settings and Persistence](Settings-and-Persistence)
