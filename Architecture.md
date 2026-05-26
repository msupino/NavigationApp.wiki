🇮🇱 [עברית](Home-he)

# Architecture

NavAid is plain HTML / CSS / JavaScript on top of Leaflet. **No build step**, no bundler, no transpiler. What ships in `docs/` is exactly what runs.

## File layout

```
docs/
├── index.html            # Hebrew default entry; redirects/sets ?lang on load
├── he/
│   ├── index.html        # Stable Hebrew URL (redirect)
│   └── strings.js        # Hebrew i18n dictionary
├── en/
│   └── strings.js        # English i18n dictionary
├── style.css
├── core.js               # Globals, state, Leaflet map, geo utilities
├── draw.js               # All canvas rendering (waypoints, legs, notes, nav/airfields, page frame)
├── interact.js           # Hit-testing, mouse/touch handlers, drag, inspector
├── io.js                 # Save/Load JSON, PNG export, Flight Plan modal, KML
├── ui.js                 # Toolbar wiring, layer picker, rotate dial, bootstrap
├── sw.js                 # Service worker (PWA caching)
├── manifest.json         # PWA manifest
├── nav-waypoints.json    # 256 Israeli VFR reporting points (he + en names), see [Nav-waypoints dataset](Nav-Waypoints-Dataset)
├── airfields.json        # 16 Israeli airfields + BYOP plate filenames, see [Airfields dataset](Airfields-Dataset)
├── robots.txt
├── sitemap.xml
├── BingSiteAuth.xml      # Bing webmaster verification
├── favicon.svg
├── icon-192.png, icon-512.png   # PWA icons
└── og-preview.jpg
```

## Module load order

`<script>` tags in `index.html` load in this exact order — there are no `import`s:

```text
strings.js (locale-specific)
  └── sets window.S = { … } for i18n
core.js
  └── window.NavAid namespace, map = L.map(...), helpers
draw.js
  └── draw(), scheduleDraw() (rAF-coalesced)
interact.js
  └── canvas overlay event handlers, hit-test, drag
io.js
  └── save/load, exportPNG, flight plan, KML
ui.js
  └── toolbar wiring, layer picker, rotate dial, bootstrap
```

Each module attaches its public surface to `window.NavAid` or relies on a globally-defined function from a previous module. There is no module system.

## State

A single global namespace `window.NavAid` plus a few module-local variables. The core state shape:

```js
{
  waypoints: [{ lat, lng, name }],
  legs:      [{ inboundAltitude, outboundAltitude, flightSpeed,
                inLabel: { a, p }, outLabel: { a, p } }],
  notes:     [{ lat, lng, text, color, shape }]
}
```

The number of `legs` is always `max(0, waypoints.length - 1)`.

## Draw pipeline

Rendering happens on a `<canvas id="overlay">` positioned over the Leaflet map. Leaflet handles tiles + zoom/pan; NavAid draws everything else.

Each `draw()` call:

1. Resize the canvas to match map size.
2. Clear.
3. Project all positions via `map.latLngToContainerPoint(...)` to current pixel coords.
4. Paint **in this order** (back to front):
   - Navigation waypoints (if toggle on).
   - Airfields (if toggle on).
   - Legs (line, arrow, mid-leg distance badge, return arrow if toggle on, halo if highlight-diff).
   - Waypoints (circle + name / number).
   - Notes (background, then text).
   - Page frame (dashed rectangle if A3/A4 active).
5. Persist state if not exporting.

`draw()` is wrapped by `scheduleDraw()` which collapses multiple calls into a single `requestAnimationFrame`, avoiding redraw churn during pan/zoom/rotate.

## Hit testing

`interact.js` mirrors the paint order **in reverse** so the topmost element wins. Click coordinates are converted to map container pixels; each element type has a `hit*` function. The order is currently:

```
hitNote -> hitWaypoint -> hitLegLabel -> hitLeg -> hitPageFrame
```

This matches the paint order so overlapping notes remain selectable above waypoints.

## Map rotation

Via the `leaflet-rotate` plugin. The dial is a custom DOM control next to Leaflet's zoom buttons. The `rotate` event triggers `refreshDial()` + `scheduleDraw()` and persists `map.getBearing()` to `localStorage` (suppressed during export).

## PNG export pipeline

Implemented in `io.js`:

1. Snapshot the current page-frame geometry.
2. Choose the target tile zoom: highest native zoom that keeps the rotated bounding box ≤ 10 000 × 10 000 px.
3. Build a tile grid covering the rotated frame.
4. Clip flight-maps.com tile requests to published chart bounds and fetch each tile (direct for OSM / Esri; via `images.weserv.nl` for flight-maps.com). HTTP 404 tiles are expected blanks and are skipped.
5. Composite tiles onto an offscreen canvas, honoring the Map opacity slider.
6. Project + draw the overlay on top, including Navigation Waypoints and Airfields when enabled.
7. Convert to a Blob, unlock map interaction, and trigger download.

## Service worker

See [Service Worker](Service-Worker).

## Internationalization

See [Bilingual UI](Bilingual-UI). At the DOM level: `data-i18n="key"` / `data-i18n-title="key"` / `data-i18n-placeholder="key"` attributes read from `window.S`. There is no MessageFormat / ICU; just string lookups.

## Build / deploy

No build. The `docs/` folder is the artifact. A GitHub Actions workflow assembles `main/docs/` -> `/` and `dev/docs/` -> `/staging/`, rewrites `?v=` and `NavAid.version` to the branch short SHA, and publishes to GitHub Pages. See [Deployment](Deployment).