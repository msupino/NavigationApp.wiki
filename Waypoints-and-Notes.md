🇮🇱 [עברית](Waypoints-and-Notes-he)

# Waypoints and notes

## Waypoints

**Adding** — click the map in add mode (**A**), press Enter on a search result, load a template, or click a chart point while the first-run hint is up. With **Snap to nearest point** on, a new waypoint jumps to the closest known point and takes its name.

**Selecting and editing** — click it to open the [Inspector](Inspector): name, coordinates, satellite thumbnail, VOR reference, add a frequency change, delete, reset the name.

**Deleting** — **D**, or the Delete button in the inspector. The legs re-sync.

**Drawing** — a pale-yellow disc (`waypointFillColor`), amber when selected (`selectedColor`), with the name alongside if **Show waypoint names** is on.

## The point databases

Waypoints can snap to, and be searched from, three datasets — whichever the current chart uses:

| Source | Contents |
| --- | --- |
| **Nav waypoints** | Official VFR reporting points (172 on the CVFR set), each with Hebrew and English names |
| **Airfields** | Israeli airfields by ICAO code (`LLBG`, `LLHZ`, …), with elevation, clearance frequency, runways and plates |
| **VOR stations** | Ident, frequency and position, for radial/DME |

See [Nav-waypoints dataset](Nav-Waypoints-Dataset) and [Airfields dataset](Airfields-Dataset).

## Notes

Notes are free-standing map objects — text you place anywhere, independent of the route.

**Adding** — note mode from the Edit menu, then click where it should go.

**Shapes** — rectangle (the default) or oval.

**Editing** — select it and type; drag to move it. Fill colour and opacity come from the Display menu and the tuning keys.

**Deleting** — the inspector's delete action while the note is selected.

### Identification points

A special note anchored to a **leg** rather than to the map: **＋ Add identification point** in the leg inspector drops an oval that shows the time from the leg's start, and it moves with the leg. Because it is anchored, replacing the whole route drops these (their leg no longer exists) while your free-standing notes survive.

### Frequency-change callouts

Also stored as notes, so export/import and localStorage keep your chosen call sign, frequency and callout position — see [Frequency Changes](Frequency-Changes).

## See also

- [Route and Legs](Route-and-Legs) · [Inspector](Inspector) · [Frequency Changes](Frequency-Changes) · [Airport charts](Charts-Modal)
