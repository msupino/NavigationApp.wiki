# Print and Export

NavAid produces three things you might want to save or print:

1. A **PNG of the map + route**, framed for A3 or A4.
2. A **flight plan table**, sent to your printer / saved as PDF.
3. A **route file (JSON)** you can re-load, share, or version-control.
4. A **Google Earth tour (KML)** you can fly through.

## 1. PNG of the framed map

### Setting the frame

1. Click **A4** (or **A3**) in the **Print** section of the toolbar.
2. The first time, a modal asks **Landscape** vs **Portrait**.
3. A dashed page-frame rectangle appears on the map. **Drag** it to position your route inside it.
4. Tap **A4** / **A3** again to clear the frame.

### Saving

- Click **⬇ Save PNG**.
- The chart + your route is composited at the chosen layer's **maximum practical native tile zoom** (e.g. z13 for CVFR), not the on-screen zoom — so the export is print-sharp even if your map view is zoomed out.
- flight-maps.com tiles are pulled through `images.weserv.nl` to satisfy CORS. OSM and Esri tiles support CORS directly.
- A `Saving…` indicator shows while tiles are being fetched and composited. For large frames at the highest zoom this can take a few seconds.

### Quality notes

- Output is 2× device pixel ratio by default.
- The map bearing is forced to **north-up** during export (so the printed page is always readable), then restored.
- Map opacity is currently **not** applied during export — see [issue #77](https://github.com/msupino/NavigationApp/issues/77).
- For very large rotated frames at high zoom, the export tile canvas can exceed safe size and silently fail — [issue #79](https://github.com/msupino/NavigationApp/issues/79).
- During export, avoid panning/zooming/rotating the map ([issue #74](https://github.com/msupino/NavigationApp/issues/74)).

## 2. Flight plan print

See [Flight Plan](Flight-Plan). The **Print** button on the modal sends the table to your printer / OS print-to-PDF.

## 3. Route JSON

- **⬇ Export** — downloads `route-YYYYMMDD-HHmmss.json` with the entire route + notes.
- **⬆ Import** — loads a route JSON. Garbage / non-numeric coordinates are rejected with an error rather than silently blanking the map.

### JSON schema (simplified)

```json
{
  "waypoints": [
    { "lat": 32.084, "lng": 34.778, "name": "TLV" }
  ],
  "legs": [
    { "inboundAltitude": 3000, "outboundAltitude": 3000, "flightSpeed": 90,
      "inLabel":  { "a": 0, "p": 44 },
      "outLabel": { "a": 0, "p": -44 } }
  ],
  "notes": [
    { "lat": 32.55, "lng": 35.55, "text": "climb 4500ft",
      "color": "#ffd84a", "shape": "rect" }
  ]
}
```

Per-leg `flightSpeed` (kt) and `inboundAltitude` / `outboundAltitude` (ft MSL) live on the leg, not the waypoint. `inLabel` / `outLabel` are leg-marker offsets — `a` (along the leg) and `p` (perpendicular distance in px) — used by the renderer; they're created automatically and rarely need hand-editing.

## 4. Google Earth KML

- **✈️ Open route in Google Earth** writes a `.kml` containing a `gx:Tour`.
- The camera flies at the per-leg altitudes from your flight plan (MSL — `altitudeMode=absolute`).
- The route line and waypoints are clamped to the ground.
- Open the saved file in Google Earth Pro (desktop) for the tour; mobile clients accept the file but don't always play `gx:Tour`.

See [Google Earth](Google-Earth) for the full step-by-step guide, KML schema, and troubleshooting.
