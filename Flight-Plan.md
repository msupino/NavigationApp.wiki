# Flight Plan

The Flight Plan modal turns your map route into a printable per-leg table.

Open it with the **📋 Flight plan** button (or "תכנית טיסה" in Hebrew).

![Flight Plan modal](img/04-flight-plan.jpg)

## Columns

| Column | Meaning | Editable? |
| --- | --- | --- |
| **#** | Leg index. | No |
| **From** | Source waypoint name. | Yes |
| **To** | Destination waypoint name. | Yes |
| **Hdg** | Magnetic heading (`°M`), derived from the leg geometry and the **Mag var** setting. | No |
| **Dist (NM)** | Leg great-circle distance in nautical miles. | No |
| **Speed (kt)** | True / indicated cruise speed for the leg. | Yes |
| **Alt (ft)** | Cruise altitude (MSL ft). | Yes |
| **Time** | Computed as `Dist / Speed`, formatted `MM:SS`. | No |

A **Total** row sums distance and time.

## Editing behaviour

- Edits commit on **blur** or **Tab** (i.e. `change`, not `input`), so you can type freely without losing focus.
- Editing **Altitude** propagates along the same cruise level until a different altitude already exists — the same behaviour as the inspector. So you don't have to retype your cruise on every leg.
- Editing a **From** / **To** name updates the waypoint name in the route too.
- Clearing the **Speed** field reverts to the leg's current speed (it does not become zero). Clearing the **Altitude** field will keep the previous value rather than silently becoming `0 ft` — bug to watch for in older versions, see [issue #76](https://github.com/msupino/NavigationApp/issues/76).

## Printing

- Click **Print** to invoke the OS print dialog. The modal switches to a clean print-only layout (no app chrome). Save as PDF or send to paper.
- Page size and orientation come from your printer dialog — NavAid does not force a paper size for the plan (only for the map PNG).

## Closing

- **Close** button.
- Currently `Esc` does **not** dismiss the modal — tracked in [issue #86](https://github.com/msupino/NavigationApp/issues/86).
- Avoid opening the modal twice — the modal can stack in current versions ([issue #78](https://github.com/msupino/NavigationApp/issues/78)).

## Tips

- Use the inspector for one-off edits, the Plan modal for bulk speed / altitude changes.
- Set the magnetic variation **before** writing the plan — heading values are recomputed when you change it.
- For long routes that span altitude changes, use **Highlight diff** in the toolbar so you can spot climb / descent legs at a glance on the map while you edit the plan.
