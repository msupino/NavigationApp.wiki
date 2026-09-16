🇮🇱 [עברית](Planning-Form-he)

# Flight planning form

The wind-triangle sheet: calibrated airspeed in, compass heading out, one row per segment. It is
the document an Israeli CVFR written exercise asks for, and the one a pilot works a real departure
out on.

Open it with **📐 Flight planning form** in the **Charts** menu.

![The flight planning form](img/15-planning-form.jpg)

## It is not the flight plan

They are different documents and both are kept.

| | [Flight plan](Flight-Plan) | Flight planning form |
| --- | --- | --- |
| What it is | the route as flown: magnetic heading, distance, time, fuel | the arithmetic between an indicated airspeed and a compass heading |
| Wind | **none, deliberately** — a printed plan must not change because a weather fetch landed | the whole point of it |
| Where it is used | in the air | at the desk, before the flight |

That zero-wind rule is why this exists at all rather than as twelve more columns on the plan.

## The 23 columns

`LEG · From · To · CAS · PA · Temp · TAS · W kt · W dir · TT · Drift · TH · Var · MH · Dev · CH ·
GS · Dist · Time · Cum time · FF · Fuel · Cum fuel`

In that order, with those Hebrew names, because that is the order and the wording of the sheet
the exercise hands out. Climb rows are tinted green, descent rows amber, so the three kinds of
segment read apart at a glance.

## The arithmetic, and why each rule is the rule

Every one of these reproduces a published answer sheet. Where an obvious alternative exists, it
is named here because it does **not**.

**True airspeed** is `CAS ÷ √σ`, where σ is the density ratio at the segment's density altitude:

```
ISA temp at PA   = 15 − 1.98 °C per 1000 ft
density altitude = PA + 120 × (OAT − ISA temp)
σ                = (1 − 6.8756e−6 × DA) ^ 4.2561
```

**Where each segment reads its air.** The climb takes two thirds of the height *gained*, above
the field it left; the descent takes half the height *lost*, above the field it is landing at.
Both fractions are fields in the form, in percent, and both start at the exercise's figures.

**The met table and the compass card are read at their nearest entry, never interpolated.** This
is not an approximation: the reference sheet's MH 050 takes the 060 entry's deviation and prints
049, where interpolating between 030 and 060 gives 048. Ties go to the lower row, so the choice
is deterministic.

**Drift is the side the wind pushes you**, which is the opposite sign to the wind-correction angle
the app computes — and it is derived from the two columns beside it, so the sheet adds up: track −
drift = true heading. Deviation is written the way variation is (`2E`, not `+2`) because east
subtracts in both and a pilot applies them the same way.

**One top of climb.** The climb off the departure field is the only ramp: it is the one place the
aeroplane demonstrably leaves a known elevation. A later leg planned higher or lower is flown *at*
its own level and gets no ramp of its own, because you have said what each leg is flown at, not
where inside it the level changes — and a sheet that guesses prints a TOC at every waypoint. The
descent onto the destination is the ramp at the other end.

**Climb and descent are bounded by time**, not distance: a rate and a height. Their distance is
whatever ground speed they make, which is why a climb can outlast the first leg and carry on down
the next leg's track.

## What it says when it cannot work something out

A sheet that is merely *short* still adds up, and says nothing about why. So:

- a crosswind stronger than the airspeed prints **no solution** in the ground-speed cell;
- a climb with no rate of climb prints **no rate**;
- a descent that does not fit in the route marks its last row, because the aeroplane arrives above
  the field;

and a note under the sheet says which of these happened, in the colour the app warns in.

## The met table

Typed, because an exercise hands you one. Sorted by altitude, however it arrives.

**Fetch forecast** fills it from the same Open-Meteo pressure-level data the wind overlay and the
density-altitude panel use — at the middle of the route, at the hour the shared look-ahead clock
is pointing at, for exactly the altitudes the sheet reads its air at (every row's pressure
altitude, bracketed by one level above and below so the nearest-row lookup always has a
neighbour). Planning is done for a departure that has not happened yet, which is why the slider
and not "now" decides.

It fills the **table**, never the arithmetic directly: what was fetched is then visible, editable
and saved, and each temperature and wind cell says in its tooltip where it came from — the typed
table, the route wind, or the standard atmosphere. A forecast a pilot cannot see or correct is not
planning data. A fetch that fails leaves the table exactly as it was.

## The compass card

Twelve marks at the 30° headings a card is swung on, laid out two pairs of columns wide as it is
printed. Only the "steer" column is typed. Deviation starts at zero everywhere: a made-up card
looks exactly like data.

## What the form fills in for you

| Field | Where it comes from |
| --- | --- |
| Departure / destination elevation | the airfield dataset, when the endpoint is a field we know |
| Cruise altitude | the route's own legs — there is no field for it, because two places to set one altitude is two numbers to disagree |
| Variation | the app's own `magneticVariationDeg`, negated: the app signs it `magnetic = true + variation`, so its −5 is 5E on a sheet |
| Cruise burn | the aircraft profile |

A typed value is a decision and outlives the route. The **↺** beside a field hands it back to
what the app knows; it is always there, dimmed while there is nothing to undo, and emptying the
box does the same thing.

## Try it: the Herzliya → Rosh Pina exercise

[**Download the exercise**](https://raw.githubusercontent.com/wiki/msupino/NavigationApp/files/navaid-exercise-herzliya-rosh-pina.json) — the route (5 points, legs at 6,000 ft), the met table, the
compass card, 4°E variation, and the climb and descent figures the sheet states. Open it with
**Import/Export → Open**: the route lands on the map with its altitudes, and the form fills in.

It is the sheet the arithmetic here was checked against, so what comes out should match the
published answers cell for cell — 74.2 / 98.3 / 105.2 KCAS→TAS, pressure altitudes 4033 and 3450,
TOC inside the first leg, 14.4 gallons at the bottom.

## Exercises as files

An exercise is a file: a route, a met table, a compass card and a set of assumptions. It opens
through the app's **own Open**, in Import/Export — one door, one place to look. A document
carrying a `navlog` block is recognised there, and if it also validates as a route the route takes
the ordinary route path first, so the plan lands complete with its legs and planned altitudes.

**Save exercise** writes the same shape back.

It is somebody else's JSON, so it is read as such: coordinates must be coordinates, the met table
is capped at 60 levels and the card at 72 entries, names are clipped, and a file with neither a
route nor a single assumption in it is refused with a toast rather than half-loaded. Replacing a
drawn route is asked first — and saying no still lands the met table and the card.

## The window

Dragged by its title bar and remembered where you put it (`navaid.navlogPos`), resizable by its
corner, and it comes back after a reload or a language switch like every other chart window.
Opening the flight plan closes it: one chart on screen.

## Tunables

| Key | Default | What it does |
|---|---|---|
| `featureNavLog` | `true` | Offer the form at all. The gist can withdraw it |
| `magneticVariationDeg` | `-5` | The variation the form starts from |

## For maintainers

The arithmetic is in `docs/app/core.js` — `navLogRows()` and the pure functions around it
(`tasFromCas`, `navLogSegmentAltFt`, `navLogMetRow`, `navLogDeviation`, `navLogHeadings`), with no
DOM and no storage. The window is `docs/app/navlog.js`. `navaid.navlog` holds only what was typed:
everything else is re-derived, which is what lets an untouched elevation follow the route.

`tests/navlog-golden.spec.js` reproduces a published exercise cell by cell from
`tests/fixtures/navlog-herzliya-rosh-pina.json`; `navlog-rules.spec.js` covers each rule and the
cases a real route does not reach; `navlog-view.spec.js` drives the window.
