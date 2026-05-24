# Features

A guided tour of what NavAid can do, organised by toolbar section.

## Hero overview

![NavAid in English](img/01-overview-en.jpg)

The toolbar (top-left, draggable) is grouped into collapsible sections:

| Section | Purpose |
| --- | --- |
| **Edit** | Add waypoints, add notes |
| **Map** | Base layer picker, Navigation Waypoint / airfield search, and overlays |
| **Route** | Reverse / clear / fit / export / import / flight plan / charts browser / open in Google Earth, plus per-leg toggles |
| **Display** | Waypoint name visibility, label transparency, map opacity, waypoint size, leg arrow size, magnetic variation |
| **Print** | A3 / A4 page frames + Save PNG |

The language picker (🌐) sits above the sections; it's a quick toggle, not part of any section.

Below the sections you'll see live totals — **Waypoints**, **Legs**, **Distance**, **Total time** — and the app version.

## Routes

- **Add Waypoint** — click the map to drop a numbered waypoint; legs are drawn between them automatically.
- **Edit** — with no mode active, click or drag any existing waypoint, leg, or note to select it; the inspector opens on the right.
- **Reverse Route** — invert direction. Each leg's altitude pair swaps and waypoint name text is rotated 180° so a chart held the other way still reads upright.
- **Snap to published points** - drop or drag a waypoint near a published Israeli VFR reporting point or airfield and NavAid snaps it to the exact coordinates. Airfields adopt the ICAO code; nav-waypoints adopt the localized name.
- **Fit** — frame the entire route in the visible area.
- **Clear map** — remove all waypoints and notes (with a confirmation prompt).

## Notes

- **Add Note** — drop a free-text annotation box at the click point.
- Inspector lets you change the **shape** (rectangle or oval), **colour**, and **text**.
- Notes can be dragged anywhere; their colour follows the same yellow-with-opacity styling as label backgrounds, or you can pick a custom colour.

## Map layers

- **CVFR** (default) — Israeli combined VFR chart from flight-maps.com.
- **Navigation**, **Low Alt**, **Helicopters** — additional flight-maps.com chart series.
- **Satellite (Esri)** — World Imagery.
- **OpenStreetMap**.

The selected layer is remembered across reloads. See [Map Layers](Map-Layers) for details.

## Navigation waypoints and airfields

- **Show Navigation Waypoints** overlays 256 Israeli VFR reporting points, each with Hebrew + English names.
- **Show Airfields** overlays 16 published Israeli airfields as blue triangle markers.
- Labels appear at higher zoom; below that you see only the dot or triangle.
- A placed waypoint hides any nav-waypoint or airfield marker sharing its position (proximity-based, so it still works after rename).
- The **search** box matches nav-waypoint Hebrew / English names and airfield ICAO / English / Hebrew labels, with airfields listed first.
- Snap-on-drop and snap-on-drag use both datasets; airfields take priority when both are nearby.

See [Nav-waypoints dataset](Nav-Waypoints-Dataset) and [Airfields dataset](Airfields-Dataset) for source / update procedures.

## Airfield charts

### Charts toolbar button

The **🗺️ Charts** button in the Route section opens a standalone modal listing every airfield that has published charts. Each airfield is a collapsible section; expand it to see chips grouped by category. No waypoint needs to be selected.

### Inspector charts panel

Click a waypoint whose name matches an airfield ICAO code (e.g. `LLBG`, `LLHA`). If that airfield has published charts in the BYOP dataset, the inspector shows a **Charts** section with chips grouped by category:

| Category | Meaning |
| --- | --- |
| Approach | Instrument approach plates (ILS, LOC, VOR, NDB per runway) |
| SID | Standard Instrument Departures |
| STAR | Standard Terminal Arrivals |
| Ground | Ground movement / parking diagrams |
| VFR / Airport | VFR aerodrome chart, circuit pattern, text info |
| Other | ATC / SMAC documents, misc |

Click any chip to open the PDF in a full-screen modal viewer:

- **Close** (or **Esc**) — dismiss the viewer and return to the inspector.
- **Download** — save the PDF locally.
- **Open in new tab** — open the PDF in a separate browser tab.

The PDFs are served from GitHub Pages CDN (`docs/byop/`) and rendered in the browser's built-in PDF viewer. Charts are © CAAI / Ministry of Transport.

![Airfield charts in inspector](img/05-charts.jpg)

## Per-leg controls

The **Route** section has three toggle switches that apply to every leg:

- **Show return path** — also draws the outbound (reverse-direction) tick / arrow.
- **Show leg dist** — yellow distance badge in the middle of each leg.
- **Highlight diff** — purple halo on legs whose **altitude OR speed** differs from the adjacent leg, marking climb / descent / acceleration points.

## Display

- **Show Waypoint names** — when off, waypoints render as plain numbered circles. When on, the name (or the sequence number if no name set) is drawn inside the circle. Snapped nav waypoints carry their published name automatically.
- **⟳** — rotate all waypoint name labels 90° (useful if you want labels reading along the route).
- **Label Transparency** slider - opacity of every label background.
- **Map opacity** slider - base map brightness on screen and in PNG export.
- **Waypoint size** slider — waypoint name / number font + circle size.
- **Leg arrow size** slider — size of each leg's info marker (heading / altitude / time).
- **Mag var** — magnetic variation in the **value-added-to-true** convention. Israel ≈ −5°. The hint text shows the conventional `(5°E)` form.

## Map rotation

A small compass dial sits next to the zoom buttons (Google-Earth-style).

- **Drag** the dial — set any bearing.
- **Tap** the dial — cycle 0° / 90° / 180° / 270°.
- The route overlay tracks the rotation. Bearing is persisted across reloads.
- PNG export preserves the current map bearing and restores normal map interaction after export.

## Inspector

Clicking a waypoint, leg label, or note opens the inspector on the right edge of the screen. The title doubles as the editable name. Editing a leg's altitude propagates along the same cruise level until a different altitude already exists.

## Flight plan

The **📋 Flight plan** button opens a per-leg table modal. Columns:

| # | From | To | Hdg | Dist (NM) | Speed (kt) | Alt (ft) | Time |

Speed and altitude are editable inputs; time and totals update live. **Print** sends the table to the OS print dialog (PDF or paper).

![Flight Plan modal](img/04-flight-plan.jpg)

## Export & import

- **⬇ Export** — JSON file with the full route + notes. Filename is timestamped.
- **⬆ Import** — load a route JSON.
- **⬇ Save PNG** - A3 / A4 framed map + route as a high-resolution PNG. Map opacity is honored, airfields/nav-waypoints are included when enabled, map interaction is locked during export, and flight-maps.com 404 tiles outside chart coverage are skipped silently. Tiles from flight-maps.com are pulled through `images.weserv.nl` so the export canvas stays CORS-clean; OSM and Esri tiles support CORS directly.
- **✈️ Open route in Google Earth** — KML tour (`gx:Tour`) flying the route at the per-leg altitudes from your flight plan; the route line and waypoints are clamped to the ground. See [Google Earth](Google-Earth).

## Bilingual UI

NavAid ships a fully translated Hebrew UI (RTL) and English UI. Switch via the language picker in the toolbar. See [Bilingual UI](Bilingual-UI).

![NavAid Hebrew UI](img/02-overview-he.jpg)

## PWA / Offline

NavAid registers a service worker and a Web App Manifest, so you can install it to your phone or desktop and use it without an internet connection (the app shell + the last-loaded chart tiles are cached). See [Offline and PWA](Offline-and-PWA).
