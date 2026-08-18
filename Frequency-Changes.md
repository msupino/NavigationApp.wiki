🇮🇱 [עברית](Frequency-Changes-he)

# Frequency Changes

NavAid can mark reporting points where an ATC frequency change is expected and can attach an editable frequency callout to matching route waypoints.

## View-layer toggle

Use **View → Show/Add Freq Changes**.

- The layer is **on by default**.
- Published comm-change reporting points render with a red ring.
- Turning the layer off hides the rings and linked callouts without deleting route data.
- Turning it back on restores existing callouts and seeds missing callouts for matching route waypoints.

## Lightning callouts

When a route waypoint is snapped to, or within about 18 px of, a known comm-change point, NavAid creates a large black lightning-style callout:

- The pointed end sits outside the waypoint circle so the waypoint remains selectable independently.
- The far tail can be dragged around the waypoint to rotate the callout and move it nearer or farther.
- The call sign is drawn above the line and the frequency below it, aligned to the callout rotation.
- Deleting the route waypoint deletes its linked frequency callout.
- Deleting the frequency callout does **not** delete the route waypoint.
- Moving the waypoint away from the known comm-change location removes the linked callout.

These callouts are saved inside `navaid.route` as note entries tagged with `cc`, plus editable `freqName` and `freq` fields.

### When no callout is seeded

A callout marks a radio call you actually make, so two cases stay silent:

- **The frequency is already in effect** from an earlier point on the route — however many waypoints back that was. Crossing another point served by the same station calls for nothing on the radio. A callout you hand-edited counts as what is in effect, exactly as it reads on screen; suppressing one by hand hides the note, not the frequency, so later points still compare against it.
- **The [turning point](Route-and-Legs#turning-point)** — you leave on the frequency you arrived on. Add one by hand if you do have a call to make there.

## Inspector

Select a frequency callout to edit it in the inspector.

| Field | Meaning |
| --- | --- |
| **Waypoint** | The reporting point / route waypoint name. |
| **Call sign** | Dropdown of allowed call signs for that waypoint. |
| **Frequency** | Editable frequency. Choosing a call sign fills the default primary frequency, but you can override it. A **Default** row shows the catalog default whenever the current value differs, and a **↻** button resets the field back to that default. |

The frequency field is a validated numeric MHz input: it accepts 118.000 – 136.975 (3-digit MHz, up to 3 decimals) and flags anything out of range as invalid instead of saving it.

In Hebrew, call-sign choices use the Hebrew label from the catalog when available.

## A frequency NOTAM on an airfield

The airfield inspector shows a marker under Clearance/ATIS when an **active NOTAM for that
field mentions a frequency**:

```
Clearance   121.70  ↻
ATIS        None
⚠ Frequency NOTAM: C1574/26      ← opens that NOTAM
```

**It names the NOTAM, never a frequency.** The rows above keep showing what the AIP
publishes; nothing is read out of the NOTAM text and no value is substituted. Clicking it
opens only that field's frequency NOTAMs.

That split is deliberate. A NOTAM frequency is true *today*, not in general — writing one
into the dataset beside the published value would freeze a temporary claim into a file that
means "published truth". And a mis-parse would put a pilot on the wrong frequency, which is
worse than reading two lines of NOTAM text. So the app points; you read and decide.

## Frequency defaults table

The **📡 Freq table** button in the toolbar **Charts** section opens a standalone editor for your *local* frequency defaults — handy when a station's published frequency differs from the shipped catalog.

- A searchable table lists each call sign in use (plus airfield Clearance/ATIS and VOR rows) with its **Default** (catalog) value and an editable **Override** column.
- Type a new MHz value to override a call sign everywhere it is used on the map; overridden rows are highlighted and the override persists in `localStorage` under `navaid.commFreqOverrides`.
- Each row has a **↻** reset, and **Restore originals** clears every override at once (call-sign, airfield Clearance/ATIS, and VOR).
- Overrides are validated against the same 118 – 136.975 MHz range; invalid entries are marked and not saved.
- Because overrides are keyed by call sign (not by waypoint), changing one here updates every callout that uses that station.

## Data source

The CVFR data lives in `docs/data/cvfr-route-graph.json`; LSA and helicopter
layers use their matching prefixed graphs. Comm-change points used to sit in a
separate `*-comm-change.json`; they are carried on the graph's nodes now
(`commChange` plus `callSigns`) and projected back into the old shape at run
time, so what the app consumes is unchanged. The graph contains:

- A call-sign catalog with primary / secondary frequencies.
- A per-waypoint list of allowed call signs.
- 52 current comm-change points.

The repo also keeps human-readable summaries:

- [`known-frequencies.md`](https://github.com/msupino/NavigationApp/blob/dev/known-frequencies.md)
- [`known-freq-points.md`](https://github.com/msupino/NavigationApp/blob/dev/known-freq-points.md)

## Where the callout sits, and when it hides

The callout's label sits away from its waypoint at a fixed angle from the leg's track —
**-230°** by default (`commCalloutAngleDeg`, positive is left of track). That is behind and to the
left, clear of both kites: the old 90°-left position was exactly the quarter the cumulative-time
kite occupies, so the two covered each other. Drag a callout and it stays where you put it; the
angle only decides where an untouched one starts.

While the **waypoint** it points at is being dragged, the callout is hidden — its arrow otherwise
sweeps a heavy line across the very ground the point is being dragged towards. Dragging the label
itself keeps it drawn, because that is the thing being aimed. It returns the moment the drag ends.

## Tuning

Open the app with `?tune=1` to preview visual constants without saving them. The frequency-callout constants include the red ring size, lightning line width, lightning bend positions, lightning rotation, arrow/tail gap, text sizes, text gap, halo settings, and the callout angle above.
