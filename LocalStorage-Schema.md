# LocalStorage Schema

NavAid persists everything under the `navaid.*` key prefix. There is no other storage (no IndexedDB, no cookies).

## Keys

| Key | Type | Default | Notes |
| --- | --- | --- | --- |
| `navaid.route` | JSON string | `null` | Full route state: `{ waypoints, legs, notes }`. |
| `navaid.lang` | `"he"` / `"en"` | `"he"` | Last chosen language. |
| `navaid.layer` | string | `"CVFR"` | Base layer; migrated from older `"Nav"` / `"Heli"` keys. |
| `navaid.bearing` | number string | `"0"` | Map rotation in degrees. |
| `navaid.toolbarPos` | JSON `{ x, y }` | n/a | Toolbar screen position. |
| `navaid.toolbarCollapsed` | `"0"` / `"1"` | `"1"` on phones, `"0"` desktop | Toolbar collapse state. |
| `navaid.yellowAlpha` | number string | `"1"` | Label background opacity 0..1. |
| `navaid.mapOpacity` | number string | `"1"` | Base-map brightness 0.1..1 (live only, not export). |
| `navaid.wpSize` | number string | `"1"` | Waypoint circle / name multiplier 0.6..2.0. |
| `navaid.magVar` | number string | `"-5"` | Magnetic variation (value-added-to-true), ±30°. |
| `navaid.showNavWP` | `"0"` / `"1"` | `"1"` | "Show Nav Waypoints" toggle. |
| `navaid.showWpName` | `"0"` / `"1"` | `"1"` | "Show Waypoint names" toggle. |
| `navaid.rotateWpName` | `"0"` / `"1"` | `"0"` | "Rotate waypoint names 90°" toggle. |
| `navaid.showReturn` | `"0"` / `"1"` | `"0"` | "Show return path" toggle. |
| `navaid.showMidLeg` | `"0"` / `"1"` | `"0"` | "Show leg dist" toggle. |
| `navaid.highlightDiff` | `"0"` / `"1"` | `"0"` | "Highlight alt/speed diff" toggle. |
| `navaid.view` | JSON `{ lat, lng, zoom }` | n/a | Last map view. |
| `navaid.pageSize` | `"A3"` / `"A4"` | n/a | Last chosen page size. |
| `navaid.pageOrient` | `"L"` / `"P"` | n/a | Last chosen orientation. |

This list is normative as of `v1.268`.

## Reading / writing

All access goes through small helpers in `core.js` / `ui.js` that catch and ignore storage errors (private browsing, quota exceeded). Failure modes:

- **Quota exceeded** — writes are currently silent ([issue #80](https://github.com/msupino/NavigationApp/issues/80)).
- **JSON parse error on `navaid.route`** — older versions wiped the value silently ([issue #73](https://github.com/msupino/NavigationApp/issues/73)).

## Schema of `navaid.route`

```jsonc
{
  "waypoints": [
    {
      "lat": 32.084,
      "lng": 34.778,
      "name": "TLV",        // optional; defaults to sequence number
      "speed": 90,           // kt; per-waypoint hint, mostly carried via legs
      "altitude": 3000,      // ft MSL; per-waypoint
      "mhdg": 0              // not authoritative; recomputed from leg geometry + magVar
    }
  ],
  "legs": [
    {
      "inboundAltitude": 3000,
      "outboundAltitude": 3000,
      "speed": 90,
      "inLabel":  { "a": 0, "p": 44 },  // marker offset: angle & perpendicular px
      "outLabel": { "a": 0, "p": 44 }
    }
  ],
  "notes": [
    {
      "lat": 32.55,
      "lng": 35.55,
      "text": "climb 4500ft",
      "color": "#ffd84a",
      "shape": "rect"   // or "oval"
    }
  ]
}
```

`legs.length === max(0, waypoints.length - 1)`.

`inLabel` / `outLabel` are auto-created when a leg is rendered and may be edited by dragging the leg label. Missing keys default to `{ a: 0, p: 44 }`. Partial objects (e.g. `{ "a": 10 }` with no `p`) currently produce `NaN` offsets — fix tracked in [issue #82](https://github.com/msupino/NavigationApp/issues/82).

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
