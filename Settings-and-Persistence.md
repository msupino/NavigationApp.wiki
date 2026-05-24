# Settings and Persistence

Everything NavAid remembers across reloads lives in `localStorage` under the `navaid.*` prefix. There is no server, no account, no cookie — it's all on your device.

## What's saved

| Key | Type | Purpose |
| --- | --- | --- |
| `navaid.route` | JSON | Waypoints, legs, notes. The complete route. |
| `navaid.lang` | `"he"` / `"en"` | Last chosen language. |
| `navaid.layer` | string | Base layer name (CVFR / Navigation / Low Alt / Helicopters / Satellite / OpenStreetMap). |
| `navaid.bearing` | number | Map rotation in degrees. |
| `navaid.toolbarPos` | `{ x, y }` | Toolbar screen position. |
| `navaid.toolbarCollapsed` | `"0"` / `"1"` | Whether the toolbar is collapsed. |
| `navaid.sec.<id>` | `"0"` / `"1"` | Expand/collapse state per toolbar section (`edit`, `map`, `route`, `display`, `print`). |
| `navaid.yellowAlpha` | number | Label background opacity (0..1). |
| `navaid.mapOpacity` | number | Base-map brightness on screen and in PNG export (0.1..1). |
| `navaid.wpSize` | number | Waypoint circle / name size multiplier (0.6..2.0). |
| `navaid.legArrowSize` | number | Leg info marker size multiplier (0.3..2.0). |
| `navaid.magVar` | number | Magnetic variation (value-added-to-true convention, ±30°). |
| `navaid.showNavWP` | `"0"` / `"1"` | Navigation-waypoint overlay toggle. |
| `navaid.showAirfields` | `"0"` / `"1"` | Airfields overlay toggle. |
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

### Temporary cross-navigation state

The selected waypoint is saved to `sessionStorage` (key `navaid.selected`) before a language switch or page refresh, and restored on the next page load. It is **not** persisted in localStorage — closing the tab discards it. This is transparent to the user; the inspector re-opens automatically after the reload if a waypoint was selected.

## Resetting

To wipe all NavAid state without affecting other sites:

```js
// In DevTools console at https://msupino.github.io/NavigationApp/
Object.keys(localStorage).filter(k => k.startsWith('navaid.')).forEach(k => localStorage.removeItem(k));
location.reload();
```

Or to wipe everything (including the service-worker caches):

1. DevTools → Application → Storage → **Clear site data**.
2. Reload.

## Quotas / errors

If `localStorage` is full or write-blocked (private browsing, quota exceeded), saves currently fail silently - known limitation, see [issue #80](https://github.com/msupino/NavigationApp/issues/80). Export your route as JSON periodically if you have a very long session.

If the saved route is invalid or corrupt, NavAid warns the user and preserves the original `localStorage["navaid.route"]` value instead of overwriting it with an empty route.

## Importing onto a different device

There is no automatic sync. The recommended workflow:

1. **⬇ Export** the route JSON on the source device.
2. Transfer the file (AirDrop, email, file-share).
3. **⬆ Import** on the destination device.

Toolbar position, slider values, language, etc. are per-device.
