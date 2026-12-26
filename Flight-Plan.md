🇮🇱 [עברית](Flight-Plan-he)

# Flight Plan

The Flight Plan modal turns the map route into an editable per-leg table with distance, heading, time and fuel.

Open it with the **📋 Flight Plan** button in the **Charts** menu.

> **This table is zero-wind, deliberately.** Headings are the leg's own track and times come
> from the planned speed, so a printed plan never changes because a weather fetch landed. The
> wind triangle -- CAS, TAS, drift, compass heading -- is the
> [flight planning form](Planning-Form), a separate document.

![Flight Plan modal](img/03-flight-plan.jpg)

## Columns

| Column | Meaning | Editable? |
| --- | --- | --- |
| **#** | Leg index. | No |
| **From** | Source waypoint name. | Yes |
| **To** | Destination waypoint name. | Yes |
| **Hdg** | Magnetic heading (`°M`), derived from the leg geometry and the [magnetic variation](Features#display) in force (5°E over Israel). | No |
| **Dist (NM)** | Leg great-circle distance in nautical miles. | No |
| **Speed (kt)** | Cruise speed for the leg. | Yes |
| **Alt (ft)** | Cruise altitude (MSL ft). | Yes |
| **Time** | Computed as `Dist / Speed`, formatted `M:SS` for sub-hour legs and `H:MM:SS` once a leg goes over an hour. | No |
| **Fuel (gal)** | Leg fuel burn = `Time × GPH`. The first-leg cell adds the Taxi/T.O. allowance and is marked with `*` when the departure waypoint is a known airfield. | No |
| **Cum. time** | Running elapsed time from the beginning of the route. | No |
| **Cum. fuel** | Running fuel total. | No |
| **ETA** | Clock time over the leg's **To** point: the [departure time](#departure-time-eta-and-last-landing) plus the time of every leg so far — legs inside the departure CTR included (the *Cum. time* column starts at the boundary; a clock does not). `--` until a departure time is set. | No |
| **Radial** | Magnetic radial from the selected VOR to the leg's **From** point. Includes a per-leg VOR override dropdown. | Selector only |
| **DME** | DME from the selected VOR to the leg's **From** point, in nautical miles. | No |

A **Total** row sums distance, time and fuel; its ETA cell is the **arrival**.

## Fuel check

A **Fuel check** button in the tools row (beside **Columns**) — once an aircraft is set — carries the
verdict on its face: the fuel remaining, or, when the route is over the tanks, a red button with a
warning sign and the shortfall. Open it for the breakdown:

- **Trip** — the Total fuel above (leg burn plus the taxi/take-off allowance).
- **Reserve** — a VFR reserve held back, shown as gallons at the cruise burn. Its minutes are the
  aircraft's **Reserve (min)** figure (30 min by default — VFR day; set 45 for night); the label says which, e.g. *Reserve
  (45 min)*.
- **Alternate (gal)** — an optional figure you type for a diversion. It is kept with the filing
  profile (`navaid.fpl.altGal`, Drive-synced).
- **Total required** — Trip + Reserve + Alternate.
- **Remaining** — usable fuel minus the total required. It turns **red** when it goes negative.
- **Endurance** — how long the tanks last at the cruise burn (`usable ÷ Gal/h`), as `H:MM`.

When the total required is more than the usable fuel holds, the block shows a red **“Over tanks by
N gal”** warning — spelt out, not colour alone. Set the aircraft's **usable fuel** for the tank
comparison; without it, Remaining and Endurance read `—` and a note says so. The block is also
written into the **CSV** export, as label/value rows under the table.

## Pilot details

**Settings → Route → Pilot details** holds your own documents: pilot name, licence number, mobile number and
email for the reply (the same fields the flight plan files, so either place edits both), licence type, ratings (Night, Instrument, Multi-engine), and
the date each item stays valid until — licence, rating, medical (class 1 or 2) and English level
(ELP). Type each date as written on the document; NavAid never works a validity out for you, and a
blank date is never checked.

Your **home base** (any Israeli airfield) sets the default **From** in the [route-template](Features#route-templates)
chooser, where it is marked with a **★**. The pilot name takes **Latin letters only** and the
licence number **digits only** — the flight-plan message carries neither Hebrew nor a lettered licence.

When you open the app without a name or without a licence number, the **Pilot** button on the
map's edit column blinks a few times, and a blue callout beside it, **Add your pilot details**,
points at it with an arrow. On a first launch both wait until the tour is closed. Tap the callout
to open this window. It goes away on any other tap or after 5 seconds (gist: `pilotNudgeMs`, 0
turns it off).

A **Pilot** button sits beside **Fuel check**. It judges the documents against the plan's
**departure date** (today when none is set): **Pilot ✓** when all are valid, an amber **⚠ Pilot**
when one expires within 30 days, red when one has expired by then. Open it for the list and an
**Edit pilot details** button. With no dates filled in, it is not shown.

The same dates are also checked when the app opens (a notice once a day, tap it to update the
details), in the [Route check](Route-Check), when you [submit a plan](Submit-Flight-Plan#before-it-can-be-sent)
and when a recording starts. Nothing is ever blocked. The 30 days is the `pilotExpiryWarnDays`
tunable. The details sync through Google Drive with your other settings, when sync is on.

## Departure time, ETA and last landing

Beside **Columns** is the departure button — **ETD 10:00 ▾** (or **ETD --:--** when none is
set) — and, when it matters, the destination's **Last landing ~16:54**: the last landing its
published hours allow that day (Herzliya: 10 minutes before the end of evening twilight, or 19:30,
whichever is earlier). It is shown for an arrival **within an hour of sunset or later**
(`lastLandingSunsetWindowMin`); a midday arrival shows nothing. With no departure time set there
is no arrival to judge, so it gives the destination's last landing that day. **~** marks a time
worked out from the sun, good to a couple of minutes. A field outside its hours at the arrival is
the red finding instead, and an H24 field or one with no published hours shows none. NavAid no
longer shows last light.

- **ETD** opens the departure: a date and a time in **quarter hours** (hour and 00 / 15 / 30 /
  45), with the other clock beside it. It is the **same departure the
  [filing dialog](Submit-Flight-Plan) uses**: set it here and the dialog starts from it (when it is
  still ahead of the filing lead); change it there and the plan follows. A departure left from an
  earlier day becomes **today's** when the app starts, same clock time, so an old date the button
  does not show is never filed (a date you pick while working stays as picked). The date picker
  starts at **today**: earlier days are not offered, and an earlier date typed in becomes today.
  The filing dialog's date does the same.
- **Times in UTC** switches every clock — the departure you type, the ETAs, the last landing — to UTC
  (`07:00Z`). The departure is stored in local time either way.

Two findings, kept apart:

| Mark | Meaning |
| --- | --- |
| ⚠ red | A field is **outside its published operating hours** — the departure field at the ETD, or the destination at the arrival. Same AIP hours as the [inspector's Hours section](Inspector) (15 fields; e.g. Herzliya closes to fixed wing 14:00–16:00 and at the earlier of twilight − 10 min or 19:30). |
| ☾ amber | The arrival is **within 15 minutes of the destination's last landing** (`lastLandingMarginMin`): *Arrival close to the last landing at LLHA (22:00)*. After it the field is closed — the red finding. |
| ⚠ amber | A route airfield's **cloud ceiling may be below (or marginal for) CVFR minima** at the time it is reached — the departure at the ETD, the destination at the arrival. An estimate at the fields with no METAR (and it says so), reported at the five that publish one. Weather only, kept apart from the red hours finding. See [airfield ceiling](Extra-Layers#airfield-ceiling). |

Times use the **planned speeds**, like the rest of the plan — the forecast wind is not
in it (it is in the inspector and the in-flight alerts). On a phone the ETA column starts
hidden (the **Columns** menu brings it back) and the arrival is added to the summary line
above the table. The return-route table has no ETAs: it is a separate flight.

## Aircraft inputs

Above the table, the **Aircraft** row:

The same aircraft is also in **Settings → Route → Aircraft**, which needs no route: there you can
add, pick and change your aircraft (call sign, type, every figure, Gal/h and Taxi) before there is a
plan. It is one aircraft, so a change in either place shows in the other.

- **The aircraft** — keyed by its **call sign**: the code the [flight plan form](Submit-Flight-Plan)
  files after `4X-` (e.g. `CRW`), listed as `4X-CRW (C172)`. The same call sign twice is the same
  aircraft. Until you give it one it is **No call sign (C172)** — C172 by default.
- **New aircraft…** asks for a call sign and starts from the figures in use; typing a call sign in
  **Figures** does the same for the unnamed aircraft, and on one that has a call sign renames it.
- **Figures** (*Custom figures*) — a popover over the plan, like **Columns** and the departure time,
  so opening it never makes the plan taller (the plan keeps the size it opened at; nothing in it
  moves as you type):
  - **call sign** and **type** — the type is selected for the aircraft: a listed type (C152, C172,
    PA28, DA40, SR22, AT3, C42, EV97, ULAC) fills its typical manual figures, **Other…** takes any
    ICAO code;
  - usable fuel, **reserve (min)** (the VFR reserve the fuel check holds back), climb speed, **climb rate** (the rate the vertical profile and the map's **TOC**
    are drawn with; it does not change leg times or fuel, and a line under it says so), **descent rate**;
  - **Restore C172 figures**, and **Delete** (asked in the app; the aircraft goes back to having no
    call sign, with its type).

  Every figure changed while an aircraft is in use is saved into it. Its ✕, Escape (the popover,
  not the plan) or a tap outside closes it.
- **Gal/h** and **Taxi + T/O (gal)** — the aircraft's fuel figures. Taxi is added only when the
  origin waypoint is an airfield in `airfields.json` (by name or within ~100 m). A figure changed
  from the type's carries a dot, and its tooltip gives the type's value.
- **VOR**, on its own line under the Aircraft row (it is the route's, not the aircraft's) — optional reference VOR for Radial/DME columns. It syncs with the toolbar's **VOR ref** selector and persists to `navaid.vorRef`.

The descent rate is what the [nav log](Print-and-Export) plans the descent with, unless a rate is
set in the nav log itself (500 fpm for every listed type).

Stored as `navaid.aircraft` (the aircraft in use) and `navaid.aircraftProfiles` (your own aircraft);
both sync with Drive when **Sync settings too** is on.

**The aircraft register.** Under the call sign NavAid shows what the Israeli civil aircraft register says it is: maker, model, year and maximum weight (*CESSNA 172P · 1981 · 1,157 kg*). A new aircraft also gets its type from there when the model leaves no doubt; you can change it. The live-traffic panel shows the same line. The data is from data.gov.il (August 2025); it changes no fuel or speed figure.

## Radial / DME

When a global VOR reference or a per-leg VOR override is selected, the table shows **Radial** and **DME** columns.

- Values are calculated to the leg's **From** point.
- The small dropdown inside each Radial cell overrides the global reference for that leg only.
- Blank per-leg dropdown = use the global VOR ref.
- With no global or per-leg VOR, the Radial/DME columns collapse.

## Return route

Tick **Show return path** in the **Edit** menu to add a second table for the reverse leg, with its own per-leg outbound altitude / speed and totals. **Off by default** — the feature ships disabled; set `featureShowReturn` in the tuning gist to restore it.

The return table also shows Radial/DME when a VOR is active, calculated to the start point of each return leg.

## Editing behaviour

- Edits commit on **blur** or **Tab** (`change` event, not `input`), so you can type freely without losing focus.
- Editing **Altitude** propagates along the same cruise level until a different altitude already exists — same behaviour as the leg inspector.
- Editing a **From** / **To** name updates the waypoint name in the route.
- Clearing **Speed** reverts to the leg's current speed (does not become zero). Clearing **Altitude** keeps the previous value.

## Drag and persistence

- **Resize** it by its bottom-right corner (desktop; on a phone the plan is the whole screen).
  The size you give it is kept for next time, clamped to the window, and changing inputs does
  not resize it. **Double-click** the corner to fit it back to the plan.
- Drag the modal by its title bar. Position persists per language, to `navaid.fpPos.en` or `navaid.fpPos.he` — the RTL layout mirrors the LTR one, so a spot dragged in one language would be wrong in the other. The bare `navaid.fpPos` is only read once, to adopt a position stored before the split.
- The modal stays open across a language switch (`sessionStorage['navaid.fpOpen']`).
- Adding / removing a waypoint while the modal is open rebuilds the table in place — no need to reopen.

## Printing

- Click **Print** to invoke the OS print dialog. The modal switches to a clean print-only layout (no app chrome). Save as PDF or send to paper.
- The flight-plan print view targets A4 landscape with compact columns so the Radial/DME table fits the page. You can still choose another paper size in the printer dialog.
- Only the plan prints — never the app around it (the phone's top strip, the Comm fail button, the tab bar), on a phone or a desktop. The last-landing and opening-hours lines print with it.
- **Nav log (PDF)** goes straight to the print dialog too; it no longer opens a tab of its own.

## Closing

- **✕** icon in the modal corner.
- **Esc** dismisses the Flight Plan modal (and any other open modal).

## Tips

- Use the leg inspector for one-off edits, the Plan modal for bulk speed / altitude changes.
- The **Fuel check** button in the plan's tools row weighs Trip + Reserve + any Alternate against your aircraft's usable fuel; it turns red with the shortfall when the route exceeds what the tanks hold, and opens a breakdown. Set **usable fuel** and **Reserve (min)** on the aircraft for it to check. See [Fuel Calculator](Fuel-Calculator).
- For long routes that span altitude changes, use **Highlight diff** in the **Chart** menu so you can spot climb / descent legs at a glance on the map while you edit the plan.

## Filing it

To file this plan with AIS, press **✈ Submit flight plan** in the panel — see [Submit a flight plan](Submit-Flight-Plan).
