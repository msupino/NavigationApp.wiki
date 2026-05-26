🇮🇱 [עברית](Flight-Plan-he)

# Flight Plan

The Flight Plan modal turns the map route into an editable per-leg table with distance, heading, time and fuel.

Open it with the **📋 Flight Plan** button in the Charts section of the toolbar.

![Flight Plan modal](img/03-flight-plan.jpg)

## Columns

| Column | Meaning | Editable? |
| --- | --- | --- |
| **#** | Leg index. | No |
| **From** | Source waypoint name. | Yes |
| **To** | Destination waypoint name. | Yes |
| **Hdg** | Magnetic heading (`°M`), derived from the leg geometry and the locked 5°E magnetic variation. | No |
| **Dist (NM)** | Leg great-circle distance in nautical miles. | No |
| **Speed (kt)** | Cruise speed for the leg. | Yes |
| **Alt (ft)** | Cruise altitude (MSL ft). | Yes |
| **Time** | Computed as `Dist / Speed`, formatted `M:SS` for sub-hour legs and `H:MM:SS` once a leg goes over an hour. | No |
| **Fuel (gal)** | Leg fuel burn = `Time × GPH`. The first-leg cell adds the Taxi/T.O. allowance and is marked with `*` when the departure waypoint is a known airfield. | No |

A **Total** row sums distance, time and fuel.

## Aircraft inputs

Above the table:

- **Gallons per Hour** — defaults to `8`; persisted to `localStorage['navaid.aircraft']`.
- **Taxi/T.O. (gal)** — startup + taxi + takeoff allowance; defaults to `1.1`. Only added to the total when the origin waypoint matches an entry in `airfields.json` (by name OR by coordinates within ~100 m).

## Return route

Tick **Show return route** in the View section to add a second table for the reverse leg, with its own per-leg outbound altitude / speed and totals.

## Editing behaviour

- Edits commit on **blur** or **Tab** (`change` event, not `input`), so you can type freely without losing focus.
- Editing **Altitude** propagates along the same cruise level until a different altitude already exists — same behaviour as the leg inspector.
- Editing a **From** / **To** name updates the waypoint name in the route.
- Clearing **Speed** reverts to the leg's current speed (does not become zero). Clearing **Altitude** keeps the previous value.

## Drag and persistence

- Drag the modal by its title bar. Position persists to `navaid.fpPos`.
- The modal stays open across a language switch (`sessionStorage['navaid.fpOpen']`).
- Adding / removing a waypoint while the modal is open rebuilds the table in place — no need to reopen.

## Printing

- Click **Print** to invoke the OS print dialog. The modal switches to a clean print-only layout (no app chrome). Save as PDF or send to paper.
- Page size and orientation come from your printer dialog — NavAid does not force paper size for the plan (only for the map PNG via the toolbar A3 / A4 buttons).

## Closing

- **Close** button.
- **Esc** dismisses the Flight Plan modal (and any other open modal).

## Tips

- Use the leg inspector for one-off edits, the Plan modal for bulk speed / altitude changes.
- The Fuel column flags routes that exceed your tank when paired with the `Highlight diff` toggle.
- For long routes that span altitude changes, use **Highlight diff** in the toolbar so you can spot climb / descent legs at a glance on the map while you edit the plan.
