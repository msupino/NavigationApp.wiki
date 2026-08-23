🇮🇱 [עברית](Route-and-Legs-he)

# Route and legs

## Structure

A route is **waypoints** plus the **legs** between them. There is always exactly one fewer leg than waypoints — adding, inserting or deleting a waypoint re-syncs the legs automatically.

## Building

- **First click on an empty map** starts the route and arms add-mode, but only while the "click a point on the map to start a route" hint is up. Once you have learned the app, a plain click inspects instead of dropping a point.
- **Add mode** (Edit menu, or **A**) keeps adding on each click. The mode chip shows what is happening and stops it.
- **Search** — type space-separated codes (`LLHZ BAZRA DEROR`) and press Enter to build a whole route at once.
- **Templates** — Charts → Templates for a ready-made route.
- **Split a leg** — drag its midpoint, and the new waypoint inherits the leg's speed.

Extending a route continues at the speed already being flown, rather than resetting to the default.

### Following the published corridors

On the CVFR layer, adding a reporting point can extend the route **along the published corridor** from the previous point instead of drawing a straight line. The corridor's points are spliced in as ordinary waypoints — delete one and only that point goes, exactly like any other.

Toggled from the toolbar and persisted. It is inert off the CVFR layer, and between two points the graph does not know: a tap in open country still draws a direct line.

**Two kinds of segment are never chosen for you:**

| | |
| --- | --- |
| **Army airways** | not available to a civil flight at all |
| **ATC-approval corridors** | opened only by a real-time clearance |

Neither will be spliced in, even when it is the shortest way round — and neither can appear in a filed plan (see [Submit a flight plan](Submit-Flight-Plan)). They are not hidden: both stay on the map with their altitudes, and a point you place **yourself** is always kept, because corridor-filling only ever *adds* between the points you drew. Flying one is yours to arrange on frequency; it is only the app's own choice that is constrained.

Corridors the data marks as closed or time-gated are avoided when an open alternative exists, and used with a warning when none does — a hint never makes a published route unfileable.


## What NavAid computes per leg

| Value | How |
| --- | --- |
| **Distance** | Great-circle, in nautical miles |
| **True course** | Degrees from true north |
| **Magnetic course** | True course plus `magneticVariationDeg` (default `-5`, i.e. 5°E) |
| **ETE** | **distance ÷ speed** — nothing else |
| **Fuel** | ETE × gallons-per-hour (see [Fuel](Fuel-Calculator)) |

**Vertical speed never changes leg time.** Entering a climb rate shapes the profile picture only; climb time is carried as a separate allowance rather than smeared into a leg, so the map kites, the plan, the totals and the nav log cannot disagree. The forecast wind does not change it either — planning time is TAS-based.

A leg with **no altitude** is flown level for timing, and drawn dashed on the profile with a "no altitude set" caption so an assumed height never reads as a flown one.

## Editing

**In the inspector** — select a leg for speed, inbound/outbound altitude, and (with terrain + Show MSA) its safe altitude. See [Inspector](Inspector).

**In the Flight Plan** — the table is editable per leg: From/To names, speed, altitude. Available columns are `From, To, Hdg, Dist, Speed, Alt, Time, Fuel, Cumulative time, Cumulative fuel, Radial, DME, Freq`; the **Columns** menu chooses which are shown, and a phone shows a narrower default set.

> There is **no per-leg free-text note**. To annotate a leg, add a note to the map or an identification point anchored to the leg (see [Waypoints and Notes](Waypoints-and-Notes)).

## On the map

- A line between the waypoints, with an arrow for direction.
- **Leg kite** — heading / time / altitude, per leg.
- **Cumulative kite** — running time. Its tip points at the waypoint it counts to, and its default offset clears that waypoint's circle. A leg inside the departure field's CTR draws no cumulative kite: it is flown on the field's procedure, not the route's stopwatch.
- **Minute ticks** along the leg, from the planned speed.
- **Drift lines** and **distance badges** are toggles in View/Set.

## Turning point

On an out-and-back sortie both directions draw their own kites, and near the far
end they land on top of each other — readable on screen where you can zoom,
unusable on a printed map. **🧭 Route direction** (View/Set) draws one direction
at a time: both, outbound only, or return only. Only the kites and their
cumulative arrows are filtered; the route line, distance badges and drift lines
always stay, so the printed track is whole.

To do that the app has to know where the route turns for home.

- **It works it out** when a leg flies back down a track already flown — the
  first such leg *is* the turn, and everything from there on is the return.
- **You mark it** when nothing retraces. A loop repeats no leg, so the geometry
  has nothing to say: select the far waypoint and use **↻ Mark as turning
  point** in its inspector. One per route; marking another moves it, and
  pressing the marked one again clears it.

**The action is offered only on a route that comes home** — one whose first and
last waypoints are the same airfield. A route that lands somewhere else has no
return to separate from its outbound, so the button is dimmed and says so.
Clearing an existing mark stays available, so a route edited into a one-way trip
is not left holding one nothing can use.

With no turning point the picker is disabled and reads *Outbound only* — the
whole route is outbound, and nothing is hidden.

A turning point also changes three other things:

- **No automatic frequency change is seeded there.** The far point is often a
  real comm-change point, but you leave on the frequency you arrived on, so the
  callout would be a radio call you never make. Add one by hand if you do have
  a call to make.
- **The cumulative clock restarts** at the turn on the map. After the turn what
  matters is how long until you are back. The filed plan keeps running totals —
  a filing desk wants the whole sortie.
- **Reverse route and show-return-path are switched off.** The route already
  contains its return, so reversing renumbers the same sortie and mirroring it
  draws an imaginary second one.

It also names things: a loop saved as `LLHZ → LLHZ` tells you nothing, so the
turn goes into the suggested route name and into every exported filename —
`LLHZ-via-Tel-Yona`.

## See also

- [Waypoints and Notes](Waypoints-and-Notes) · [Flight Plan](Flight-Plan) · [Inspector](Inspector) · [The Map](The-Map)
