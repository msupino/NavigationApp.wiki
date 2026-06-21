🇮🇱 [עברית](Toolbar-he)

# Toolbar

The toolbar sits at the top-left of the map. Drag it by the **⋯** handle, collapse it with the hamburger toggle, switch language with the 🌐 selector. Each control persists its state to `localStorage` (see [LocalStorage Schema](LocalStorage-Schema)).

## Section layout

Sections collapse to a single header row when closed; opening one closes the others (accordion). Each section's open / closed state survives a reload under `navaid.sec.<name>`.

| Order | Section | Contents |
|---|---|---|
| 1 | **Edit** (✏️) | Add waypoint, Add note, Find, Reverse route, Undo, Clear map, Fit to screen, Reset all marker positions, Reset all waypoint names, Clear store |
| 2 | **View/Set** (👁) | Base layer + overlay toggles (nav-WP, airfields, VOR + VOR ref, waypoint names, cumulative time, drift lines, freq changes, return path, mid-leg distance, highlight diff, keep kites inside leg, MSA, mandatory reports, snap to nearest), magnifier |
| 3 | **Display** (👁) | Light mode + sliders: label opacity, map opacity, waypoint size, leg arrow size, leg line width, drift line width |
| 4 | **Charts** (📋) | Templates, Flight plan, Freq table, Alt pairs, Airport charts |
| 5 | **Export/import** (📤) | Export (JSON / GPX / PLN / FDR), Import (JSON / GPX / PLN), Saved routes, Share link, Open in Google Earth |
| 6 | **Weather** (🌦) | Show SIGMET, Show wind + Fetch wind, IMS PWX wind/temp overlay, SIGWX charts viewer — see [Weather](Weather) |
| 7 | **Simulator** (✈) | Connect to simulator, sim URL, Follow aircraft, status |
| 8 | **Print** (🖨) | A3 / A4 page frame, Landscape / Portrait toggle, Save PNG |

## Edit

| Control | What it does |
|---|---|
| **✏️ Add waypoint** (A) | Click the map to drop a waypoint (snaps to a published nav-WP or airfield if the overlay is on). Click the button again to leave Add mode. |
| **📝 Add note** (N) | Click the map to drop a free-text note (rectangle or oval shape, color picker in the inspector). Click again to leave Note mode. |
| **🔍 Find** (Ctrl-F) | Opens the floating search overlay. Type any airfield ICAO, nav-WP code, or partial name (English or Hebrew). Multi-token query (e.g. `LLHZ BAZRA DEROR SHARO HADRA`) + Enter builds a full route. |
| **⇄ Reverse route** (R) | Flips the waypoint order; swaps inbound / outbound altitudes per leg and rotates name labels 180°. |
| **↶ Undo** (Ctrl-Z) | Steps back the last edit, move, or delete. |
| **🗑 Clear map** (C) | Removes every waypoint and note after confirmation. |
| **⌖ Fit to screen** (F) | Zooms the map so all waypoints are visible (capped so two close waypoints don't snap to a tight view). |
| **↺ Reset all marker positions** | Returns every leg's info-marker offset (heading / altitude / time kite) to its default spot. |
| **↺ Reset all waypoint names** | Sets each name to its nearest reference point, or clears it when off-grid. |
| **🗑 Clear store** (danger) | Wipes all NavAid data on this device — saved routes, the current route, and settings — after confirmation, then reloads clean. |

## View/Set

| Control | What it does |
|---|---|
| **Layer** | Base map: CVFR / Navigation / Low Alt / Helicopters / Satellite / OpenStreetMap. Persists to `navaid.layer`. See [Map Layers](Map-Layers). |
| **Show Waypoint Names** | Toggles waypoint name labels (off = empty circle). The `⟳` button rotates the labels around the waypoint. |
| **Show / Pin Navigation Waypoints** | Overlays the 172 published Israeli VFR reporting points. |
| **Show / Pin Airfields** | Overlays the 27 published Israeli airfields. |
| **Show VOR stations** | Overlays Israeli VOR/DME stations. Marker visibility is independent from radial/DME calculations. |
| **VOR ref** | Selects the VOR used for map, inspector and Flight Plan radial/DME readouts. Stays visible even when VOR markers are hidden. |
| **Show cumulative time** | A running total-flight-time kite after each leg. |
| **Show drift lines** | 10° drift reference lines at each leg end (thickness from the Drift line width slider). |
| **Show/Add Freq Changes** | Shows red rings on known ATC-change reporting points and creates / restores lightning callouts for matching route waypoints. Default: on. |
| **Snap to nearest point** (Force snap) | Every click snaps to the nearest airfield or nav-waypoint regardless of distance (otherwise an 18 px radius). |
| **Show return path** | Adds the reverse leg's data (outbound altitude / speed) under each forward leg. |
| **Show leg distance** | A small distance badge in the middle of each leg. |
| **Highlight altitude / speed diff** | Highlights legs whose altitude or speed differs from the adjacent leg. |
| **Show mandatory reports** | Badges route waypoints that are mandatory (חובה) reporting points. |
| **Keep kites inside leg** | Constrains per-leg info markers (kites) to stay within their leg. |
| **Show MSA** | Shows the minimum-safe-altitude row on each leg. |
| **🔍 Magnifying glass** (M) | Opens a loupe at the cursor (opens at **1×** — detail only; raise its zoom slider to magnify). **+ / −** adjust the loupe zoom while it's on. See [Features](Features#magnifier). |

> A floating **map legend** (airfield triangles, waypoint circles, ATC-change red rings) sits at the bottom-left of the map. It's UI-only and not exported to PNG.

## Display

| Control | Effect |
|---|---|
| **Light mode** | Switches the toolbar and panels to a light theme. |
| **Label opacity** | Background opacity of waypoint and leg labels. |
| **Map opacity** | Brightness of the base-map tiles (on screen and in PNG export). |
| **Waypoint size** | Scale of the waypoint circle and name label. |
| **Leg arrow size** | Scale of the leg indicator (heading / altitude / time). |
| **Leg line width** | Route line thickness. |
| **Drift line width** | Thickness of the 10° drift reference lines. |

> A hidden **Tuning Panel** (`?tune=1`) exposes every drawing constant. See [Tuning Panel](Tuning-Panel).

## Charts

| Control | What it does |
|---|---|
| **🧭 Templates** | Opens the route-templates picker: choose a ready-made route, set a cruise speed, **Build route** (replaces the current route after confirmation). |
| **📋 Flight plan** | Opens the flight-plan modal: per-leg distance, heading, time, fuel, optional Radial/DME; aircraft inputs (Gallons per Hour, Taxi/T.O. gal). Toggles the return route, exports CSV, prints. See [Flight Plan](Flight-Plan). |
| **📡 Freq table** | Searchable editor for local frequency defaults — override any call sign's frequency, reset a row, or restore originals. See [Frequency Changes](Frequency-Changes). |
| **🧭 Alt pairs** | Searchable table of the learned CVFR altitude pairs; Copy JSON to clipboard. |
| **🗺️ Airport charts** | Charts modal: accordion of airfields, each expands to plates grouped by category (Approach / SID / STAR / Ground / VFR / Other). Click a plate to open the in-app PDF viewer. |

## Export/import

| Control | What it does |
|---|---|
| **⬇ Export** | A format dropdown — **JSON** (NavAid route + notes), **GPX** (GPS track), **PLN** (MSFS / P3D flight plan), or **FDR** (X-Plane replay). Filename is timestamped. See [Print and Export](Print-and-Export). |
| **⬆ Import** | Loads a route from **JSON / GPX / PLN** (dispatched by file extension). Strict schema check for JSON; file size capped at 2 MB before parsing. |
| **💾 Saved routes** | Opens the route library to save / load / manage named routes. |
| **🔗 Share** | Copies a shareable URL that encodes the route in the query string (≤ 64 waypoints). |
| **✈️ Open in Google Earth** | Saves a `.kml` flythrough tour; prompts to open Pro (KML) or Web. See [Google Earth](Google-Earth). |

## Weather

Planning aids, layered on the map. Full detail in [Weather](Weather).

| Control | What it does |
|---|---|
| **Show SIGMET** | Overlays active SIGMET hazard areas (Israel region) + a count readout; click to decode. Mirrored from NOAA AWC. |
| **Show wind** | Per-leg wind arrows, route-wide wind readout, and the wind-triangle row in the leg inspector. Default route wind is calm (`000/0`, tunable). |
| **Fetch wind** | Pulls forecast winds aloft and sets a per-leg wind (midpoint + altitude). |
| **IMS wind/temp chart** | Overlays the IMS PWX wind/temperature chart — flight level (FL050/FL030), valid time (Z), **Sign opacity** slider (default 60 %) + reset, and the model-run time. |
| **🌐 SIGWX charts** | Opens an in-app viewer for IMS significant-weather charts by valid time (no map overlay). |

## Simulator

| Control | What it does |
|---|---|
| **Connect to simulator** | Polls a local SimConnect bridge (e.g. Little NavMap / cvfr-bridge) for live aircraft position. |
| **Sim URL** | Bridge address (default `http://localhost:2020`). |
| **Follow aircraft** | Keeps the map centred on the live aircraft position. |

## Print

| Control | What it does |
|---|---|
| **A3 / A4** | Toggles a printable page frame on the map. Click the same size again to remove the frame. |
| **▭ / ▯** | Toggles landscape / portrait. Persisted to `navaid.pageOrient`. |
| **⬇ Save PNG** | Opens the export-PNG modal: pick which overlays to print and the base layer. Live preview while the modal is open; cancel restores the original state. |

## Map controls (on the map, not the toolbar)

- **Zoom +/−** and a **rotation dial** sit bottom-right (drag the dial for any bearing, tap to cycle 0 / 90 / 180 / 270°).
- The bottom-right **coordinate readout** is clickable — type or paste a coordinate to recentre the map (**Go to coordinates**).

## Footer

App version (commit short SHA appended at deploy time), **GitHub** link, **Wiki** link, **Issues / Requests** link, and a **Shortcuts** button (or the **?** key) that opens the keyboard-shortcuts cheat-sheet. The 🌐 language picker sits above the sections.
