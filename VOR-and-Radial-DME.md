🇮🇱 [עברית](VOR-and-Radial-DME-he)

# VOR and Radial/DME

NavAid includes Israeli VOR/DME stations as a reference overlay and can compute magnetic radial + DME from a selected reference VOR to any route point.

The data lives in `docs/data/vor.json`. Station identifiers, names and types come from the IAA eAIP radio-navigation list; frequencies and approximate antenna coordinates come from the OurAirports navaid dataset, with RAM filled from a NOTAM-level coordinate. Always verify current official eAIP data for operational use.

## Controls

In the **View** section:

| Control | What it does |
| --- | --- |
| **Show VOR stations** | Shows or hides the VOR/DME station markers on the map. |
| **VOR ref** (**VOR 1**) | Selects the reference VOR used for radial/DME readouts. This selector stays available even when station markers are hidden. |
| **VOR 2** | A second reference, as on an aircraft with two NAV receivers (e.g. VOR 1 on NAT, VOR 2 on ROP). Optional; blank leaves it off. |

The two controls are intentionally separate:

- **Show VOR stations** only controls map markers.
- **VOR ref** controls radial/DME calculations in readouts, inspectors and the Flight Plan.
- The selected reference VOR is highlighted on the map when VOR markers are visible.

You can also click a VOR station marker and choose **Use as VOR 1** or **Use as VOR 2** in the inspector.

- One station is one reference: tuning a station as VOR 2 that is already VOR 1 **swaps** the two, and the button says so before you press it (**Use as VOR 2 — swaps with ROP**); tuning a station into a slot another station holds says **— replaces NAT**.
- A tuned button reads **✓ VOR 1**; pressing it again clears that slot (its tooltip says so). On the desktop the four buttons sit two a row: **Direct to** and **Add to route**, then **VOR 1** and **VOR 2**.
- The station's **coverage ring** (its published range) is drawn for each reference — VOR 1 in blue, VOR 2 in purple — and appears or clears **on the press**, not when the inspector closes. Opening one station's inspector keeps the other reference's ring on the map.
- Where a VOR stands within a few hundred metres of a waypoint or a field (Rosh Pina: LLIB and ROP), tapping there offers a choice of the point or the station.

## Map Symbols

Each station is drawn with the chart symbol for its type, as on the ICAO/IAA charts, with a dot at the antenna:

| Type (from `vor.json`) | Symbol |
| --- | --- |
| **VOR** | Hexagon |
| **VOR/DME**, **DVOR/DME** | Hexagon inside a square |
| **DME** only (e.g. **LOT**) | Square |

A DME-only station gives distance but no radial, so the readouts show DME alone for it. The **VOR station** legend swatch is drawn by the same code as the map symbol.

## Map Readout

When a reference VOR is selected, the bottom-right readout area shows a separate VOR box, for example:

```text
NAT R-263° / 12.4 NM  ✓
ROP R-118° / 46.2 NM  ⚠
```

The first line is VOR 1; a second line, in VOR 2's purple, appears when VOR 2 is tuned. Each line ends in a status mark: **✓** when the point is within that station's published coverage, **⚠** (and the line dimmed) when it is beyond it — the radial is still computed, but it is not one a receiver could hold. Hover a line for the reason, e.g. *This point is 46.2 NM out — beyond the published 40 NM coverage.* A station that publishes no coverage gets no mark. The marks sit in one column and the box keeps one width, so it does not shift as the distance gains a digit.

This is separate from the coordinate readout so coordinates remain readable. The value follows the mouse position; when the mouse is not over the map, it follows the map centre.

It is the **current** VOR: the chosen reference while the point is within 200 NM of it (`vorReadoutMaxNm`), otherwise the nearest VOR within that range, otherwise nothing. A radial from Ben Gurion over Milan is a number no one can fly; the ident in the box says which station is speaking. On a phone the box sits **above** the coordinates.

## Radial/DME arrows at the waypoints

With a reference VOR set, every route waypoint gets an arrow drawn the way the CAAI chart standard shows it. Until you drag it, the arrow lies 230° clockwise from the direction of travel (the leg in, else the leg out; an identification point's own leg): behind you, on the left, the same side as a [frequency change](Frequency-Changes) callout. The gist's `vorFixDefaultHeadingDeg` sets that angle, and -1 lays it from the station instead. A waypoint with no VOR of its own shows, in its inspector, the station its arrow is drawn from. It stops a little short of the waypoint's circle. Along it, from the far end:

- the station's ident over its frequency, with a short bar between them (`NAT` over `112.40`);
- the radial, magnetic (`042`), on its own;
- the arrow itself, with `D-` and the distance in NM to one decimal, the same as the inspector's readout (`D-12.0`; `D-3.4` for R-254° / 3.4 NM), written above it.

Nothing is drawn past the station. The station and radial columns are the same width on every arrow, so the arrows line up.

Which station each waypoint uses:

- **Its own**, picked from the **VOR 1** dropdown in that waypoint's inspector. The station VOR 2 holds is greyed out there, and VOR 1's in VOR 2's dropdown: one station per receiver. The choice stays with the waypoint and is saved with the route. **— none —** removes that waypoint's arrow; choosing VOR 1's station again makes it follow VOR 1.
- Otherwise, a per-leg VOR on the leg arriving at it or leaving it.
- Otherwise, **VOR 1**.

Tap the arrow to select its waypoint (or identification point) and open its inspector, as a tap on a frequency callout does; while that point is selected its arrow is drawn in the selection colour. Drag the far end to move the arrow out of the way: the arrow under `D-` keeps its length, and the gaps between the station, the radial and the arrow grow evenly. The waypoint inspector's **Radial/DME arrow on the map** switch turns one waypoint's arrow off (saved with the route; dimmed while the Chart switch has them all off). Where you put it is saved with the route and moves with the waypoint. **Display → VOR text size** sets the size of the labels. A DME-only station shows the distance without a radial, and a waypoint on the station itself (closer than 0.5 NM) gets no arrow.

An **identification point** (the oval on a leg) gets the same arrow, from its spot on the leg, stopping short of the oval. Its inspector has **VOR 1** and **VOR 2** like a waypoint's: VOR 1 picks the point's own station for the arrow (otherwise its leg's station, then VOR 1), and the same **Radial/DME arrow on the map** switch turns its arrow off. All of it is saved with the route.

To turn the arrows off: **Chart → Radial/DME at waypoints** (on by default, synced with your other settings). Gist: `featureVorFixLines`, with the sizes under `vorFixLineLenPx`, `vorFixFontPx`, `vorFixLineWidthPx`, `vorFixArrowPx` and `vorFixTipGapPx` (the gap between the arrowhead and the circle, 6 px).

**Colour:** **Display → Radial/DME arrow color** colours the arrows and their labels (the route's ink by default; ↻ puts it back; synced). It is dimmed while the arrows are off. The printed chart (**Print**) draws the arrows too, in that colour, or black with **Optimized for a black-and-white printer** ticked.

With **Display → Turn labels with the kites** on, the arrow's labels read the way the leg's kite does, as the frequency callouts do: turn the printed chart to fly the leg and they read upright. Off, they read upright on the screen.

## Courses from a VOR

Tap a station and, in its inspector, type a course in **Add a course (°M)**, e.g. `042`. A line runs from the station out on that magnetic radial to its published range (the circle, e.g. 40 NM for NAT), labelled `NAT R-042`, and moves as you type. Each course gets its own **Course (°M)** row, where you can change it; add as many as you need, and **✕** removes one.

- Ramon (RAM) publishes no range in the AIP, so its courses are drawn to a default length, 40 NM, and the panel says so (*Range not published: drawn to 40 NM*). A DME-only station (LOT) gives no radial, so its field is dimmed and says why.
- The courses belong to the route: saved with it, restored, undone, and printed (black with **Optimized for a black-and-white printer**). **Clear map** and loading another route clear them.
- Gist: `vorCourseColor`, `vorCourseWidthPx`, `vorCourseFontPx`.

## Inspector Rows

Selecting a route waypoint, navigation waypoint or airfield shows a radial/DME row when a reference VOR is active:

```text
From NAT VOR    R-263° / 12.4 NM
```

The row does not require **Show VOR stations** to be enabled.

## Flight Plan

The Flight Plan modal has **VOR 1** and **VOR 2** selectors above the table. Once a VOR is selected:

- **Radial 1** and **DME 1** columns appear in the forward table, and **Radial 2** / **DME 2** beside them when VOR 2 is set.
- The values are calculated to the leg's **From** point, not the destination.
- The return-route table uses the start point of each return leg.
- Each Radial cell includes a small per-leg VOR dropdown (VOR 1 and VOR 2 each have their own). Leave it blank to use the global reference, or choose a different VOR for that leg — the choice **carries forward to the following legs**, the way a pilot keeps a station tuned until they retune.
- If no global VOR and no per-leg override are selected, the Radial/DME columns collapse.

CSV export includes the displayed radial/DME values. The print layout is compressed to fit the extra columns on an A4 landscape page.

On the printed chart, the flight-plan card (**Place flight plan on the map**) names the station to tune on a line above its table: **VOR**, its ident and its frequency, e.g. **VOR NAT 112.40 MHz** (an edited frequency wins), and the Radial header keeps its ident (**Radial NAT**). When legs use different VORs the line lists each one (**VOR NAT 112.40 MHz · BGN 113.50 MHz**) and each radial names its station (**BGN R-035**). With no VOR selected the line is not printed.

The card also warns where a station is out of range: a point farther than the VOR's published coverage (AIP ENR 4.1, the same figure as the range ring on the map) gets **!** in its DME cell, and the VOR line says whether **all** or **some** waypoints are beyond it, e.g. **VOR BGN 113.50 MHz (! some waypoints beyond its 40 NM range)**. Stations that publish no coverage (LOT, RAM) get no warning.

## Persistence

| Storage | Meaning |
| --- | --- |
| `navaid.showVorStations` | Whether VOR station markers are shown (`navaid.showVor` is the migrated legacy key). |
| `navaid.vorRef` | The selected global reference VOR ident. |
| `navaid.vorRef2` | The selected VOR 2 ident. |
| `state.legs[i].vorRef` / `state.legs[i].vorRef2` | Optional per-leg VOR 1 / VOR 2 override, saved inside `navaid.route`. |

## Notes

- Radials are magnetic and use NavAid's magnetic-variation convention.
- DME is great-circle distance in nautical miles.
- VOR marker styling can be previewed in the hidden tuning panel (`?tune=1`) under **VOR stations**.
