🇮🇱 [עברית](Route-Check-he)

# Route check

Route check compares the route currently shown on the map with airspace, NOTAMs,
SIGMET/AIRMET, nearby aerodrome weather, and estimated cloud conditions along the route.
It is an advisory planning tool, not flight clearance or a complete compliance check.

## Before checking

Build or load a route, check the direction displayed on the map, and set the planned
leg altitudes, speeds and departure time. Open **Route check** from the toolbar.
The check uses visible legs and their planned flight window; it does not invent a return
flight. A hidden direction is excluded. Re-run the check after changing the plan.

## Reading the results

- The checked time window and five-source summary appear at the top.
- Each category with findings has a collapsed frame. Select its header to expand it.
- A successfully checked category with zero findings has no frame; its summary remains.
- Unavailable sources remain visible as missing data, not as a successful zero result.
- Expanded frame content scrolls separately, keeping that frame's header visible.
- **Weather reports** contains decoded and raw METAR/TAF reports, including reports that
  produce no warning. Raw reports remain left-to-right in the Hebrew interface.

“Nothing found” means no finding from the available data for that plan and time window.
It does not establish that the flight is safe, legal, or free of restrictions.

## Pilot documents

When your [pilot details](Flight-Plan#pilot-details) are filled in, a **pilot documents** group
joins the results, judged on the day of the checked window:

- a document that has expired by then is red, with its own **⛔ Pilot** banner (it stops the
  pilot, not a leg, so it is not counted as a blocked leg);
- one that expires within 30 days is a warning;
- a flight that lands after the destination's last landing (its published hours), when **Night**
  is not ticked in your ratings, is red too.

With nothing filled in, there is no group.

## Why does LLBG appear on an LLHZ–LLHA route?

Weather selection includes named route airfields **and stations within 15 NM of sampled
route points**. LLBG is close enough to the LLHZ end to be included. It is nearby weather
context, not an added waypoint or destination. Conditions at an aerodrome may differ from
those along your route.

## What counts as crossing an area

- A leg is **inside** an area only when it goes more than **0.2 NM** past its edge. A route
  that runs along a boundary (the coastal route beside Habonim, LLR20) is not flagged.
  The figure is the `routeCheckAirspaceEdgeNm` tunable; on a small area it is at most a quarter of
  the way in, so a leg through a circle a few hundred metres wide is still caught.
- A **danger area** (LLD) is a warning, not a stop. LLR31 is closed to balloon flights only and is
  not checked.
- The **CTR of the departure or destination field** is not a finding: that is where you
  are taking off or landing, and you will be talking to its tower. Another field's CTR on the
  way still is.

## Cloud information

The check considers METAR clouds and TAF periods overlapping the planned window. Forecast
periods have finite validity; temporary conditions can overlap prevailing conditions.
Aerodrome cloud bases are converted to AMSL using field elevation before comparison with
the relevant leg's planned altitude. FEW/SCT layer advisories are distinguished from
BKN/OVC ceiling warnings. Along-route cloud-base estimates are labelled as estimates.

These automated checks cannot establish actual horizontal cloud separation, continuous
ground visibility, or every local rule. Verify current official briefing information,
report issue/validity times, and actual conditions before flight.

## Related pages

- [Flight plan](Flight-Plan)
- [Extra layers and NOTAMs](Extra-Layers)
- [Offline limitations](Offline-and-PWA)

Documentation checked against production source `be691c2f` on 20 September 2026.
