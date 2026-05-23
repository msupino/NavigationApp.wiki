# Changelog

The authoritative changelog lives in [`CHANGELOG.md`](https://github.com/msupino/NavigationApp/blob/main/CHANGELOG.md) in the repo. Highlights since the HTML5 rewrite:

## Recent dev — in progress

- Bug-fix batch — issues [#66](https://github.com/msupino/NavigationApp/issues/66)…[#69](https://github.com/msupino/NavigationApp/issues/69): waypoint-delete leg shift, rotate dial pointercancel, flight-plan speed clear, rotate-dial debounce.
- Google Earth export uses per-leg altitudes; route line + waypoints clamped to ground.
- Rotate dial tap cycles 0° / 90° / 180° / 270°.
- Issues batch [#57](https://github.com/msupino/NavigationApp/issues/57)…[#62](https://github.com/msupino/NavigationApp/issues/62): import validation, flight-plan altitude cascade, timestamped JSON filename, PNG export CORS path, SW navigation response cloning.

## v1.268 — Bilingual + rotation polish

- **Bilingual UI**: Hebrew root (`/`), English at `/?lang=en`; full string localisation; language picker.
- **Map rotation**: 360° compass dial, bearing persisted; PNG export forces north-up.
- **Nav-waypoint search**: type to jump; Hebrew + English match; outside-click closes; Escape clears.
- **Hebrew nav-waypoint names**: 238 points with `he` field; `nav-waypoints.json` cache-busted.
- `⟳` button rotates waypoint name labels 90°.
- **Google Earth tour** (renamed from "Fly Route"): confirm-then-save, timestamped filename.
- **Export / Import** rename (was Save / Load).
- **Flight Plan modal**: editable Speed and Altitude columns; Print button.
- Toolbar collapse persistence across reloads and language switches; defaults collapsed on first visit.
- Layer picker: `OSM` → `OpenStreetMap` (with migration).
- SW cache bumped to `navaid-v3` / `v4`.

## 2026-05-21

- **PR #11** — Editable flight-plan names; **Fly Route** writes Google Earth KML tour.
- **PR #10** — Short / empty notes stay landscape (56 px min width).
- **PR #9** — Split `app.js` into five ordered modules (`core` / `draw` / `interact` / `io` / `ui`); route-info panel into toolbar footer; layer picker into toolbar.
- **PR #8** — PWA install + manifest + offline service worker + app icons; toolbar collapse on phones; per-note Rectangle / Oval; `exportPNG` timeout + failed-tile warning.
- **PR #7** — Max-quality PNG export at the layer's max native zoom (z13 for CVFR).
- **PR #6** — Draggable A3 / A4 page frame.
- **PR #5** — New `og-preview.jpg` (bottom-to-top route).
- **PR #4** — Production promote: snapping, modes, name toggle.
- **PR #3** — Nav-waypoint snap on drop + drag; toolbar copy polish.
- **PR #2** — NavAid rebrand, Pages workflow (`main` → `/`, `dev` → `/staging/`); "Show Nav Waypoints" overlay.

## Pre-rewrite

- **PR #1** — Original Unity 2019 plotter — closed unmerged, lives on `original-plotter` branch.

---

See [`CHANGELOG.md`](https://github.com/msupino/NavigationApp/blob/main/CHANGELOG.md) for the full record.
