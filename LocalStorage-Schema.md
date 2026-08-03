🇮🇱 [עברית](Home-he)

# LocalStorage Schema

NavAid persists everything under the `navaid.*` key prefix. There is no other storage (no IndexedDB, no cookies).

## Keys

| Key | Type | Default | Notes |
| --- | --- | --- | --- |
| `navaid.route` | JSON string | `null` | Full route state: `{ waypoints, legs, notes }`. |
| `navaid.lang` | `"he"` / `"en"` | `"he"` | Last chosen language. |
| `navaid.layer` | string | `"CVFR"` | Base layer. |
| `navaid.bearing` | number string | `"0"` | Map rotation in degrees. |
| `navaid.toolbarPos.<lang>` / `navaid.toolbarPosDesktop.<lang>` | JSON `{ x, y }` | n/a | Toolbar screen position, **per language** (`.he` / `.en`) — RTL and LTR layouts mirror, so each keeps its own spot. |
| `navaid.toolbarCollapsed` | `"0"` / `"1"` | `"0"` | Toolbar collapse state. |
| `navaid.theme` | `"light"` / `"dark"` | `"light"` | Display theme — **defaults to light**; a stored choice wins. |
| `navaid.yellowAlpha` | number string | `"1"` | Label background opacity 0..1. |
| `navaid.mapOpacity.v2` | number string | `"1"` | Base-map brightness 0.1..1 on screen and in PNG export. |
| `navaid.wpSize` | number string | `"1"` | Waypoint circle / name multiplier 0.6..2.0. |
| `navaid.legArrowSize` | number string | `"1"` | Leg info marker size multiplier 0.3..2.0. |
| `navaid.showNavWP` | `"0"` / `"1"` | `"1"` | "Show Navigation Waypoints" toggle. |
| `navaid.showAirfields` | `"0"` / `"1"` | `"1"` | "Show Airfields" toggle. |
| `navaid.showVorStations` | `"0"` / `"1"` | `"0"` | "Show VOR stations" marker overlay toggle. Radial/DME readouts can still work when markers are hidden. `navaid.showVor` is a legacy key migrated once to this and removed. |
| `navaid.vorRef` | string | `null` | Global reference VOR ident for map, inspector and Flight Plan radial/DME readouts. Removed when no VOR is selected. |
| `navaid.showFreqChanges` | `"0"` / `"1"` | `"1"` | "Show/Add Freq Changes" overlay and linked lightning callouts. Replaces legacy `navaid.showCommChange`; old stored-off values are ignored. |
| `navaid.showWpNames` | `"0"` / `"1"` | `"1"` | "Show Waypoint names" toggle. |
| `navaid.wpNameAngle` | `"0"` / `"90"` / `"180"` / `"270"` | `"0"` | Rotation of waypoint name labels in degrees (cycled by the ⟳ button). |
| `navaid.showReturn` | `"0"` / `"1"` | `"0"` | "Show return path" toggle. |
| `navaid.showMidLeg` | `"0"` / `"1"` | `"0"` | "Show leg dist" toggle. |
| `navaid.highlightDiff` | `"0"` / `"1"` | `"0"` | "Highlight alt/speed diff" toggle. |
| `navaid.sec.<id>` | `"0"` / `"1"` | `"0"` | Per-section expand/collapse state. `<id>` is one of `build`, `view`, `display`, `charts`, `export`, `print`, `sim`. Accordion: opening one section sets the others to `"0"`. |
| `navaid.pageOrient` | `"portrait"` / `"landscape"` | `"portrait"` | Print page orientation, flipped via the ▭/▯ button next to A3 / A4. Saved on every flip; restored on boot. |
| `navaid.aircraft` | JSON `{ gph, taxiGal }` | `{ gph: 8, taxiGal: 1.1 }` | Fuel calculator settings. Filled by the Flight Plan modal's Gallons per Hour + Taxi/T.O. (gal) inputs. |
| `navaid.fpPos` | JSON `{ x, y }` | n/a | Flight-Plan modal screen position (draggable via the title bar). |
| `navaid.commFreqOverrides` | JSON `{ [callSignId]: freq }` | n/a | Local frequency overrides per call sign, set via the inspector or the **📡 Freq table**. Keys are upper-cased call-sign IDs; values are validated MHz strings. Removed entirely when the last override is cleared. |
| `navaid.overlayBoundsOverrides` | JSON `{ [png]: {sw,ne} \| {tl,tr,bl} }` | n/a | Per-plate overlay geometry overrides from the `?align=1` [align editor](Extra-Layers#aligning-overlays-align1). Keyed by overlay PNG filename; axis-aligned (`sw`/`ne`) or rotated (`tl`/`tr`/`bl`). Wins over the `airfields.json` bounds until reset; removed when the last override is cleared. |
| `navaid.plateAirfield` | string (ICAO / `auto` / `""`) | `""` | "Show plates for" picker (*Extra layers → Airfield plates*): `""` = all airfields, `auto` = the route's first & last airfield, or a single ICAO. Applies to all five plate overlays. |
| `navaid.ai.provider` | string | `"gemini"` | Active [AI Assistant](AI-Assistant) LLM provider (`gemini` / `anthropic` / `openrouter` / `deepseek`). |
| `navaid.ai.key.<provider>` | string | n/a | The user's own API key per provider (BYOK). Sent only to that provider; never to a NavAid server. |
| `navaid.ai.model.<provider>` | string | per provider | Model id per provider (defaults `gemini-2.5-flash` / `claude-sonnet-5` / `openai/gpt-4o-mini` / `deepseek-chat`). |
| `navaid.ai.baseUrl` | string | n/a | Base-URL override for the OpenAI-compatible providers (OpenRouter / DeepSeek), e.g. a CORS proxy. |
| `navaid.ai.panelPos` | JSON `{ x, y }` | n/a | Dragged position of the assistant panel. |
| `navaid.ai.panelSize` | JSON `{ w, h }` | n/a | Resized size of the assistant panel. |

`sessionStorage` (per-tab, cleared on tab close):

| Key | Notes |
|---|---|
| `navaid.fpOpen` | `"1"` while the Flight Plan modal is open — restored across a language switch. |
| `navaid.selected` | JSON of the currently selected leg/waypoint/note — restored across a language switch. |

This list is normative as of `v1.2`.

## Reading / writing

All access goes through small helpers in `core.js` / `ui.js` that catch and ignore storage errors (private browsing, quota exceeded). Failure modes:

- **Quota exceeded** — NavAid surfaces an alert (errStorageFull) so the user can export the route before continuing.
- **JSON parse or schema error on `navaid.route`** - current versions warn and preserve the original saved blob instead of overwriting it with empty state.

## Schema of `navaid.route`

```jsonc
{
  "waypoints": [
    {
      "lat": 32.084,
      "lng": 34.778,
      "name": "TLV"          // required string; use "" for unnamed waypoint
    }
  ],
  "legs": [
    {
      "inboundAltitude": 3000,
      "outboundAltitude": 3000,
      "flightSpeed": 90,                // kt
      "vorRef": "NAT",                  // optional per-leg VOR override
      "inLabel":  { "a": 0, "p": 44 },  // marker offset: along leg & perpendicular px
      "outLabel": { "a": 0, "p": -44 }
    }
  ],
  "notes": [
    {
      "lat": 32.55,
      "lng": 35.55,
      "text": "climb 4500ft",
      "color": "#ffd84a",
      "shape": "rect"   // or "oval"
    },
    {
      "lat": 32.30,
      "lng": 34.95,
      "text": "Freq change",
      "color": "#ffd84a",
      "shape": "rect",
      "cc": "TYONA",
      "freqName": "PLUTO_WEST",
      "freq": "118.40"
    }
  ]
}
```

`legs.length === max(0, waypoints.length - 1)`.

`inLabel` / `outLabel` are marker offsets used by the renderer. `vorRef` on a leg is optional; when present, it overrides the global `navaid.vorRef` for that leg's Flight Plan Radial/DME cells. Frequency-change callouts are stored as notes so export/import and localStorage preserve the user's chosen call sign, frequency, and callout tail position. Current route JSON validation is strict for known fields while allowing extras for forward compatibility.

## Keys by group

This section is kept honest by `tests/settings-sync-allowlist.spec.js`, which fails when the app writes a `navaid.*` setting that is neither synced nor listed as device-local. Suffixed families use `&lt;…&gt;`: `.en` / `.he` for per-language positions, `.cvfr` / `.lsa` / `.heli` for per-chart preferences.


### Display toggles (`"0"` / `"1"`)

| Key | Purpose |
| --- | --- |
| `navaid.showCumTime` | Show cumulative time labels. |
| `navaid.showDrift` | Show drift lines. |
| `navaid.showMsa` | Show MSA rings. |
| `navaid.showReporting` | Show mandatory reporting points. |
| `navaid.showWind` | Show the wind-effect readout. |
| `navaid.showNotam.&lt;chart&gt;` | Show the NOTAM overlay — **per chart** (`.cvfr` / `.lsa` / `.heli`), plus `.last` for the value an untouched chart inherits. |
| `navaid.showLsaBubbles` | Show LSA bubbles (Low Alt layer). |
| `navaid.showCvfr` | Show the CVFR overlay. |
| `navaid.showHeli` | Show the helicopter overlay. |
| `navaid.showCircuit` | Show circuit overlays. |
| `navaid.showTraining` | Show training-area overlays. |
| `navaid.showCommfail` | Show comm-failure overlays. |
| `navaid.limitLegKites` | Keep leg kites inside their leg. |
| `navaid.forceSnap` | Snap new waypoints to the nearest known point. |


### Sizes, widths and opacities (number)

| Key | Purpose |
| --- | --- |
| `navaid.legLineWidth2` | Route line width. **`2` suffix on purpose** — the key was bumped when the slider range changed, so the old `navaid.legLineWidth` is dead. |
| `navaid.driftLineWidth` | Drift line width. |
| `navaid.legArrowAlpha` | Leg-arrow (kite) opacity. |
| `navaid.cvfrOpacity` | CVFR overlay opacity. |
| `navaid.heliOpacity` | Helicopter overlay opacity. |
| `navaid.circuitOpacity` | Circuit overlay opacity. |
| `navaid.trainingOpacity` | Training-area overlay opacity. |
| `navaid.commfailOpacity` | Comm-failure overlay opacity. |
| `navaid.plateOpacity` | Plate overlay opacity. |
| `navaid.windFieldOpacity` | Wind-field overlay opacity. |
| `navaid.windFieldAlt` | Wind-field altitude (ft). |


### Aircraft, plan and export

| Key | Purpose |
| --- | --- |
| `navaid.defaultSpeed` | Default leg speed (kt) from **View/Set → Default speed**; drives `defaultLegSpeedKt` and outranks the remote config. |
| `navaid.profileVS` | Vertical speed (ft/min) used to draw the profile ramp. Never affects leg time. |
| `navaid.geTourSpeed` | Google Earth tour playback multiplier (`0.5` / `1` / `2` / `4`). Absent means 1x. |
| `navaid.fpColumns` | JSON — which Flight Plan columns are hidden. |
| `navaid.pageSize` | Print page size (`A4` / `A4x2` / …). |
| `navaid.vorFreqOverrides` | JSON — user corrections to VOR frequencies. |
| `navaid.airfieldFreqOverrides` | JSON — user corrections to airfield frequencies. |


### Data source and view

| Key | Purpose |
| --- | --- |
| `navaid.navDataPrefix` | Explicit **Nav waypoints from** choice (`cvfr` / `lsa` / `heli`); overrides the base layer. |
| `navaid.view` | JSON — last map centre and zoom. |
| `navaid.routes` | JSON array — the saved-route library (routes and recorded GPS tracks). |
| `navaid.tracks.shown` | JSON — which saved GPS tracks are drawn. |


### One-time hints and device-local UI state

| Key | Purpose |
| --- | --- |
| `navaid.hintEmptyRoute` | `"1"` once the empty-route hint has been shown. |
| `navaid.searchTipDone` | `"1"` once the search tip has been retired (after the first search). |
| `navaid.searchShown` | `"0"` when the docked desktop search panel has been dismissed. |
| `navaid.legendPillW` | Measured width of the route-summary pill, so the legend can reserve space. |
| `navaid.localTiles` | `"1"` when offline tiles are in use. |


### Simulator and dev tools

| Key | Purpose |
| --- | --- |
| `navaid.simOn` | `"1"` when the simulator link is enabled. |
| `navaid.simUrl` | Simulator endpoint URL. |
| `navaid.simFollow` | `"1"` when the map follows the simulated aircraft. |
| `navaid.editor.points` | JSON — scratch data for the `?edit=1` overlay editor. |
| `navaid.editor.polys` | JSON — scratch polygons for the same editor. |

## Reset / migration

To wipe everything NavAid owns:

```js
Object.keys(localStorage)
  .filter(k => k.startsWith('navaid.'))
  .forEach(k => localStorage.removeItem(k));
location.reload();
```

Old single-language keys (`"Nav"`, `"Heli"`) are migrated to the new layer names on first load by a small migration shim in `core.js`.

## Naming rules for new keys

- Always prefix `navaid.`.
- Store strings; serialize objects via `JSON.stringify`.
- Read with `try { … } catch (e) { /* storage unavailable */ }`.
- Document the key here when you add it.
