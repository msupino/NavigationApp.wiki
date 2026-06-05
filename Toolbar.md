🇮🇱 [עברית](Toolbar-he)

# Toolbar

The toolbar sits at the top-left of the map. Drag it by the **⋯** handle, collapse it with the hamburger toggle, switch language with the 🌐 selector. Each control persists its state to `localStorage` (see [LocalStorage Schema](LocalStorage-Schema)).

## Section layout

Sections collapse to a single header row when closed; opening one closes the others (accordion). Each section's open / closed state survives a reload under `navaid.sec.<name>`.

| Order | Section | Contents |
|---|---|---|
| 1 | **Build** (✏️) | Add Waypoint, Add Note, Find, Reverse Route, Clear map, Fit to screen |
| 2 | **View** (👁) | Base-map layer + every overlay toggle: Show Waypoint Names, Show/Pin Navigation Waypoints, Show/Pin Airfields, Show VOR stations + VOR ref, Show/Add Freq Changes, legend, Show Return, Show Mid-Leg distance, Highlight altitude/speed diff |
| 3 | **Display** (👁) | Sliders only: label transparency, map opacity, waypoint size, leg arrow size |
| 4 | **Charts** (📋) | Flight Plan, Airfield Charts |
| 5 | **Export / Import** (📤) | Export route as JSON, Import route JSON, Share link, Open in Google Earth |
| 6 | **Print** (🖨) | Save PNG, A3 / A4 page frame, Landscape / Portrait toggle |

## Build

| Control | What it does |
|---|---|
| **✏️ Add Waypoint** | Click the map to drop a waypoint (snaps to a published nav-WP or airfield if the overlay is on). Click the button again to leave Add mode. |
| **📝 Add Note** | Click the map to drop a free-text note (rectangle or oval shape, color picker in the inspector). Click the button again to leave Note mode. |
| **🔍 Find** | Opens the floating search overlay. Type any airfield ICAO, nav-WP code, or partial name (English or Hebrew). Multi-token query (e.g. `LLHZ BAZRA DEROR SHARO HADRA`) + Enter builds a full route. |
| **⇄ Reverse Route** | Flips the waypoint order; swaps inbound / outbound altitudes per leg. |
| **🗑 Clear map** | Removes every waypoint and note after confirmation. |
| **⌖ Fit to screen** | Zooms the map so all waypoints are visible (capped at zoom 11 so two close waypoints don't snap to a tight view). |

## View

| Control | What it does |
|---|---|
| **Layer** | Base map: CVFR / Navigation / Low Alt / Helicopters / Satellite / OpenStreetMap. Persists to `navaid.layer`. |
| **Show Waypoint Names** | Toggles waypoint name labels on the map (off = empty circle). The `⟳` button rotates the labels around the waypoint. |
| **Show / Pin Navigation Waypoints** | Overlays the 256 published Israeli VFR reporting points. |
| **Show / Pin Airfields** | Overlays the 16 published Israeli airfields. |
| **Show VOR stations** | Overlays Israeli VOR/DME stations. Marker visibility is independent from radial/DME calculations. |
| **VOR ref** | Selects the VOR used for map, inspector and Flight Plan radial/DME readouts. Stays visible even when VOR markers are hidden. |
| **Show/Add Freq Changes** | Shows red rings on known ATC-change reporting points and creates/restores lightning callouts for matching route waypoints. Default: on. |
| **Legend** | Explains airfield triangles, waypoint circles, and ATC-change red rings. It is UI-only and is not exported to PNG. |
| **Show return route** | Adds the reverse leg's data (outbound altitude / speed) under each forward leg. |
| **Show mid-leg distance** | Adds a small distance badge in the middle of each leg. |
| **Highlight altitude / speed diff** | Highlights legs whose altitude or speed differs from the adjacent leg. |

## Display

Four sliders that scale visual elements. All persist to `localStorage`.

| Control | Range | Effect |
|---|---|---|
| **Label transparency** | 0–100% | Background opacity of waypoint and leg labels. |
| **Map opacity** | 10–100% | Brightness of the base-map tiles. |
| **Waypoint size** | 0.6–2× | Scale of the waypoint circle and name label. |
| **Leg arrow size** | 0.3–2× | Scale of the leg indicator (heading / altitude / time). |

## Charts

| Control | What it does |
|---|---|
| **📋 Flight Plan** | Opens the flight-plan modal: per-leg distance, heading, time, fuel, optional Radial/DME; aircraft inputs (Gallons per Hour, Taxi/T.O. gal). Toggles the return route, exports CSV and prints. |
| **🗺️ Airfield Charts** | Opens the charts modal: accordion of airfields, each expands to plates grouped by category (Approach / SID / STAR / Ground / VFR / Other). Click a plate to open the in-app PDF viewer. |

## Export / Import

| Control | What it does |
|---|---|
| **⬇ Export** | Saves the route as `navaid-route-YYYYMMDD.json`. |
| **⬆ Import** | Loads a route from a JSON file. Strict schema check rejects malformed input with a field-path error; file size capped at 2 MB before parsing. |
| **🔗 Share** | Copies a shareable URL that encodes the route in the query string (≤ 64 waypoints). |
| **✈️ Open in Google Earth** | Saves a `.kml` flythrough tour; prompts to open Pro (KML) or Web. |

## Print

| Control | What it does |
|---|---|
| **A3 / A4** | Toggles a printable page frame on the map. Click the same size again to remove the frame. |
| **▭ / ▯** | Toggles landscape / portrait. Persisted to `navaid.pageOrient`. |
| **⬇ Save PNG** | Opens the export-PNG modal: pick which overlays to print (Navigation Waypoints, Waypoint Names default-on, Airfields) and the base layer. Live preview while the modal is open; cancel restores the original state. |

## Footer

App version (commit short SHA appended at deploy time), GitHub link, Wiki link.
