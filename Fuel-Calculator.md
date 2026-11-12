🇮🇱 [עברית](Fuel-Calculator-he)

# Fuel

NavAid's fuel figures are part of the **Flight Plan** — there is no separate fuel calculator window.

## What you set

Choose the aircraft in the **Aircraft** row at the top of **📋 Flight plan**: the aircraft (by its call sign)
and the type selected for it (C172 by default) — see [Flight Plan](Flight-Plan#aircraft-inputs). It fills
the two figures below, the usable fuel the flight plan form uses for endurance, and the climb and
descent figures. Leg speed is not part of the aircraft; it keeps its own setting.

The two fuel figures sit in that row as **Gal/h** and **Taxi + T/O (gal)**:

| Field | Meaning |
| --- | --- |
| **Gallons per hour** | Cruise burn. From the aircraft type (C172: 8). |
| **Taxi and Takeoff (gal)** | A flat allowance added once, and only when the leg actually starts at an airfield. From the aircraft type (C172: 1.1). |

Both persist per device under `navaid.aircraft` (`{ gph, taxiGal }`) and sync across your devices if Drive settings sync is on — see [Settings and Persistence](Settings-and-Persistence).

## What NavAid computes

- **Per leg** — `leg time × gph`, shown in the Flight Plan's **Fuel** column.
- **Route total** — the sum of the legs, plus the taxi allowance when the route departs an airfield. This is the `gal` figure in the map's route summary and the plan's total row.
- **Return route** — when **Show return** is on (off by default, see [Toolbar](Toolbar)), the return direction gets its own taxi allowance if it ends at an airfield.

Leg time is distance ÷ speed, so fuel follows the same rule: **vertical speed never changes it** (see [Route and Legs](Route-and-Legs)). Entering a climb rate changes the profile picture, not the burn.

## What NavAid does *not* do

Be clear about this before you plan on it:

- **The burn, not the check.** This calculator shows fuel burn only. The go/no-go check — Trip + Reserve + Alternate against your usable fuel, with an over-tank warning — lives in the nav log's [Fuel check](Flight-Plan#fuel-check); set usable fuel and **Reserve (min)** on the aircraft to drive it.
- **No aircraft presets** (C172 / PA28 / SR22 etc.) — you enter the burn figure for the aircraft you are flying.
- **No fuel-type distinction** (AvGas / Jet-A1) — the number is gallons, whatever you burn.
- **No taxi-in, run-up, or diversion allowance** beyond the single taxi/takeoff figure.

## Tips

- Enter the burn from your own aircraft's POH at the power setting you actually plan to use, not the book optimum.
- Fill in per-leg **Speed** honestly — a speed that is 10 kt optimistic makes the fuel figure optimistic by the same proportion.
- Set **Reserve (min)** and an **Alternate** on the aircraft so the plan's [Fuel check](Flight-Plan#fuel-check) adds them for you, rather than adding them in your head.

## See also

- [Flight Plan](Flight-Plan) — the window these fields live in
- [Route and Legs](Route-and-Legs) — how leg time is computed
- [Tuning Panel](Tuning-Panel) — `defaultGph`, `defaultTaxiGal`
