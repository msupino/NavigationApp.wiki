🇮🇱 [עברית](Toolbar-he)

# Toolbar

On a computer the toolbar is a menu bar pinned along the top of the map (the gist's `featureMenubarDrag` lets it be dragged by a **⋯** handle). On a phone or a tablet the same menu is the bottom deck's **Menu** sheet — see [Phone Layout](Phone-Layout). An iPad can be given the menu bar instead with the gist's `featureTabletDesktop`. The language picker is in **Settings**. Each control persists its state to `localStorage` (see [LocalStorage Schema](LocalStorage-Schema)).

## Section layout

Sections collapse to a single header row when closed; opening one closes the others (accordion). Each section's open / closed state survives a reload under `navaid.sec.<name>`.

Each header is a full-height row (52 px on a phone): a drawn icon, the title, a one-line hint of what is inside, and a chevron. Every entry inside a section has its icon in a fixed column, so the labels line up. The menus, the bottom bar and the map buttons share one icon set; the menus no longer use emoji.

| Order | Section | Hint | Contents |
|---|---|---|---|
| 1 | **Edit** | Add · undo · clear | Add waypoint, Add note, Connect spots, Frequency arrow, Find, Reverse route, Undo, Clear map, Fit to screen, Reset all marker positions, Reset all waypoint names, Auto-route through waypoints, Snap to nearest point, Clear local store |
| 2 | **Chart** | Base chart, overlays, route info | Base layer + overlay toggles (nav-WP, airfields, VOR + VOR ref, freq changes, waypoint names, cumulative time, drift lines, route direction, mid-leg distance, highlight diff, keep kites inside leg, hotspots, mandatory reports), magnifier |
| 3 | **Display** | Labels, kites, opacity | Sliders: label opacity, map opacity, waypoint size, leg arrow size, leg line width, drift line width |
| 4 | **Flight plan** | — | One button: opens the [Flight Plan](Flight-Plan) |
| 5 | **Charts** | Plates, routes, weather | Templates, Flight planning form, Airport charts, SIGWX charts, Wind/temp charts, SIGMET, AIRMET, Route check, NOTAM list, LSA bubbles (Low Alt only), Offline CVFR |
| 6 | **Extra layers** | Weather, NOTAM, airspace | Show NOTAMs / AIRMETs / SIGMETs (+ time slider), wind, weather charts, airfield plates, IFR chart, traffic, NavAid pilots, terrain, airspace, LSA bubbles — see [Extra layers](Extra-Layers) |
| 7 | **Export/import** | Files, share link | Export (JSON / GPX / PLN / FDR), Import (JSON / GPX / PLN), Saved routes (+ Sync with Google Drive), Share link, Open in Google Earth |
| 8 | **Print** | Page, PNG, plan card | A3 / A4 page frame, Landscape / Portrait toggle, Save PNG |
| 9 | **Settings** | Speed, variation, language, tables | Language, Theme, Date format, Default speed, Magnetic variation, Record automatically with location, Panel while showing position, then Freq table, Alt pairs and Storage, and the app version |

**Chart** (once named Map) and **Settings** used to be one section, *View/Set*. Settings now holds what you set once: the language, the date format, the default speed and the magnetic variation, followed by the reference tables and a storage view.

The **Simulator** is a small ✈ icon in the toolbar footer (next to Terms /
Privacy) that opens the [Simulator](Simulator-Connect) panel.

### On a phone or a tablet

The deck's **Menu** button opens the menu as a sheet; its grip and its X close it, and so
does pressing Menu again. **Tapping the map closes an open section.**

## Save / My routes

Above the sections (on a phone, at the top of the menu sheet and of the **Plan** tab):

- **💾 Save route** — names and saves the route. When the route came from your saved routes it
  reads **Save** with that route's name underneath, and an **amber dot** means it has changed since.
  Saving over it asks in the app: *Save over it*, *Save as a new route…*, or *Cancel*. Dimmed while
  there is nothing to save; pressing it says why.
- **📂 My routes** — opens the saved-routes library; the badge is how many there are.

A route with unnamed end points (clicked on the map) is suggested a name from the nearest airfield
or reporting point within 5 NM, or else "Route 28.09 11:52". On the desktop menubar the pair is
compact — icon, dot and count, with words from 1440 px wide.

## Edit

| Control | What it does |
|---|---|
| **✏️ Add waypoint** (A) | Click the map to drop a waypoint (snaps to a published nav-WP or airfield if the overlay is on). Click the button again to leave Add mode. |
| **📝 Add note** (N) | Click the map to drop a free-text note (rectangle or oval shape, color picker in the inspector). Click again to leave Note mode. |
| **Connect spots** | Drag between two chart locations, or click/tap twice, to draw a straight annotation line separate from route legs. Select it to move it, drag either end to change its direction or length, or recolor or delete it in the inspector. |
| **Frequency arrow** | Tap anywhere on the chart to place a [frequency arrow](Frequency-Changes#your-own-frequency-arrows) there. |
| **🔍 Find** (Ctrl-F) | Opens the floating search overlay. Type any airfield ICAO, nav-WP code, or partial name (English or Hebrew). Multi-token query (e.g. `LLHZ BAZRA DEROR SHARO HADRA`) + Enter builds a full route. |
| **⇄ Reverse route** (R) | Flips the waypoint order; swaps inbound / outbound altitudes per leg and rotates name labels 180°. Warns that a reversed route **might not match allowed routes** — the published network is directed, so corridors can be one-way. With no route drawn it says so instead. Unavailable once a [turning point](Route-and-Legs#turning-point) is marked: the route already flies out and back. |
| **↶ Undo** (Ctrl-Z) | Steps back the last edit, move, or delete. |
| **🗑 Clear map** (C) | Removes every waypoint and note after confirmation, and clears the print page frame and the reference VORs (VOR 1, VOR 2) with them. With only a reference VOR set, the button is still live. |
| **Auto-route through waypoints** | Off by default. Adding a point fills in the published reporting points between it and the previous one (CVFR); closed routes are avoided. |
| **Snap to nearest point** (Force snap) | Every click snaps to the nearest airfield or nav-waypoint regardless of distance (otherwise an 18 px radius). |
| **⌖ Fit to screen** (F) | Zooms the map so all waypoints are visible (capped so two close waypoints don't snap to a tight view). |
| **↻ Reset all marker positions** | Returns every dragged marker to its default spot: each leg's info marker (heading / altitude / time kite), each frequency-change callout, and each radial/DME arrow, on waypoints and identification points alike. |
| **↺ Reset all waypoint names** | Sets each name to its nearest reference point, or clears it when off-grid. |
| **🗑 Clear local store** (danger) | Wipes all NavAid data on this device — saved routes, the current route, and settings — after confirmation, then reloads clean. |

## Map

| Control | What it does |
|---|---|
| **Layer** | Base map: CVFR / Navigation / Low Alt / Satellite / OpenStreetMap / OpenFlightMaps / World (Helicopters exists but is switched off on the live site — see [Map Layers](Map-Layers)). Persists to `navaid.layer`. See [Map Layers](Map-Layers). |
| **Show Waypoint Names** | Toggles waypoint name labels (off = empty circle). The `⟳` button rotates the labels around the waypoint. |
| **Show / Pin Navigation Waypoints** | Overlays the 170 active Israeli VFR reporting points. |
| **Show / Pin Airfields** | Overlays the 27 published Israeli airfields. |
| **Show VOR stations** | Overlays Israeli VOR/DME stations. Marker visibility is independent from radial/DME calculations. |
| **VOR ref** | Selects the VOR used for map, inspector and Flight Plan radial/DME readouts. Stays visible even when VOR markers are hidden. |
| **Show cumulative time** | A running total-flight-time kite after each leg. |
| **Show drift lines** | 10° drift reference lines at each leg end (thickness from the Drift line width slider). |
| **Show/Add Freq Changes** | Creates / restores lightning callouts, with call sign and frequency, for route waypoints on known ATC-change reporting points. Default: on. |
| **🧭 Route direction** | Which direction's leg kites to draw: both, outbound only, or return only. Filters the kites and their cumulative arrows — the route line, distance badges and drift lines always stay. Dimmed until the route has a [turning point](Route-and-Legs#turning-point), since there is nothing to divide; it then reads **Not relevant** (the kites underneath keep their filter: outbound for a route with no turn). With a turn, only the three real choices are offered. |
| ~~Show return path~~ | **Off by default and hidden.** It mirrored a one-way route to picture the way home; with a turning point the route already contains its return, so the mirror was redundant. The code is intact — set `featureShowReturn` in the tuning gist (or the `?tune=1` panel) to bring back the control, its **B** shortcut and the drawing. |
| **Show leg distance** | A small distance badge in the middle of each leg. |
| **Highlight altitude / speed diff** | Highlights legs whose altitude or speed differs from the adjacent leg. |
| **Show mandatory reports** | Badges route waypoints that are mandatory (חובה) reporting points. |
| **Keep kites inside leg** | Constrains per-leg info markers (kites) to stay within their leg. |
| **Show MSA** | Shows the minimum-safe-altitude row on each leg. |
| **🔍 Magnifying glass** (M) | Opens a loupe at the cursor (opens at **1×** — detail only; raise its zoom slider to magnify). **+ / −** adjust the loupe zoom while it's on. See [Features](Features#magnifier). |

> A floating **map legend** (airfield, military airfield, compulsory and on-request reporting points, hotspot and VOR station) sits at the bottom-left of the map. It's UI-only and not exported to PNG.

## Display

| Control | Effect |
|---|---|
| **Label opacity** | Background opacity of waypoint and leg labels. |
| **Map opacity** | Brightness of the base-map tiles (on screen and in PNG export). |
| **Map text size** | Size of the text drawn on the map: weather and cloud ceiling, airspace limits, airfield and VOR names, NOTAM / SIGMET tags, wind. Screen only; a print keeps the standard size. |
| **Text grows with zoom** | On by default. Zooming in makes the text on the map larger, up to 1.6 times. Airfields and reporting points, and their names, shrink as you zoom out below zoom 12, partly with the chart (names never under 9 px), so they do not crowd it. Beside it, *×1.32 at this zoom* shows what the current zoom adds; the slider itself never moves. Screen only; a print keeps the standard size. |
| **Waypoint size** | Scale of the waypoint circle and name label. |
| **Waypoint line width** | Thickness of the outline of the route's waypoint circles, on screen and in print. |
| **Identification point line width** | Thickness of the outline of the identification-point ovals on the legs, on screen and in print. |
| **Leg arrow size** | Scale of the leg indicator (heading / altitude / time). |
| **Leg line width** | Route line thickness. |
| **Drift line width** | Thickness of the 10° drift reference lines. |

> A hidden **Tuning Panel** (`?tune=1`) exposes every drawing constant. See [Tuning Panel](Tuning-Panel).

## Charts

| Control | What it does |
|---|---|
| **🧭 Templates** | Opens the route-templates picker: choose a ready-made route, set a cruise speed (it starts at your **Default speed (kt)** from Settings), **Build route** (replaces the current route after confirmation). |
| **📋 NOTAM list** | Full active-NOTAM text list (decoded, with a Raw toggle). Appears once NOTAM data loads. |
| **⚠ AIRMET** | List of active IMS AIRMETs for the Tel Aviv FIR, built the same way. Dimmed, saying why when tapped, while none is active; tapping an AIRMET area on the map opens it. See [Extra layers](Extra-Layers#airmet). |
| **⚠ SIGMET** | List of active international SIGMETs for this FIR and its neighbours (NOAA). Built like the NOTAM list: a **Raw / Decoded** switch, an **Updated** line and one card per warning. Dimmed, saying why when tapped, while none is active. See [Extra layers](Extra-Layers#sigmet). |
| **🌬 Wind/temp charts** | In-app viewer for the IMS PWX wind/temp chart by flight level + valid time. |
| **🌐 SIGWX charts** | In-app viewer for the IMS significant-weather chart by valid time. |
| **Route check** | Checks visible route legs for airspace, NOTAM and weather findings, with expandable categories and nearby weather reports. See [Route check](Route-Check). |
| **📐 Flight planning form** | The paper flight-planning form, filled from the route. Like the flight plan, it needs legs: with none it says "No legs yet — drop at least two waypoints first" and opens nothing. See [Planning Form](Planning-Form). |
| **🗺️ Airport charts** | Charts modal: accordion of airfields, each expands to plates grouped by category (Approach / SID / STAR / Ground / VFR / Other). Click a plate to open the in-app PDF viewer. |
| **📋 LSA bubbles** | Lists the LSA airspace bubbles; click one to zoom to it. Only shown on the **Low Alt** layer while **Show LSA bubbles** is on. See [Extra layers](Extra-Layers#lsa-bubbles-low-alt-layer). |
| **Offline CVFR** | Shows checking/progress/ready status and opens the offline sheet. Downloads only missing CVFR tiles (default zooms 7–13), prioritizing the route. Other base layers are online-only. See [Offline and PWA](Offline-and-PWA). |

The order follows **Extra layers**: Templates first, then the NOTAM list, AIRMET, SIGMET, the wind/temperature and significant-weather charts — the same order Extra layers lists their map layers — then route check, the planning form, airport charts, the LSA list, the mosaic and offline download. The **Flight plan** is not in this menu: it has its own menubar item, so the same command is not listed twice.

The NOTAM, SIGMET and AIRMET lists move by their title bar and open again where you left them (remembered per language). All three also resize from their bottom-right corner, and remember that size. Clicking a card with an area closes the list, turns its map layer on and frames the area.

## Settings

| Control | What it does |
|---|---|
| **Language** | English / עברית. Also offered at first start (the terms screen), so a pilot who reads neither menu can still switch. |
| **Theme** | **Light** (the default) or **Dark** (persisted to `navaid.theme`). Right under Language, the same kind of row. |
| **Date format** | How every user-visible date is written: **DD/MM/YYYY** (the default — Israel's civil order), **MM/DD/YYYY** or **YYYY-MM-DD**. Applies everywhere a date shows — the NOTAM / SIGMET / AIRMET **Updated** lines, the weather report and model-run stamps (day and month), the flight-plan date, and the date boxes themselves (the departure date, the parking request's *until*, the cross-country flight plan form, the pilot details), which show their date this way over the phone's own picker — while the time stays Zulu. File names and the filed-plan fields keep the ISO form, and the parking message to the airfield keeps the desk's DD/MM/YYYY. Persists to `navaid.dateFormat`. |
| **Default speed (kt)** | Seed speed for a leg with no earlier leg to copy from — set it once for your aircraft. Drives the `defaultLegSpeedKt` tuning key and outranks the remote config, so it survives a reload. Accepts 20–400; anything else snaps back to the value in force. Persists to `navaid.defaultSpeed`. **↻** beside it returns to the default — the gist's speed if it sets one, else the built-in — and moves the legs that follow it; dimmed when the default is already in force. |
| **Magnetic variation** | **Automatic** (World Magnetic Model at the aircraft / route / map centre, offline) or **Manual** (whole degrees, E or W, read as a chart writes it: `5 E`). The fields always show the value in force — read-only in Automatic, with where it was taken in the tooltip. Persists to `navaid.magVarAuto` / `navaid.magVarManual`; outranks the gist. |
| **📡 Freq table** | Searchable editor for local frequency defaults — override any call sign's frequency, reset a row, or restore originals. See [Frequency Changes](Frequency-Changes). |
| **🧭 Alt pairs** | Searchable table of the learned CVFR altitude pairs; Copy JSON to clipboard. |
| **💾 Storage** | How much of the browser's per-site room (about 5 MB, set by the browser and not raisable) this device's saved data uses, broken down by kind — including **PR preview leftovers** that pile up from opening previews on the live origin. **Clear rebuildable cache** drops the refetchable map/feed cache and those leftovers, never your routes, recordings, frequencies or settings. A last-resort **Clear local store** below it wipes everything on the device. To free more, delete old recordings in Saved routes. |
| **Pressure unit** | **inHg** or **hPa**. The in-flight strip shows the QNH in it (`29.91″` / `1013 hPa`); METAR and airfield lines keep both scales with the chosen one first; the cabin pressure in the GPS details follows it. Syncs with the other pilot settings (`navaid.pressureUnit`; gist default `defaultPressureUnit`, `inHg`). |
| **Altitude from** | **GPS** (corrected to indicated, as before) or **Barometer + QNH** — the phone's pressure sensor with the QNH the app already fetches, the altimeter's own sum `145366 × (1 − (p / QNH)^0.19)` ft. The in-flight altitude and the altitude alerts follow it. Without a fresh reading (5 s) or a QNH it falls back to GPS. Not for a pressurised cabin. Device-local (`navaid.altSource`; gist `defaultAltSource`, `gps`). |
| **Record automatically with location** | On by default: showing your location also records the flight, and a recording too short to be a flight is not kept — see [GPS Track Recording](GPS-Track-Recording#recording-automatically-with-location). |
| **Notify me of new NOTAMs on my route** | *(iPhone and Android app; off by default)* With the app closed, a notification when a new NOTAM touches the loaded route: crossing it, or at its departure or destination field. It also covers your **home base** (Pilot details), route or no route, so a closure or changed hours there reaches you, and a **SIGMET** in force over the route. The phone checks about every 30 minutes, when it allows (it may wait longer); several new ones come as one notification, each only once, and NOTAMs the app already showed you are never announced. Turning it on asks to allow notifications. The app offers it **once**, when a route or a home base is set; **Not now** is final, and the switch stays here. After **Turn on** it offers the instant alerts below as a separate question. Dimmed, with its reason, in a browser. Device-local (`navaid.notamAlerts`). Gist: `featureNotamAlerts`, `featureNotamAlertsOffer` (the one-time offer). |
| **Instant alerts (via NavAid server)** | *(iPhone and Android app; off by default; needs the switch above)* The same alerts within minutes of a NOTAM or SIGMET being published, instead of whenever the phone runs its own check. It sends the NavAid alert server this phone's push token, your home base, the loaded route (points rounded to about 100 m) with its departure and destination fields, the departure time and the interface language; the server matches new NOTAMs and SIGMETs and sends the notification. The route is deleted 12 hours after departure, and everything when you turn it off or after 30 days unused — see the [privacy policy](https://navaid.supino.org/privacy.html). While it works the phone's own check stays quiet, so nothing is announced twice; if the server stops answering for 36 hours, the phone's check takes over again. Dimmed, with its reason, in a browser, while the server is not set up, or while the switch above is off. Device-local (`navaid.pushAlerts`). Gist: `pushWorkerUrl` (the server's address; empty keeps it off). |
| **Panel while showing position** | Off by default: lets a tap open the inspector while your position is on the map — see [Inspector](Inspector). |
| **Open the panel after adding a point** | Off by default: adding a waypoint (a tap in add mode, a point inserted on a leg, or **Add to route**) leaves the panel closed and the chart clear; the new point is selected, so a tap on it opens its panel. Switch it on to have the panel open straight away. Remembered on this device only. |
| **Show the tour** | Plays the map tour again, then the in-flight tour (with Location off, its buttons are shown for the tour). |
| **Screen brightness** | *(Android app)* A slider for the cockpit at night, below the phone's own minimum if needed (a dark veil does the rest; in a browser the veil is all there is). **Brightness: back to the phone's setting** hands it back. Device-local (`navaid.brightness`). Gist: `featureBrightness`. |
| **Screen orientation** | *(App)* **Auto**, **Portrait** or **Landscape**: keeps the screen from turning in turbulence. Kept on this device (`navaid.orientationLock`) and applied at start. Dimmed in a browser, which cannot lock the screen. Gist: `featureOrientationLock`. |
| **Connect Bluetooth GPS** | *(Android app, off by default — `featureBleGps`)* An external GPS over Bluetooth LE (NMEA $..RMC/$..GGA). While it delivers, the phone's own fixes step aside and the GPS line shows **BT**. Dimmed, with its reason, outside the app. |
| **Version and build** (at the foot of the menu, installed app) | The store version (1.66) and the build of the web app in it (849107e), which an over-the-air update changes, and what an update is waiting for — see [Offline and PWA](Offline-and-PWA#mobile-app-android). |

The aircraft and its figures are in the flight plan's **Aircraft** row now, not here — see
[Flight Plan](Flight-Plan#aircraft-inputs).

## Export/import

| Control | What it does |
|---|---|
| **⬇ Export** | A format dropdown — **JSON** (NavAid route + notes), **GPX** (GPS track), **PLN** (MSFS / P3D flight plan), or **FDR** (X-Plane replay). Filename is timestamped. See [Print and Export](Print-and-Export). |
| **⬆ Import** | Loads a route from **JSON / GPX / PLN** (dispatched by file extension). Strict schema check for JSON; file size capped at 2 MB before parsing. |
| **💾 Saved routes** | Opens the route library to save / load / manage named routes and recorded [GPS tracks](GPS-Track-Recording). **Saved routes** and **Recordings** are framed separately, with a **Show** dropdown to narrow to one; every entry has a **Profile** button that draws it without loading it. Includes **Sync with Google Drive** (when configured) — backs up the library to the user's own private Drive app-data area. See [Features](Features#google-drive-sync). |
| **🔗 Share route** | Copies a shareable URL that encodes the route in the query string (≤ 64 waypoints). Named for what it shares: it sits beside **Follow me**, which shares a live position instead. |
| **✈️ Open in Google Earth** | Saves a `.kml` flythrough tour; prompts to open Pro (KML) or Web. See [Google Earth](Google-Earth). |

## Extra layers

Planning aids, layered on the map. Full detail in [Extra layers](Extra-Layers).

| Control | What it does |
|---|---|
| **Show AIRMETs** | Overlays active IMS AIRMET hazard areas (Tel Aviv FIR: mountain obscuration, IFR, surface wind) as dotted polygons labelled by hazard. Dimmed while none is active. Tap an area to read it. Source: ims.gov.il. |
| **Show SIGMETs** | Draws every active SIGMET with a usable area (this FIR and its neighbours). Tap an area to read it. Off by default (`defaultShowSigmet`). Source: NOAA. |
| **Show NOTAMs** | Overlays active Israel-FIR NOTAMs (areas / lines / airport badges); click to read (decoded, with Raw toggle). Timeline slider scrubs by time; full list in **Charts**. Source: IAA Mobile AeroInfo. |
| **Show wind effect** | Per-leg wind arrows, route-wide wind readout, wind-triangle row in the leg inspector. Default route wind is calm (`000/0`, tunable). |
| **Fetch wind** | Pulls forecast winds aloft and sets a per-leg wind (midpoint + altitude). |
| **Show wind field** | Animated live winds-aloft field (~3000 ft) with altitude / time / opacity — anywhere in the world: the grid follows the map. See [Extra layers](Extra-Layers#wind-field-live). |
| **Show wind/temp** | Overlays the IMS PWX chart — all flight levels (FL030–FL180, default FL030), valid time auto-set to nearest now; opacity 60 % (set from the gist, `wxOpacity`). |
| **Show SIGWX** | Overlays the IMS low-level significant-weather chart (map panel + table + header), base layer shows through in dark mode. |
| **Airfield plates** | **Show airfield charts**, then **Which chart**: circuits, training areas, CVFR entry/exit, helicopter entry/exit, comm-failure joining, or **Aerodrome chart** (תרשים שדה, 11 airfields). One type at a time, with a shared opacity. See [Extra layers](Extra-Layers#aerodrome-chart). |
| **Show LSA bubbles** | Overlays LSA airspace areas (bubbles) on the map. **Low Alt layer only** (hidden on other layers). Weekend / always types with distinct legend colours; the **📋 LSA bubbles** list (Charts section) zooms to any bubble. See [Extra layers](Extra-Layers#lsa-bubbles-low-alt-layer). |

## Simulator (footer ✈ icon)

Opened from the small plane icon in the toolbar footer — a vertical panel:

| Control | What it does |
|---|---|
| **Connect to simulator** | Polls a local SimConnect bridge (e.g. Little NavMap / navaid-sim-bridge) for live aircraft position. Green when active. |
| **Bridge URL** | Bridge address (default `http://localhost:2020`). |
| **Follow aircraft** | Keeps the map centred on the live aircraft. Green when active. |
| **Center on aircraft** | One-shot recenter; flashes on click. |

## Print

| Control | What it does |
|---|---|
| **A3 / A4 / A4×2** | Toggles a printable page frame on the map (A4×2 = the A3 frame, saved as two A4 pages to tape together — see [Print and Export](Print-and-Export#a42--an-a3-map-from-two-a4-pages)). Click the same size again to remove the frame. |
| **▭ / ▯** | Toggles landscape / portrait. Persisted to `navaid.pageOrient`. |
| **⬇ Save PNG** | Opens the export-PNG modal: pick which overlays to print and the base layer. Live preview while the modal is open; cancel restores the original state. |

## Map controls (on the map, not the toolbar)

- **Zoom +/−** and a **rotation dial** sit bottom-right (drag the dial for any bearing, tap to cycle 0 / 90 / 180 / 270°).
- The bottom-right **coordinate readout** is clickable — type or paste a coordinate to recentre the map (**Go to coordinates**).

## Footer

App version (commit short SHA appended at deploy time), **GitHub** link, **Wiki** link, **Issues / Requests** link, and a **Shortcuts** button (or the **?** key) that opens the keyboard-shortcuts cheat-sheet. The language picker is in **Settings**.

The footer also holds the **GPS** controls and the Simulator ✈ icon:

| Control | What it does |
|---|---|
| **⏺ Record** | Records your flown path from the device GPS; the label becomes **⏹ Stop**, which stores it as a track overlay in Saved routes. A live readout shows points · elapsed · ground speed · altitude. Showing a track now shows only one at a time, fits the map to it, and glows it amber for 10 s. See [GPS track recording](GPS-Track-Recording). |
| **📍 Location** | Shows your live own-ship on the map without recording; the label becomes **Hide**. |
| **📵 Comm fail** | Lost radio: routes to the nearest field with a published comm-failure procedure, turns its chart on and shows squawk 7600, the tower's phone and the light signals. Lit while on; a second press ends it (the label becomes **End comm failure**). On a phone it is icon-only. See [Comm failure](Comm-Failure). |
