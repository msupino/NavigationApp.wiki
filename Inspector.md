🇮🇱 [עברית](Inspector-he)

# Inspector

The panel that opens when you select something on the map. What it shows depends on **what** you selected — a waypoint, a leg, a note, or an overlay item.

## Opening and closing

- **Click a waypoint, leg, note, VOR or NOTAM** — the inspector opens on that item.
- **Esc**, or the ✕ in its header — closes it.
- Drag the header to move it; the position is remembered per language (`navaid.inspPos.<lang>`).

With no route on the map, clicking a chart point (nav waypoint, airfield, VOR) **inspects** it. On a first run, while the "click to start a route" hint is still up, that first click starts the route instead — see [Route and Legs](Route-and-Legs).

## Waypoint

| Row | Notes |
| --- | --- |
| **Waypoint name** | Editable. Defaults to `WP 1`, `WP 2`, … or the snapped point's name |
| **Latitude** / **Longitude** | Read-only, in degrees + decimal minutes (`32°18.0'N`) |
| **Satellite** | A thumbnail of the point, with **Expand** for a larger view |
| **VOR ref** | Optional per-waypoint VOR; overrides the global reference for this point's radial/DME |
| **Add freq change (Z)** | Drops a frequency-change callout at this waypoint |
| **🗑 Delete waypoint (D)** | Removes it, re-syncing the legs |
| **↻ Reset waypoint name** | Back to the automatic name |

## Leg

| Row | Notes |
| --- | --- |
| **Speed (kt)** | Per-leg planned speed. Drives ETE and fuel |
| **Heading** | Computed magnetic course, read-only |
| **Inbound / Outbound altitude (ft)** | Planned altitudes. Blank is allowed and means "not set" |
| **Safe altitude (ft)** | Only with **Show MSA** on and terrain data loaded: `ceil((highest terrain along the leg + msaBufferFt) / 100) × 100`, shown red if the planned altitude is below it |
| **↻ Reset marker position** | Returns the leg's labels to their default offsets |
| **＋ Add identification point** | Anchors a reporting-point oval to this leg |

> MSA here is a **planning aid built from an SRTM grid**, not a terrain-warning system.

## What the inspector does *not* show

- No free-text note field on a waypoint — notes are separate objects you add to the map (see [Waypoints and Notes](Waypoints-and-Notes)).
- No distance-from-previous, bearing-to-next, or sequence number. Those live in the [Flight Plan](Flight-Plan) table, per leg.

## On a phone

The inspector becomes a bottom sheet with a capped height, so the map stays visible above it, and its Delete / Reset actions stick to the bottom edge rather than sliding below the fold.

## See also

- [Route and Legs](Route-and-Legs) · [Waypoints and Notes](Waypoints-and-Notes) · [Flight Plan](Flight-Plan) · [VOR and Radial/DME](VOR-and-Radial-DME)
