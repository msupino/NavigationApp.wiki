🇮🇱 [עברית](Submit-Flight-Plan-he)

# Submit a flight plan (FPL)

NavAid builds the **ICAO flight-plan message** for the route you drew and hands it to your own mail app to file with מודיעין טיס (AIS).

Open the **Flight plan** panel, then press **✈ Submit flight plan**.

> NavAid does not send anything itself. It has no server, and filing a plan carries *your* name and licence — you send it, and the approval comes back to you. Everything below is a planning aid: verify against the AIP, the published NOTAMs and a proper weather brief before flight.

## What comes from the route

You do not retype the route. These fields are read from the plan you just looked at:

| FPL field | Taken from |
| --- | --- |
| Departure aerodrome + EOBT | first waypoint, and the departure time you enter |
| Route (field 15) | the waypoints between the two end fields, by reporting-point code |
| Cruise speed | the first leg's speed, as `N0090` |
| Destination + total time (EET) | last waypoint, and the route total |
| Date of flight (DOF) | the same instant as the departure time |

**Speed and total time are shown, not editable.** They belong to the route — editing them here would file a plan that disagrees with your map. Change the legs instead.

The **departure time is entered in local time** and the message carries UTC; the dialog shows the UTC value it will file (`1740Z`) next to the field. An evening departure whose UTC time falls on the previous day gets the correct DOF automatically.

The **total time is filed rounded up to the next 5 minutes** — nobody files `00:33`, and rounding up never understates how long the plan is held open.

## What you fill in once

Aircraft and pilot details persist on the device (and sync through Google Drive if you use it), so this is a once-per-device chore:

- **Call sign** — three letters is enough; `4X-` is printed beside the field, not typed.
- **Aircraft type** — ICAO designator (`C172`, `PA28`, `ULAC`…). Common ones are offered.
- **Fuel endurance** — in hours (default 5).
- **Persons on board** — as "pilot + n".
- **Pilot in command, licence number, mobile** — in **Latin letters**. The message is an ASCII telex; Hebrew would arrive as mojibake.

Under **Advanced**: wake category, equipment and transponder codes (`L`, `S`, `C` suit most light aircraft), the flight type, and the filing address.

## Where it is filed

The address comes from the AIP, pre-filled — not a suggestion:

| Flight type | Address (AIP א'-11 §3.ב) |
| --- | --- |
| Along published routes (טיסה בנתיבים) | `ais@iaa.gov.il` — or by telephone |
| Cross-country (טיסת מרחב) | `fpl@iaa.gov.il`, email only |

You can type a different address; it is remembered. The published address itself is deliberately not stored as your preference, so if the AIP changes, NavAid follows it.

**Cross-country plans cannot be submitted from NavAid.** The AIP wants those on its own tabular form (נספח ב': registration, IAS, fuel time, every route point with WGS-84 coordinates, signatures), which NavAid does not produce. Choose that flight type and the message is still shown to copy as a reference, but the submit button is withheld rather than mailing the wrong thing to the FPL desk.

## Timing rules it checks

Warnings, never blocks — you may be phoning it in, or filing for tomorrow:

- **Not later than 60 minutes** before departure (§3.ד.1א).
- **Not too early**: a departure at or before 17:00 may be filed from **18:00 the day before**; a later departure must be filed **on the day of the flight** (§3.ד.1ב).
- The plan is valid from **30 minutes before** the filed time until **60 minutes after** for a domestic VFR flight (§5). Miss that window and you file again.
- You must receive the approval back from AIS (§4).

## Both ends should be airfields

A plan is normally filed field to field. If an end of your route is not a known airfield, NavAid warns you and files it as `ZZZZ` with the point named in field 18 (`DEP/` or `DEST/`) — ICAO's own answer — but says plainly that **it will probably be declined**.

## Before it can be sent

Two boxes must be ticked, the same two the official filing page asks for:

- I checked this plan against the AIP and the published NOTAMs
- I checked the weather forecast

Press submit with one outstanding and it says so and marks the box.

## If nothing opens

`mailto:` fails silently on a device with no mail app set up — no error, nothing to detect. After you press submit, the dialog shows the address to use; press **Copy** and send the plan yourself.

## Worked example

```
(FPL-4XHLH-VG
-C172/L-S/C
-LLHZ1740
-N0090VFR APOLN ARENA
-LLES0020
-DOF/260803 RMK/PIC ISRAEL ISRAELI LICENSE 1234 CELL 0541234567
-E/0500 P/002)
```

The shape follows the AIP's own sample (א'-11 נספח א') exactly, including `N0090VFR` with no separator and the closing paren tight against `P/nnn`. The mail **subject** (`FPL 4XHLH LLHZ-LLES 260803`) is NavAid's own convention — the AIP does not prescribe one.

## See also

- [Flight Plan](Flight-Plan) — the per-leg table this is filed from
- [Route and Legs](Route-and-Legs)
- [Settings and Persistence](Settings-and-Persistence) — where `navaid.fpl.*` lives
