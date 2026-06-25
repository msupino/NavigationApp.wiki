🇮🇱 [עברית](Settings-and-Persistence-he)

# Settings and Persistence

Everything NavAid remembers across reloads lives in `localStorage` under the `navaid.*` prefix. There is no server, no account, no cookie — it's all on your device.

## What's saved

| Key | Type | Purpose |
| --- | --- | --- |
| `navaid.route` | JSON | Waypoints, legs, notes. The complete route. |
| `navaid.lang` | `"he"` / `"en"` | Last chosen language. |
| `navaid.layer` | string | Base layer name (CVFR / Navigation / Low Alt / Helicopters / Satellite / OpenStreetMap). |
| `navaid.bearing` | number | Map rotation in degrees. |
| `navaid.toolbarPos.<lang>` | `{ x, y }` | Toolbar screen position, per language (`.he` / `.en`) — the RTL/LTR layouts mirror, so each keeps its own dragged spot. |
| `navaid.toolbarCollapsed` | `"0"` / `"1"` | Whether the toolbar is collapsed. |
| `navaid.sec.<id>` | `"0"` / `"1"` | Expand/collapse state per toolbar section (`build`, `view`, `display`, `charts`, `export`, `print`, `sim`). |
| `navaid.yellowAlpha` | number | Label background opacity (0..1). |
| `navaid.mapOpacity.v2` | number | Base-map brightness on screen and in PNG export (0.1..1). |
| `navaid.wpSize` | number | Waypoint circle / name size multiplier (0.6..2.0). |
| `navaid.legArrowSize` | number | Leg info marker size multiplier (0.3..2.0). |
| `navaid.showNavWP` | `"0"` / `"1"` | Navigation-waypoint overlay toggle. |
| `navaid.showAirfields` | `"0"` / `"1"` | Airfields overlay toggle. |
| `navaid.showVorStations` | `"0"` / `"1"` | VOR/DME station marker overlay toggle. Does not control radial/DME calculations. (`navaid.showVor` is the migrated legacy key.) |
| `navaid.vorRef` | string | Global reference VOR ident for map, inspector and Flight Plan radial/DME readouts. Removed when no VOR is selected. |
| `navaid.showFreqChanges` | `"0"` / `"1"` | Show/Add Freq Changes overlay and lightning callouts. Default on. Replaces the old `navaid.showCommChange` key; old stored-off values are ignored. |
| `navaid.showWpNames` | `"0"` / `"1"` | "Show Waypoint names" toggle. |
| `navaid.wpNameAngle` | `"0"` / `"90"` / `"180"` / `"270"` | Rotation of waypoint name labels (cycled by the ⟳ button). |
| `navaid.showReturn` | `"0"` / `"1"` | "Show return path" toggle. |
| `navaid.showMidLeg` | `"0"` / `"1"` | "Show leg dist" toggle. |
| `navaid.highlightDiff` | `"0"` / `"1"` | "Highlight alt/speed diff" toggle. |

This is the authoritative list at the time of writing. New keys are added rarely; see the [Changelog](Changelog).

## What's **not** saved

- Modal state (Flight Plan, orientation picker).
- Whether you're in **Add Waypoint** or **Add Note** mode.
- BYOP PDFs; those are repo files, not browser storage.
- Anything sent to the server (there is no server).
- Hidden `?tune=1` preview values. Tuning changes are intentionally page-local.

Frequency-callout edits are saved in `navaid.route`, because the callouts are route notes tagged with `cc`, `freqName`, and `freq`.

Per-leg VOR overrides are also saved in `navaid.route` as `legs[i].vorRef`. The global `navaid.vorRef` stays device-local.

### Temporary cross-navigation state

The selected waypoint is saved to `sessionStorage` (key `navaid.selected`) before a language switch or page refresh, and restored on the next page load. It is **not** persisted in localStorage — closing the tab discards it. This is transparent to the user; the inspector re-opens automatically after the reload if a waypoint was selected.

## Resetting

To wipe all NavAid state without affecting other sites:

```js
// In DevTools console at https://navaid.supino.org/
Object.keys(localStorage).filter(k => k.startsWith('navaid.')).forEach(k => localStorage.removeItem(k));
location.reload();
```

Or to wipe everything (including the service-worker caches):

1. DevTools → Application → Storage → **Clear site data**.
2. Reload.

## Quotas / errors

If `localStorage` is full or write-blocked (private browsing, quota exceeded), NavAid surfaces an alert so the user can export the route as JSON before continuing. Export periodically for very long sessions in any case.

If the saved route is invalid or corrupt, NavAid warns the user and preserves the original `localStorage["navaid.route"]` value instead of overwriting it with an empty route.

## Importing onto a different device

There is no automatic sync. Two workflows:

**File transfer:**
1. **⬇ Export** the route JSON on the source device.
2. Transfer the file (AirDrop, email, file-share).
3. **⬆ Import** on the destination device.

**Share link (faster, no file):**
1. **🔗 Share** on the source device copies a URL that encodes the route in the query string.
2. Open the URL on the destination device (max 64 waypoints; longer routes fall back to file transfer).

Toolbar position, slider values, language, etc. are per-device.
