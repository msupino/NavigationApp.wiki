🇮🇱 [עברית](The-Map-he)

# The map

The map is the whole app: you build, edit and read the route directly on the chart.

## Interaction

| Action | Result |
| --- | --- |
| **Drag** | Pan |
| **Scroll / pinch** | Zoom |
| **Click** | Select a waypoint, leg, note or overlay item — or start a route on a first run |
| **Drag a waypoint** | Move it; the legs follow |
| **Drag a leg's midpoint** | Split the leg |
| **Drag a label or kite** | Reposition it; **↻ Reset marker position** in the inspector undoes it |
| **Bearing dial** | Rotate the map — see [Bearing dial](Bearing-Dial) |

Multi-touch is guarded: a two-finger gesture will not be mistaken for a tap.

## Base layers

CVFR (default), Navigation, Low Alt, Helicopters, Satellite and OpenStreetMap — see [Map Layers](Map-Layers) for sources, native zoom and export quality. The aviation charts cover Israel; Satellite and OSM are worldwide.

Switching the base chart also swaps the **data** behind the overlays (nav waypoints, frequency changes, leg altitudes) to that chart's set. On Satellite / OSM / Navigation you can choose which set to use with **Nav waypoints from**.

## Overlays

Toggled in **View/Set**: nav waypoints, airfields, VOR stations, waypoint names, cumulative time, drift lines, frequency changes, leg distance, highlight speed/altitude changes, keep kites inside the leg, MSA, mandatory reporting points, snap-to-nearest. Weather and NOTAMs live in **Extra layers**.

## How the route is drawn

- **Solid line** between waypoints, with direction arrows.
- **Waypoint discs** in pale yellow (`waypointFillColor`), the selected one highlighted in amber (`selectedColor`).
- **Dashed line** for the return path, when shown.
- **Kites** for heading/time/altitude and cumulative time.

Colours, sizes and opacities are adjustable — the **Display** menu for the common ones, the [Tuning Panel](Tuning-Panel) for the rest.

## Around the edges

- **Route summary** — legs, distance, ETE and fuel, in the legend card.
- **Legend** — what the symbols mean; drag it anywhere.
- **Coordinate readout** and **zoom readout**, bottom right.
- **Zulu clock**, top right.
- **Search panel** — a permanent panel on a desktop (left in English, right in Hebrew), a summoned overlay on a phone.

Every one of those panels is draggable, and each remembers its place **per language**, because the RTL and LTR layouts mirror.

## See also

- [Map Layers](Map-Layers) · [Bearing dial](Bearing-Dial) · [Route and Legs](Route-and-Legs) · [Extra Layers](Extra-Layers)
