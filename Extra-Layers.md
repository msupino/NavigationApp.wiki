🇮🇱 [עברית](Extra-Layers-he)

# Extra layers (weather, NOTAMs & overlays)

These tools live in the toolbar's **🗂 Extra layers** section. They are planning
aids layered on top of the route — none of them change the route itself. The
original IMS charts (SIGWX, wind/temp) open from the **Charts** section; the
on-map overlays toggle here in **Extra layers**.

Every layer is a uniform card: a **Show …** toggle on top, its controls
(sliders / selects) below, with identical spacing and widths across all of
them. The cards render flat in dark mode and bordered in light, matching every
other toolbar menu.

> **Nothing in the next 24 hours?** The NOTAM, AIRMET and SIGMET toggles here and their list
> buttons in **Charts** dim when nothing is in force at any time across the time slider's range
> (24 h) — and stay lit for something that starts later in it (a list opened then shows those).
> Dimmed means not usable: a dimmed toggle does not switch, and a tap on it (or on a dimmed list
> button) says why. Your on/off choice is kept, so the layer shows by itself once something comes
> into force.
>
> All map-layer toggles read consistently: **Show NOTAMs**, **Show AIRMETs**, **Show SIGMETs**,
> **Show wind effect**, **Show wind field**, **Show wind/temp**, **Show SIGWX**.

![Extra layers menu](img/07-extra-layers.jpg)

## SIGMET

International SIGMETs (turbulence, icing, mountain wave, volcanic ash, dust, tropical cyclone,
thunderstorm) for the Tel Aviv FIR and its neighbours: Nicosia, Beirut, Damascus, Amman, Cairo
and Ankara. Most days there are none; then the map toggle and the list button are dimmed, and a tap says why.

- **On the map** — toggle **Show SIGMETs** (next to Show AIRMETs) to draw every active SIGMET
  that has a usable area — valid coordinates with at least part of the area in the region, so a
  neighbouring FIR's SIGMET that reaches well beyond it (Jeddah's, say) is drawn and counted
  like any other, and the count here matches the list in **Charts**: both follow the look-ahead
  time slider, like the NOTAM and AIRMET layers, and both update when the feed is re-read. Off by default (`defaultShowSigmet`; your choice is
  `navaid.showSigmet`, synced). **Tap an area** to open that SIGMET's card; the area flashes.
- **The list** — a **⚠ SIGMET** button in **Charts**. It is built exactly like the
  [NOTAM list](#notams): the title with the count, one **Raw / Decoded** switch for the whole
  list, the **Updated** line (when the feed was fetched), and a card per warning. The card's
  header reads `SIGMET 8 · LTAA · 03 14:25Z → 03 18:25Z`; below it the decoded headline
  ("Embedded thunderstorms — observed") and one line with the rest: levels, area, movement,
  change, FIR. **Click a card** with an area to close the list, turn the layer on and frame the
  area on the map.
- **Decoded** — the raw ICAO text is read into plain language in the UI's language (English or
  Hebrew): validity, FIR, the hazard (qualifier and phenomenon), observed or forecast, the area
  (inside the drawn polygon, one side of a line, or the whole FIR), levels, movement, change,
  and cancellations. **Raw** shows the original text instead, one view at a time.
- **The FIR name is not the place.** A SIGMET names the FIR that issued it: *LTAA ANKARA FIR*
  covers almost all of Turkey, so an "Ankara" SIGMET can sit over Van or Batman. Read where it
  is from its area, not its name. The same holds for *LLLL TEL AVIV FIR* over the Negev.
- **Source:** NOAA Aviation Weather Center, refreshed ~every 20 min by
  `aviation-data.yml` to the `sigmet-data` branch. The app also re-fetches it every
  ~10 min in-session, so a new or expired SIGMET updates without a page reload. A warning
  whose corner is mistyped in the feed (a live one gave E00356 for E03556, in the Atlantic) is
  listed but not drawn or framed.

(Israeli **AIRMETs** — a different product, issued by the IMS — are the [AIRMET layer](#airmet) below.)

## AIRMET

Toggle **Show AIRMETs** to overlay active IMS AIRMET hazard areas for the Tel Aviv FIR —
mountain obscuration, IFR, surface wind. These are **not** in the SIGMET feed above: that
reads NOAA, which carries international SIGMETs, not Israel's domestic AIRMETs. They come
straight from the IMS.

- **On the map** — each AIRMET is a **dotted** polygon (distinct from the SIGMET dash),
  labelled with its hazard (e.g. `MT OBSC`), in one tunable colour (`airmetColor`). The
  toggle is dimmed while no AIRMET is active — most days there are none — and a tap says why.
- **Reading the text** — the hazard label is only the headline. For the validity (in Zulu),
  the exact phenomenon and the movement (`STNR`, `WKN`, …), open the card: the **⚠ AIRMET**
  button in **Charts** lists every active AIRMET, and a **tap on an area** opens just the ones
  at that spot, flashing the area. The list is the same as the [SIGMET](#sigmet) list: a
  **Raw / Decoded** switch, the **Updated** line, a card per warning (`AIRMET 23 · LLLL ·
  02 19:00Z → 02 23:00Z`, then "Mountains obscured — forecast" and the rest), and a click on
  a card frames it on the map.
- **Source** — `ims.gov.il/he/aviation_data`. A browser cannot read the IMS cross-origin, so
  a scheduled Action (`aviation-data.yml`) fetches it, parses the phenomenon, the polygon
  (the `WI …` coordinates) and the UTC validity out of the raw ICAO text, and publishes
  `airmet.json` to the `airmet-data` branch — the same path the SIGMET and IMS-chart feeds
  use. Planning aid only — confirm against an official briefing. The app re-fetches
  the feed every ~10 min in-session, so a newly issued AIRMET appears — and an expired
  one drops — without a page reload.
- **AD / WS** — the IMS also issues aerodrome (`AD WRNG`) and wind-shear (`WS WRNG`) warnings.
  Those are point/aerodrome products, not FIR polygons, and are **not** shown on this layer;
  the feed reads the product type from the text so they are never mislabelled as AIRMETs.
- **Gist** — `defaultShowAirmet` sets the default; `navaid.showAirmet` remembers your choice;
  `airmetColor` sets the area colour.

## NOTAMs

Toggle **Show NOTAMs** to overlay active NOTAMs for the Israel FIR (LLLL).

- **Map geometry** — polygons, circles, route-closure lines, and a count badge
  at each airfield with active NOTAMs. The badge counts **all** of the field's NOTAMs — those
  drawn as an area or a line too — so it matches the field's NOTAM list; tapping it lists them.
- **Click / hover** any area, line, or badge to open that NOTAM's text. Where a
  NOTAM overlaps another marker (VOR / airfield / nav-WP), it appears in the
  **Choose point** picker.
- **Decoded view** — the NOTAM text is decoded from the ICAO Q-code (subject +
  condition) with abbreviations expanded to plain English; a **Raw** toggle in
  the list modal shows the original source text.
- **Look-ahead slider** (0–72 h) under the toggle scrubs which NOTAMs are active
  at a future time — one unified slider also drives the wind-effect and wind-field
  look-ahead. Set forward, it points at a fixed Zulu instant and **counts itself
  back toward live as time passes** (+3 h → +2 h → … → now), snapping to live once
  now catches up. Under the **Show NOTAMs** toggle an **Updated** line says when the feed was
  fetched — with the layer on or off, so you know how old the list is before turning it on
  (**Show AIRMETs** and **Show SIGMETs** carry the same line, and it turns to the same amber caution
  once their feed is more than `metStaleHours`, 2 h, old: it refreshes every 20 minutes). When that feed is more
  than `notamStaleHours` (6 h) old, the **Updated** line turns to an amber caution, *Updated … — may
  be out of date*, in the panel and the list, so a feed that has wedged is not read as current.
- **Live refresh** — the NOTAM feed is re-fetched in-app every ~10 min, so a NOTAM
  issued or cancelled mid-session appears (or drops) on the map, in the list and in
  the count without a page reload.
- **NOTAM list** — a full-text list button lives in the **Charts** section. It opens sorted by
  **relevance**: NOTAMs whose geometry touches your planned route first, then ones at your
  departure or destination, then FIR-wide (`LLLL`), then the rest — soonest-mattering first
  inside each band. A **Sort** dropdown offers NOTAM number, start time and end time instead.
  Airfield names are shown beside the codes, the list includes NOTAMs that have not started
  yet, and the sheet remembers the size you drag it to (`navaid.notamModalSize`, device-local).
  An airfield's own NOTAMs open the same sheet, filtered. Drag the sheet by its title to move
  it; it opens again where you left it (`navaid.notamListPos`, per language). The SIGMET and
  AIRMET lists move the same way, and like the NOTAM list resize from their bottom-right corner
  (`navaid.sigmetListSize` / `navaid.airmetListSize`).
- **New since you last looked** — the list is identical every time it opens, which makes
  "what changed?" a re-read of the whole thing. Every NOTAM this device has already been
  shown is remembered, so anything else is badged **NEW** and counted in the title —
  *Active NOTAMs (LLLL) — 3 · 2 new*. The **first** look badges nothing: with nothing
  stored, every NOTAM in the country would be new. Marking happens when you **close** the
  sheet, not as it draws, so the badges stay readable while you read them — and everything
  shown is marked, not only what a filter left visible. Ids are forgotten after
  `notamSeenDays` (90). Kept in `navaid.notamSeen`, device-local and never synced: it
  records what *you* have read, and a new phone has read nothing.
- **CVFR route closures** that name fixes (e.g. `BTN NEGEV-HOVAV`) are drawn as
  lines by resolving the fixes against the nav-waypoint / airfield / VOR data;
  reroute (`DIVERTED VIA …`) paths draw in a distinct colour.
- **Border-buffer NOTAMs** (e.g. *"FM LEBANON BOUNDARY TO 8KM"*) carry no
  coordinates, so they're geocoded from an Israel border dataset
  (`data/notam-borders.json`) into a buffer polygon.
- **Source:** the **Israel Airports Authority** (IAA AeroInfo), the authoritative national
  source. The Android and iPhone apps ask IAA directly each time they load NOTAMs, from your own
  connection, so they are as fresh as IAA's. If IAA does not answer, they read the hourly copy.
  A browser cannot ask IAA itself, so it always reads that hourly copy, which `notam.yml`
  publishes to the `notam-data` branch. Both are parsed by the same code (`app/notam-iaa.js`). It
  carries the domestic C-series (airfield / CVFR / UAS / airspace closures) that international
  feeds like autorouter and FAA SWIM do not. Planning aid only — confirm against an official
  briefing.
- **Straight from the source, never via another service.** Other Israeli flight-planning sites
  publish the same NOTAM, and some of them receive that data under agreements that forbid
  passing it to a third party. Reading it from them would make NavAid that third party, so
  every aviation feed here is fetched from the body that publishes it —
  `tests/no-third-party-flightplan-api.spec.js` keeps it that way across the app, the data,
  the scripts and the workflows.

### Which NOTAMs each chart shows

The feed is FIR-wide (one `LLLL` source, ~120 NOTAMs) with no per-chart field, so the chart a NOTAM belongs to is read from its text. The map, the NOTAM list and a leg's panel all use the same rule:

- **A route closure goes to the charts whose routes it names.** `CVFR RTE CLSD` → **CVFR**; `HEL RTE CLSD` → **Helicopters**; `CVFR AND HEL RTE CLSD` → both. The same two points can be a CVFR and a helicopter route, and closing one does not close the other.
- **Ultralight NOTAMs go to the Low Alt chart**: an ultralight bubble or route (`ULTRALIGHT BUBBLE CLSD HAHULA (BHULA)`, and the feed's own spelling `ULRALIGHT RTE CLSD`), powered paragliding, microlight, hang gliding.
- **Airways and instrument procedures go to the ATS chart**: `ATS RTE`, `AWY`, SID/STAR, ILS/LOC/GP, instrument or RNP approaches.
- **Everything else is on every chart**: areas, aerodromes, frequencies, navaid outages (VFR pilots fly radials too), and a closure **to all flights** even when it names an ultralight exception ("CLSD TO ALL DOM FLT, EXC: ULTRALIGHT BUBBLE BZVUE"). A bare `HEL` is not a signal: "AD CLSD TO ALL FLT, OPS OF HEL AVBL" stays everywhere.

**Show NOTAMs is remembered per chart** (`navaid.showNotam.<cvfr|lsa|heli>`): CVFR cross-country can keep the airspace NOTAMs up while an LSA or helicopter chart is flown without them. A chart you have never set **inherits** whatever you chose last, so nothing disappears the first time you switch; the charts diverge only once you actually toggle one. On Satellite / OSM / Navigation the choice follows whatever **Nav waypoints from** is showing.

## Surface weather

**Show surface weather** (Weather) puts the forecast at the surface on the chart, now and for the
next 48 hours: Open-Meteo, on a 0.25° grid over Israel, in one request when it is switched on. The
time slider re-samples it without asking again.

- **Points**, one of:
  - **Station plot: temperature / dew point** (default): the temperature above, the dew point
    below, and the dot between them coloured by the spread: red at 2 °C or less, amber at 4 °C or
    less. The dew point takes the dot's colour, so a red pair reads as fog at a glance.
  - **Dew point spread**: the spread at each point, the number always beside its dot.
  - **Cloud base (estimate)**: (T − Td) × 400 ft above the ground, the same rule as
    [Route check](Route-Check).
  - **No points**.
- **Isobars (sea-level pressure)**: a switch of their own, drawn under any point style, every
  2 hPa and labelled. **H** and **L** mark only real centres (the extreme within about 60 km, and
  at least 1.5 hPa off the ring around it), so a flat day shows none.
- A chip on the map names what is shown, the hour and the units, and the legend has a line for
  each part.
- While it is on, the waypoint [inspector](Inspector) adds a **Surface** row (T / Td, spread,
  QNH) and **Cloud base (est.)** both above the ground and above sea level, e.g.
  `1,200 ft AGL · 3,800 ft AMSL`. Above sea level is the figure to compare with an altimeter on
  QNH, and over the hills it differs most.
- Off by default (`defaultSurfaceWx`); the gist can withdraw it (`featureSurfaceWx`). It is also
  in the map's [quick layers](The-Map#quick-layers).

## Airfield ceiling

**Show airfield ceiling** (Weather) puts a cloud-ceiling read at every airfield, now and for the
next 48 hours — one Open-Meteo request on switch-on, re-sampled by the time slider.

- A small **dot** at each field: **green** likely OK, **amber** marginal, **red** below CVFR
  minima, a grey **ring** where there is no data.
- The ceiling is the lowest **BKN/OVC** base: **reported** from the METAR at the five fields that
  publish one, **estimated** everywhere else — (T − Td) × 400 ft, the same rule as
  [Route check](Route-Check) and the surface-weather cloud base. The estimate always says it is one.
- The **VFR look** reads the ceiling against the CVFR rule (1,000 ft below cloud): *likely OK* at
  or above 1,500 ft AGL, *marginal* down to 1,000 ft, *below CVFR minima* under that. Tunable
  (`afCeilingOkFtAgl`, `afCeilingMarginFtAgl`).
- **Inside a control zone** the AIP is stricter: ENR 1.2 1.2 bars a VFR take-off, landing or
  circuit at a CTR aerodrome when the **ceiling is below 1,500 ft** (or ground visibility below
  5 km). So the fields that have a CTR read *below* under a 1,500 ft ceiling (tunable
  `afCeilingCtrBelowFtAgl`), and the inspector shows that rule in place of the 1,000 ft one. A
  clear sky is fine everywhere.
- While it is on — or on any airfield you tap — the [inspector](Inspector) adds a **Ceiling** row:
  the figure, whether it is reported or estimated, the CVFR rule, and the VFR look. The
  [flight plan](Flight-Plan#departure-time-eta-and-last-landing) flags a route field that may be
  below (or marginal for) CVFR minima at the time it is reached.
- It is **weather only** — never the field's hours or a NOTAM. "Below CVFR minima" and "the field
  is closed" are different claims; the hours/NOTAM closures stay where they are.
- Off by default (`defaultAirfieldCeiling`); the gist can withdraw it (`featureAirfieldCeiling`).
  It is also in the map's [quick layers](The-Map#quick-layers).

## Wind effect

Toggle **Show wind effect** to draw per-leg wind arrows, the route-wide wind
readout, and the wind-triangle row in the leg inspector (wind correction angle,
ground speed).

- **Route-wide wind** defaults to calm (`000° / 0 kt`); tunable (`windDir` /
  `windSpeed`). **Fetch wind** pulls forecast winds aloft per leg.

## Wind field (live)

Toggle **Show wind field** for an animated winds-aloft field (~3000 ft) from a
live Open-Meteo grid, with altitude / time / opacity controls. It works **anywhere in the world**:

- **The grid follows the map** — the area in view plus a 30% margin.
- **Its spacing follows the zoom**, keeping about 200 points (`windFieldMaxPoints`): 0.25° close
  in, then 0.5 / 1 / 2 / 5° over a region or a continent, up to 20° for the whole world. It is
  snapped to that spacing, so a small pan asks for the same points.
- **It reloads once the view settles** (0.7 s) when you pan outside the fetched area or zoom in
  well below its spacing; zooming out redraws over the whole new view.
- **It stops at the world's edge**: zoomed far out, nothing is drawn over the grey beyond 180° E/W.
- **It turns with the map**: on a rotated or heading-up map the particles still flow the way the
  wind blows over the ground, including a field switched on, or reloaded, while the map is turned.

The gist switch `windFieldFollowMap` (default on) set to off brings back the fixed box over Israel
(`windFieldWest/East/North/South`).

## Wind/temp (IMS PWX) overlay

Toggle **Show wind/temp** to lay the IMS PWX wind & temperature forecast over
the map.

- **Flight levels** — all published levels: **FL030, FL050, FL100, FL180**,
  sorted low→high and defaulting to **FL030**.
- **Valid time** — auto-selected to the forecast closest to **now (Zulu)**; the
  period is kept when you switch level. Wind/temp has its **own Valid time** dropdown
  (above **Show wind/temp**, shown with the chart on or off), separate from SIGWX's, since the two feeds do not publish the
  same hours: each lists only its own charts. It refreshes live: newly published valid times are added and the auto-selection advances as
  Zulu passes — no page reload — while a time you pick yourself is left alone, and
  is only released if it ages out of the feed.
- **Opacity** is fixed at 60 % for both weather charts (wind/temp and SIGWX); there is no
  slider in the menu. The gist's `wxOpacity` changes it. In dark mode a footer backdrop
  band keeps the chart's footer legible.
- **Source:** `ims-charts.yml` (hourly) → `ims-data` branch (`pwx.json`). IMS starts each new run at its
  next valid time and lists only that run; the hours in force it skips (valid up to 6 h ago, e.g.
  03:00Z and 06:00Z under an 08:11 run) are fetched from the run 12 h earlier, which IMS still
  serves, and a chart already published is kept until a newer one takes over, and **Model run** shows the run of the chart you selected.
- **Fine-tune** alignment in [Tuning Panel](Tuning-Panel) → *Weather (IMS)*
  (`imsPwxLatOffset/LngOffset`, `imsPwxLatScale/LngScale`, `imsPwxRotationDeg`).

The original full charts open from **Charts → 🌬 Wind/temp charts** (image
viewer by level + valid time).

## SIGWX on the map

Toggle **Show SIGWX** to overlay the IMS low-level significant-weather
prog-chart on the map by valid time (also auto-set to nearest now). SIGWX has its **own
Valid time** dropdown above the toggle (shown with the chart on or off), listing only SIGWX charts; the map clock moves both
charts to the sheet nearest the hour.

- The chart is split into two: the **map frame** is georeferenced over Israel
  (aligned to the LLHA, LLBS and LLIB airfields), and the **legend** — the
  title/valid-time header over the weather table, blank paper cut out — is one
  square image parked east of Israel, its top edge at `sigwxLegendTopLat` (33°N)
  and its west edge at `sigwxLegendWestLng` (36°E), `sigwxLegendWidthDeg` (3.5°) wide.
- **The legend stays readable on a turned map.** It does not turn with the map: it
  turns back in quarter turns (`sigwxLegendStepDeg`, 90°), so it is always upright
  or on its side, never at an odd angle. Being square, it covers the same patch of
  map either way. 0 makes it turn with the map. `sigwxLegendSquare` off lets it be
  as tall as its content; `sigwxLegendGapPct` is the gap left where paper was cut.
- Tapping the overlay does nothing — no popup; the full chart is in **Charts**.
- In dark mode the map panel's pale paper + terrain are knocked out so the base
  layer (CVFR, etc.) shows through — only the coloured hazard areas + labels
  overlay.
- **Fine-tune** everything in [Tuning Panel](Tuning-Panel) → *SIGWX overlay*
  (panel offset / scale / rotation / opacity / white-knockout, and the `sigwxLegend*`
  settings). The old `sigwxTbl*` offset and scale no longer apply; `sigwxTblOpacity`
  still sets the legend's opacity.

The original full chart opens from **Charts → 🌐 SIGWX charts** (image viewer by
valid time). **Pinch to zoom** in the viewer, drag to pan, double-tap to zoom in
or back out.

## Terrain vs altitude

**Extra layers → Terrain + the leg MSA row.** The one question a chart cannot answer: *does the
ground reach the altitude I am planning to fly?*

It shades **only** the ground that threatens the plan:

| Shading | Meaning |
| --- | --- |
| **Red** | Ground at or above the planned altitude |
| **Amber** | Ground within the clearance below it — the margin is thin |
| nothing | Everything else. A route planned well clear paints nothing at all |

The altitude it measures against is the **selected leg's**, or if nothing is selected, the
**lowest planned altitude on the route** — the leg that decides whether the plan is flyable.

### The clearance is the VFR minimum, not MSA

`terrainWarnClearanceFt` ships at **500 ft**, the rule outside congested areas. Over built-up
ground the rule is **1000 ft above the highest obstacle within 2000 ft horizontally**; set the
knob to 1000 to see that stricter picture.

It deliberately does **not** use the MSA buffer. MSA is terrain + 1000 ft on every leg
regardless — a planning figure, not a limit — and warning on it marks routes that are flown
every day: the LLHZ→LLHA coast run at 1000 ft passes over ~200 ft of ground. A warning that
fires on the ordinary case is the one nobody reads on the day it matters.

The grid's own resolution helps: each cell carries the **maximum** elevation over roughly a
kilometre, so sampling along a leg approximates *the highest thing within about 2000 ft of
track* rather than the elevation of one point beneath it.

### Legs and waypoints the plan does not clear

A leg whose planned altitude fails the clearance gets a **casing under the route line**, and the
waypoints at each end get a **ring** — those are the points you read when deciding what to file.
Red where the ground is above the plan, amber where the margin is thin; a waypoint on both takes
the worse. It is drawn beneath everything, so the line, its kites and its labels are untouched.

Legs with no altitude typed are not marked: there is nothing to contradict.

### What it judges, and what it cannot see

It judges **the line you draw**. A direct leg sketched where the published corridor bends around
terrain is flagged — correctly, but that is the sketch, not the route. (A straight BOREN→LLHA
line crosses the Carmel at 1578 ft; the published arrival, BOREN→HOTRM→DAROM→GALIM→LLHA, never
exceeds ~900 ft and is silent at a normal altitude.)

There is **no obstacle data**: masts, antennas and cables are not in the grid, and a ridge
narrower than a cell can hide in the average. Outside the covered box nothing is drawn at all.

> **Planning aid only — not a terrain-awareness system.** Verify against the current chart.

### In the flight plan

The [flight-plan](Flight-Plan) profile strip draws the same grid as a ground silhouette under
the altitude line, with a dashed safe-altitude line at terrain + MSA buffer, so a leg planned
into rising ground is visible rather than arithmetic.

## LSA bubbles (Low Alt layer)

Toggle **Show LSA bubbles** to overlay LSA airspace areas — "bubbles" — as
filled rings under the waypoints. This control only appears on the **Low Alt**
base layer; the bubbles exist nowhere else, so on other layers the toggle is
hidden. The toggle defaults **on** and its state is remembered.

- **Legend colours** — matching the official chart:
  - **always** = green outline + pale-green fill (in force every day);
  - **weekend** = black outline + tan fill (in force on the Israel weekend,
    Fri–Sat, only).
- **Named bubbles** — a bubble's name is drawn at its centroid once you're
  zoomed in enough to read it (Hebrew name on the Hebrew UI, English otherwise).
- **📋 LSA bubbles** — a list button in the **Charts** section (shown only while
  the overlay is on and areas have loaded on the Low Alt layer). It opens a list
  of the bubbles (weekend ones tagged); **click a row to zoom to that bubble**,
  which flashes amber briefly so you can spot it.

- **Activity sites** — drawn with the bubbles (same toggle): 6 **parachute drop zones**
  (Rosh Pina, Akko, Ramat David, Habonim, Masada, Teyman) and 24 **hang-glider / paraglider
  launch** points, read off the LSA chart's legend. Hidden below zoom 9 (`activityMinZoom`).
- **Legend** — on Low Alt the map legend adds the chart's own rows: frequency change, bubble
  every day, bubble weekends only, parachute drop zone, hang-glider / paraglider launch.

The bubble data comes from `data/lsa-areas.json`.

## Choosing which airfields show ("Show plates for")

The airfield-plate overlays below (circuit / training / CVFR / helicopter /
comm-failure / aerodrome chart) are one **Show airfield charts** toggle with a **Which chart**
picker — one type at a time — and share one **Plate opacity** slider and a **Show plates for**
picker at the top of the *Airfield plates* group. Because two nearby fields'
full-page plates can overlap (e.g. LLKS and LLIB), the picker limits which
airfields' plates are drawn:

- **All airfields** (default) — every field's plate for each enabled overlay.
- **Auto (route start + end)** — only the plates for the first and last airfield
  on your current route; updates live as you edit the route.
- **A single airfield** — show only that field's plates.

The choice applies across all the plate types and is remembered
(`navaid.plateAirfield`).

## Circuit overlays

Toggle **Show circuit patterns** to lay each airfield's official circuit /
VFR plate on the map, georeferenced in place, so you can see the published
traffic pattern against the live chart and your route. An **opacity** slider
(default **60 %**, with a ↻ reset) fades the plates against the base map; the
toggle and opacity are both remembered.

- **Coverage** — Israeli GA airfields with a georeferenced circuit plate:
  LLHZ, LLHA, LLIB, LLBS, LLAR, LLBO, LLEY, LLMZ, LLFK, LLKS, LLKZ, LLMG, LLRS.
  Airfields whose only plate is a text sheet (not a map) are omitted.
- **Georeferencing** — each plate is cropped to its map neat-line and pinned so
  its runway sits on the real runway (anchored to the OSM runway / the plate
  graticule), i.e. it registers with the CVFR base map.

The plate images live in `docs/circuit-img/`; the bounds are the
`circuit_overlay` field on each airfield in `data/airfields.json`.

## Training-area overlays

Toggle **Show training areas** to overlay each airfield's training-area
(אזורי אימון) plate — the numbered training zones, entry/exit routes and
holding areas around the field. Independent of the circuit toggle, with its own
**opacity** slider (default **60 %**, ↻ reset); both remembered.

- **Coverage** — airfields with a training-area plate: LLHA, LLHZ, LLIB, LLBS,
  LLMG, LLRS.
- **Georeferencing** — bounds are derived from the plate's labelled
  meridians/parallels (the same true-coordinate grid the CVFR base uses), so the
  zones register with the base map.

Images live in `docs/training-img/`; bounds are the `training_overlay` field in
`data/airfields.json`.

## CVFR routes

Toggle **Show CVFR entry/exit routes** to overlay each airfield's official CVFR
entry/exit route plate (נתיבי כניסה ויציאה CVFR) — the published low-level
transit routes into and out of the field. Own **opacity** slider (default
**60 %**, ↻ reset); both remembered.

- **Coverage** — every field that publishes a route plate: LLAR, LLBO, LLBS,
  LLEY, LLFK, LLHA, LLHZ, LLIB, LLKS, LLMG, LLMZ, LLRS. Four of those plates are
  not printed north-up — LLFK, LLIB, LLMG and LLRS — so their overlays carry three
  corners (`tl`/`tr`/`bl`) instead of a north-up box (`sw`/`ne`).
- **Georeferencing** — cropped to the neat line, bounds fitted to the plate's own
  labelled graticule, snapped to the minute ticks in the gutter between the double
  neat line (only one of the two label rows is centred on them). Two checks before
  a plate ships: the degrees-per-pixel ratio must equal cos(latitude) — true only
  if the projection was read correctly — and the airfield must land where the plate
  draws it.
- **Tool** — `scripts/georef-plate.py` does the fit and the crop:
  `python3 scripts/georef-plate.py "docs/byop/<plate>.pdf" <ICAO> --write`. Plates
  whose labels are drawn as outlines (LLBO) carry no readable text; measure their
  label centres off the render and pass `--lon`/`--lat`.

Images live in `docs/cvfr-img/`; bounds are the `cvfr_overlay` field in
`data/airfields.json`.

## Comm-failure entry

Toggle **Show comm-failure joining** to overlay the radio comm-failure joining
chart (הצטרפות בתקלת קשר מנתיבי CVFR) — the routes to fly to rejoin the field
after a radio failure. Own **opacity** slider (default **60 %**, ↻ reset).

- **Coverage** — LLHA (dedicated comm-failure plate) and LLHZ (its own
  loss-of-comm chart). Fields whose comm-failure procedure is text only (no map)
  are omitted.

Images live in `docs/commfail-img/`; bounds are the `commfail_overlay` field in
`data/airfields.json`.

## Aerodrome chart

Pick **Aerodrome chart** (תרשים שדה) under **Which chart** to lay the AIP Annex A aerodrome
chart on the map: runways, taxiways, aprons, holding points and the field's own notes.

- **Coverage (11)** — LLAR, LLBS, LLEY, LLFK, LLHA, LLHZ, LLIB, LLKZ, LLMZ, LLRS, LLER.
  LLBG and LLMG are left out: their charts could not be placed reliably.
- **Placed on the airport the VFR chart draws** — the CVFR and Low Alt charts draw an airport
  as a runway symbol larger than the real runway, and often 100–300 m from it. Each aerodrome
  chart is scaled, moved and turned so its runway lands on that symbol, so it reads against the
  chart you fly. Over Satellite or OpenStreetMap it is therefore larger than the real runway.
- **Readable from about zoom 15.**

Images live in `docs/adc-img/`; corners are the `adc_overlay` field in `data/airfields.json`,
built by `scripts/georef-adc.py` and refitted to the chart symbol by
`scripts/adc-vfr-capture.js` + `scripts/adc-fit-vfr.py`. `defaultShowAdc` / `navaid.showAdc`.

## Helicopter routes

Toggle **Show helicopter entry/exit routes** to overlay each field's helicopter
entry/exit route plate (נתיבי כניסה ויציאה מסוקים). Own **opacity** slider
(default **60 %**, ↻ reset). It ships **off** (`defaultShowHeli`) — switch it on when you
need it. This is separate from the Helicopters *base chart*, which the live site does not
offer at all (see [Map Layers](Map-Layers)).

- **Coverage** — LLBS, LLHA, LLHZ, LLIB. (LLMG's only "helicopter" sheet is its
  training-areas chart, already covered by the training overlay.)

Images live in `docs/heli-img/`; bounds are the `heli_overlay` field in
`data/airfields.json`.

## ATS routes chart

Moved: the CAA's ENR 6.1 sheet is a **chart**, not an overlay drawn on one, so it lives in the
**Layer** picker with CVFR, Low Alt and the rest — see
[Map Layers](Map-Layers#ats-routes-enr-61). To read it over another chart, pick it there and
set **Base map** in Display to what you want underneath.

## Instrument charts (SID / approach / STAR)

Its own frame, below the airfield plates. **Show IFR chart** draws one instrument sheet and
**Which chart** says which — LLBG alone publishes twenty that can be placed, so a single
toggle would stack twenty pictures of the same few miles.

- **Coverage** — 23 sheets: LLBG (ILS 08/12/30, LOC 12/21, six RNPs, seven SIDs, STAR 12-1,
  VAC 30-2), LLIB (SID 15/33, VOR approach) and LLHZ's נספח ח׳ departure to the ATS routes.
- **One at a time**, and it cancels the VFR plates as they cancel each other: an approach
  plate and a CVFR entry sheet are two pictures of the same ground.
- **"Show plates for" does not reach it.** That control narrows layers which draw a sheet per
  field; this one draws the sheet you named, at the field you named it for.
- **Picking a sheet takes the map to it** — unless a fix is driving the map.
- **The positions the sheet prints in full become chart points** while it is showing: tap one
  for the inspector, or put it in a route. Twenty of them across thirteen sheets — a VOR, an
  IAF, the field. A fix the sheet names *without* a position is not invented. They stay on
  **every base layer** while the sheet shows: switching to the ATS layer, whose own points do
  not include them, does not drop them.
- **LLHZ's ATS departure** also offers **SFAIM**, the mandatory reporting point it departs to, at
  the CVFR dataset's position — so it can be tapped and put in a route from the departure sheet.
  The sheet is placed north-up from its own graticule; NAT, BGN and the field land on the app's
  own stations and runway.

Not every instrument sheet can be drawn. Every LLER SID, IAC and STAR, four LLBG STARs and
Haifa's STAR are schematics with no graticule: nothing to place them by, and a plausible
guess on an approach chart is worse than none. They stay in [Charts](Charts-Modal).

Images live in `docs/ifr-img/`; bounds, designation and points are the `ifr_overlays` field in
`data/airfields.json`, built by `scripts/build-ifr-overlays.py` and
`scripts/extract-plate-points.py`.

## Show on map, from a chart

Any plate the map can draw carries **🗺 Show on map** in its viewer, beside Open and
Download. It switches the right layer on, points **Show plates for** at that field and goes
there; for an instrument sheet it selects that sheet rather than leaving you to find it in
the list. A text page or a parking chart has nothing to draw, so it has no button.

## Controlled & restricted airspace

**Extra layers → Controlled & restricted airspace** draws 106 areas: the 46
prohibited (`LLP*`), 26 restricted (`LLR*`) and 21 danger areas (`LLD*`) of the domestic AIP,
**chapter A-17** (update 2/26, 26 November 2026), the nine Ben-Gurion TMA sectors of **ENR 2.1**, and the four CTRs of **AD 2.17** — Haifa,
Ben-Gurion, and Eilat Ramon north and south. Prohibited red, restricted amber, danger purple,
TMA blue, CTR teal, each labelled with its identifier and vertical limits from zoom 9 up, once the
area is large enough on the screen to carry them.

Five different things share the layer, which is why it is not called "blocked airspace":

| | Means |
|---|---|
| `LLP12` | **Prohibited** — closed |
| `LLR24` | **Restricted** — conditional: published hours, an activating NOTAM, or a live-fire / parachuting window |
| `LLD51` | **Danger** — hazardous activity: parachuting, drones, model aircraft |
| `BG TMA W` | **Controlled** — Ben-Gurion's own airspace, entered with a clearance |
| `LLHA CTR` | **Controlled** — the airspace around a field, entered with a clearance from its tower |

**The outline is only half the answer.** These boundaries are lateral: a leg that crosses
one on the map may be thousands of feet above or below it. That is why every area is
labelled with its limits, and why the inspector compares them against your route.

### Tapping an area

The [Inspector](Inspector#airspace) shows what the AIP prints beside the boundary: class in
words, vertical limits, activity (training, live fire, parachuting…), the schedule with
**active now / not active now** where the printed hours decide it, *Activation: by NOTAM*
with any live NOTAMs naming the area, the area's own quoted name (*"Eilat" (LLR27)*), its
size, its distance and bearing from you, and the AIP edition it was read from. TMA sectors
also carry their controller's frequencies — APP/DEP control 120.500, TMA control 119.500 and
the secondaries.

With a route loaded it also says where that route stands: *clear of it*, *crosses it, inside
its limits*, or *crosses it, below the base (4000 ft)*.

**Active now is only claimed where the text decides it.** `H24`, and windows like
`Sun 04:00 (UTCW) – Thu 19:00 (UTCW)`, are read in UTC. Anything resting on sunrise, sunset
or the holiday calendar shows nothing rather than guessing — a confident "not active" over a
live-fire area is the one wrong answer that matters.

### What is not on it

- **LLR107, LLR120 and LLR601**: drawn on A-17's map only, with no coordinates.
- **Distances to keep from the borders** (6 km from Gaza and Syria, 3 km from Egypt and Lebanon) and the
  rule for flying north of 33°00'N.
- **Nature reserves and national parks** (A-17 annex E lists names and heights, no boundaries).
- **The LLU circles**, which close small areas to drones, light sport aviation and helicopters off
  the published routes.
- Temporary closures: those are NOTAMs.

A-17 also says that where a published route meets a closed area, the route prevails. The route check
still names the area.

### Where the data comes from

`docs/data/airspace.json`, built by `scripts/extract-airspace.py` from the AIP PDFs kept in
`docs/byop-enr/`, then by `scripts/extract-a17.py` from A-17's coordinate tables. A daily check of the
CAA's page opens an issue when a new edition is posted. The AIP describes a boundary the way a controller reads it out — corner
lists, *"A circle radius 6 KM centered on…"*, *"then a clockwise arc radius 47 NM centered
on…"* — and the script turns that into closed rings.

It refuses rather than guesses: LLP20 prints no coordinates at all and is left out by name,
and a boundary that follows a national border is reported instead of invented. Re-run it
after an AIRAC update and bump `?v=` in `loadAirspace()`.

Tunables: `defaultShowAirspace`, `airspaceProhibitedColor`, `airspaceRestrictedColor`,
`airspaceDangerColor`, `airspaceTmaColor`, `airspaceFillAlpha`, `airspaceLineWidthPx`, `airspaceLabelMinZoom`,
`airspaceLabelMinPx`, `airspaceLabelFontPx`.

## Airways (IFR)

**Extra layers → Airways (IFR)**, beside the airspace, draws the 44 ATS routes of the AIP's
**ENR 3.1** — 125 segments — in blue: dashed where the segment is **conditional** (only by
ATC, or at published times), with an arrow where it is **one-way**. Designators (`J10`,
`L53`…) appear from zoom 8, and each segment's lower–upper limits (`6000–FL370`) from zoom 10.
Off by default; remembered and synced like the other layers.

Tap a segment and the [Inspector](Inspector) reads its ENR 3.1 row: the track and
flight-level series (odd / even, with any condition) **each way** it may be flown, *One way*
where it is, distance, limits, lateral limits, controlling unit and frequencies, class, RNP
and the route's remarks. ENR 3.1 prints no minimum en-route altitude, so the row says
**not published** rather than a number nobody printed.

The data is `docs/data/ats-airways.json`, built by `scripts/extract-ats-routes.py` from
`docs/byop-enr/ENR-3.1_ATS-routes.pdf`. Every point is checked against the ATS route graph;
the few coordinate misprints in the AIP are listed by name, and any other disagreement stops
the build. Two segments whose ends are on no chart (Y143 VURDI–RAHAT, Y84 RAHAT–SOKET) are
left out.

Tunables: `defaultShowAirways`, `airwayColor`, `airwayLineWidthPx`, `airwayConditionalDashPx`,
`airwayConditionalGapPx`, `airwayArrowPx`, `airwayArrowLabelOffsetPx`, `airwayLabelMinZoom`,
`airwayLimitsMinZoom`, `airwayHitPx`.

## Putting a layer away (✕)

Every overlay the map draws — a circuit, a CVFR sheet, an instrument chart, the ATS
plate — carries a small **✕** at its top-left corner. It turns that layer off from the
chart itself, without going back to the menu to find which of several tick-boxes put it
there. It hides the whole family, not the one sheet: that is what "put this away" means
when you are looking at it.

## Aligning overlays (`?align=1`)

The airfield-plate overlays (circuit / training / CVFR / helicopter /
comm-failure) can be nudged, scaled and rotated by eye against the base map — a
hidden developer / power-user tool, off by default (like the
[Tuning Panel](Tuning-Panel)). Enable it with `?align=1` in the URL (e.g.
`https://navaid.supino.org/?align=1`); an **Align overlays** toggle then
appears in the **Airfield plates** group.

1. Turn on the overlay layer you want to fix (e.g. *Show circuit patterns*).
2. Tick **Align overlays**, then click the overlay on the map to select it.
3. Drag to align: **centre** = move, **corner squares** = scale,
   **top dot** = rotate.
4. The floating panel shows the live corners; every drag **auto-saves** to
   `localStorage["navaid.overlayBoundsOverrides"]` (survives reload).
5. **Copy coords** exports the adjusted geometry as JSON to bake into
   `airfields.json`; **Reset this** / **Reset all** discard overrides.

An override wins over the `airfields.json` bounds for that plate until reset.
Overlays can be axis-aligned (`sw`/`ne`) or rotated (three corners
`tl`/`tr`/`bl`, rendered via `L.imageOverlay.rotated`) — e.g. the LLHZ and LLBO
circuit plates are stored rotated.

## Layer groups

The Extra-layers menu is organised into titled, bordered frames, each grouping
related toggles: **NOTAMs & wind** (NOTAMs, per-leg wind effect, wind field),
**Weather charts** (wind/temp PWX, significant weather SIGWX), **Airspace**
(LSA bubbles), **Airfield plates** (the six georeferenced IAA-plate overlays above) and
**Enroute charts** (the ATS routes sheet, which is not a plate and says so by having a frame
of its own). Frames whose layers are unavailable on the current base map collapse out of the
menu.

## Notes

- IMS / NOAA / IAA data is advisory and may lag; always
  confirm against an official briefing.
- A scheduled monitor (`charts-monitor.yml`) checks each data feed's freshness
  and opens a tracking issue if a feed goes stale.

## NavAid pilots

One control, three choices, drawing everyone who shares their position publicly, from the NavAid
relay — not ADS-B:

- **Off** — nobody is shown, and your own aircraft is not public (a private Follow me link goes on).
- **See others** — everyone shown, without being seen: on the secret viewing link, or for the rest of
  a share that was public (picking it takes you off the public channel; the others stay until that
  share ends). Otherwise it is dimmed, and a tap says to choose Share & see.
- **Share & see** — you go public and see everyone, in one tap. Not sharing yet, it opens the usual
  Follow me step (the identifier, then the link to hand round) with **Public** already ticked;
  cancel there and nothing is left switched on.

A public share turned on in the Follow me dialog shows here as **Share & see** too: being seen is
seeing. A line under the control says what the choice means — who you see, and whether they see you. See [Follow me → Public share](Follow-Me#public-share-see-and-be-seen-by-every-navaid-pilot).

**Tap a pilot** for their panel, as for an ADS-B aircraft: the registration, then altitude, ground
speed, track (magnetic, then true), heading, **last update** (amber once they have been silent a
while) and position — what their own phone sent, nothing editable. **Follow pilot** keeps them in
view as their fixes come in. The panel reads each new fix, and closes when they stop sharing. It
opens even while your own position is showing (where other panels wait for Settings): you only see
other pilots while you share yours.
