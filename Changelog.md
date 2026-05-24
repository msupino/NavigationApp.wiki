# Changelog

The authoritative changelog lives in [`CHANGELOG.md`](https://github.com/msupino/NavigationApp/blob/main/CHANGELOG.md) in the repo. Highlights since the HTML5 rewrite:

## v1.1 — Plates viewer + bug-fix batch

- **Airfield charts viewer** (#105): clicking a waypoint whose name matches an airfield ICAO shows its BYOP charts in the inspector, grouped by category (Approach, SID, STAR, Ground, VFR/Airport, Other). Click a chip to open the PDF in a full-screen modal with Close, Download, and Open-in-Tab.
- **Charts toolbar button** — 🗺️ button in the Route section opens a standalone modal listing all airfields with BYOP plates in collapsible per-airport sections, grouped by category. No waypoint selection required.
- **BYOP PDFs moved from Git LFS to `docs/byop/`** — served directly from GitHub Pages CDN (no monthly bandwidth quota). 14 charts with `Rotate:270` metadata flattened upright via `qpdf --flatten-rotation`.
- **Escape key** closes Flight Plan, orientation picker, and charts viewer modals (#86).
- **Google Earth mode selection** — Web vs App choice on download (#128).
- **A3/A4 auto-fit** — `fitPageFrame()` zooms the page frame to the route bounds (#119).
- **Removed unused `normLegLabel()`** from core.js (#126).
- **Mag var clamping** — the clamped value is written back to the input field (#85).
- **Language bootstrap** preserves existing query-string parameters (#87).
- **Search dropdown** splits the 12-slot budget evenly (6 nav-waypoints + 6 airfields) instead of filling with one type (#124).
- **PR preview deployments** — any open PR targeting `main` or `dev` is auto-deployed to `/pr/NNN/` and `/branch/BRANCH_NAME/`.
- **Lint gate** in deploy.yml — build and deploy only proceed after a lint pass.
- **Cancel-in-progress** enabled on the Pages deploy group so a burst of pushes cancels stale builds.
- **Review workflow** — ESLint, Semgrep, CodeQL, and Lighthouse run on every push and PR (advisory, not blocking).

## v1.0 - PR #97 promotion bundle

- **Toolbar UX:** language picker is always visible; GitHub and Wiki footer links were added; Hebrew UI keeps those brand names in English; leg inspector titles use `From -> To`.
- **Bug-fix batch:** issues #70-#75 fixed drag cleanup, note hit-testing, retryable dataset fetches, corrupt-route preservation, PNG export locking, and invalid rotation persistence.
- **Export fixes:** map opacity is honored in PNG export (#77); flight-maps.com tile grids are clipped to chart bounds and HTTP 404 tiles are skipped silently (#79); Airfields are included in PNG export overlays.
- **Strict validation:** route, nav-waypoint, and airfield JSON validation requires documented fields and correct types while allowing extras (#101). Corrupt saved `navaid.route` data is preserved with a user warning instead of overwritten.
- **Airfields:** `docs/airfields.json` adds 16 `LL*` airfields, a **Show Airfields** overlay, blue triangle markers, ICAO / English / Hebrew search, snap-on-drop / drag, hide-on-overlap, and `plates` filename metadata for future inspector integration.
- **Google Earth:** KML flythrough camera tilt is fixed at **70°**.
- **CI / Deploy:** CI lint checks JS, JSON, XML, HTML, cache-bust consistency, and service-worker cache naming. Deploy rewrites `?v=` and `NavAid.version` to the branch short SHA; both workflows support manual dispatch, and Deploy queues runs with `cancel-in-progress: false`.
- **BYOP plates:** repo root `byop/` contains 141 PDFs via Git LFS (~133 MB) from the ForeFlight Israel Base Pack `02-25` / CAAI AIP snapshot. They are not served by Pages and are not opened by the app yet; UI integration is tracked separately (#105).

## v1.268 - Bilingual + rotation polish

- **Bilingual UI**: Hebrew root (`/`), English at `/?lang=en`; full string localisation; language picker.
- **Map rotation**: 360° compass dial, bearing persisted; PNG export handles rotated views.
- **Nav-waypoint search**: type to jump; Hebrew + English match; outside-click closes; Escape clears.
- **Hebrew nav-waypoint names**: 256 points with `he` field; `nav-waypoints.json` cache-busted.
- `⟳` button rotates waypoint name labels 90°.
- **Google Earth tour** (renamed from "Fly Route"): confirm-then-save, timestamped filename.
- **Export / Import** rename (was Save / Load).
- **Flight Plan modal**: editable Speed and Altitude columns; Print button.
- Toolbar collapse persistence across reloads and language switches; defaults collapsed on first visit.
- Layer picker: `OSM` -> `OpenStreetMap` with migration.
- SW cache bumped to `navaid-v3` / `v4`.

## 2026-05-21

- **PR #11** - Editable flight-plan names; **Fly Route** writes Google Earth KML tour.
- **PR #10** - Short / empty notes stay landscape (56 px min width).
- **PR #9** - Split `app.js` into five ordered modules (`core` / `draw` / `interact` / `io` / `ui`); route-info panel into toolbar footer; layer picker into toolbar.
- **PR #8** - PWA install + manifest + offline service worker + app icons; toolbar collapse on phones; per-note Rectangle / Oval; `exportPNG` timeout + failed-tile warning.
- **PR #7** - Max-quality PNG export at the layer's max native zoom (z13 for CVFR).
- **PR #6** - Draggable A3 / A4 page frame.
- **PR #5** - New `og-preview.jpg` (bottom-to-top route).
- **PR #4** - Production promote: snapping, modes, name toggle.
- **PR #3** - NavAid rebrand, Pages workflow (`main` -> `/`, `dev` -> `/staging/`); "Show Navigation Waypoints" overlay.
- **PR #2** - Initial HTML5 deploy pipeline and staging/production split.

## Pre-rewrite

- **PR #1** - Original Unity 2019 plotter - closed unmerged, lives on `original-plotter` branch.

---

See [`CHANGELOG.md`](https://github.com/msupino/NavigationApp/blob/main/CHANGELOG.md) for the full record.
