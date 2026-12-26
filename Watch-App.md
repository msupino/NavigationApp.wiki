🇮🇱 [עברית](Watch-App-he)

# Watch App

NavAid has a watch app for **Wear OS** (for example a Pixel Watch, installed from Google Play) and
for **Apple Watch** (it comes with the iPhone app). The phone does the navigation; the watch shows
it on your wrist -- and while the phone sends no position (in a pocket, screen off, NavAid in the
background), the watch navigates on its own GPS from the route the phone sent (below).

The pages, swiped sideways: **the map** first, then the card, the course needle, radio / weather /
times, and Divert.

The app opens on NavAid's logo with a small plane circling it, for about a second (on Wear OS until
the phone's data has loaded, at most 2.5 seconds), then fades to the map.

## What the phone sends

- **The route** is sent as soon as it is made, changed or deleted, when the app starts and when the
  chart on the map changes, whether or not Location is on. An empty route clears the watch.
- **The live position**, the next waypoint and the times go while a position shows: Location, a
  recording or the simulator.
- **The chart** picked on the phone, and the look of the route (below).

## The card

The watch always opens on the map, whether or not the phone is sending; swipe to the card. The card: an arrow to the next waypoint relative to your track, its name and n of m, the
distance and bearing, the time to go (it counts down by itself) and the ETA (Z), GS and altitude
against the plan, and the destination. Data more than 20 s old is dimmed with its age; after 60 s
the watch goes over to its own GPS: **Getting position…** while it looks, then the figures again, or
**No route** on the ground with nothing to fly. **No data from phone** is shown only when NavAid may not use
the watch's location. Off the route, it says so. English and Hebrew.

## The map

Swipe from the card to the map: the chart under the route, the aircraft, and the next waypoint
ringed. Top: track and leg timer. Bottom: the next waypoint (tap it for the card).

- **Track-up or north-up** (button top left). In north-up the aircraft turns to its track.
- **Range** (button centre right): Auto → 5 → 10 → 20 NM → Auto. The crown zooms too, and a
  **double tap** zooms in one step (half the range). Zoom out with the crown or the range button.
- **Charts**: as on the phone, CVFR, Navigation, Low Alt, Helicopters, Satellite or OpenStreetMap.
  The charts zoom down to 1 NM; **Satellite** goes on down to 0.1 NM, close enough for runways and
  taxiways.
- **Tiles**: the route corridor of NavAid's own charts is fetched ahead when the route arrives and
  kept on the watch for flight without reception. Satellite and OpenStreetMap load only what is on
  screen, so they need a connection, and show their credit.
- **Buttons fade** 3 s after the last touch; a tap brings them back. They stay with TalkBack or
  VoiceOver on, and the recenter button (after you drag the map) never fades.
- **Apple Watch's own GPS**: while the phone sends no position, the watch's GPS centres the map
  (only while the app is on screen; it asks for permission the first time).
- **Magnetic or true**: the track on the map and the bearing on the card say which they are
  (`083°M` / `088°T`), magnetic by default as on the phone. **Tap** the track, or the distance and
  bearing on the card, to switch; the watch remembers the choice for both. With the watch's own
  GPS the track is made magnetic with the phone's last variation (Pixel Watch: its own magnetic
  model if the phone has never sent one); until there is one, it shows true.

## More pages

Swipe on past the card. On the map (where a drag moves the chart) the **›** button at the bottom
corner goes to the card; the page dots also step through the pages. With no position at all, each
page says so, with a reminder to turn on Location in NavAid on the phone.

- **Course needle.** The leg's desired track (DTK), a needle across five dots each side (2 NM at
  full scale) that shows where the leg is -- fly toward it -- and the cross-track distance with the
  side you are on (**XTK 0.4 NM R**). Below: your track and how far you are above or below the
  planned altitude, and a prohibited or restricted area you are in or heading into.
- **Radio, weather, times.** The frequency for this leg and the next change ahead (**Then 120.50 at
  BAZRA**), the destination's tower and ATIS; the destination's METAR (wind in magnetic, visibility,
  ceiling), the runway the wind favours and its crosswind -- in orange when it is below your
  minimums; when you took off and how long you have been airborne, when the next fuel check is due,
  and your last flights.
- **Divert.** The three nearest airfields with bearing, distance and time at your ground speed. Tap
  one, confirm, and the phone re-routes straight there, exactly like its **Divert** button.

The phone works all of this out and sends it with each position. While it sends none, the watch
works the same figures out itself on its own GPS, from what the phone sends with the route: each
leg's planned altitude and frequency, the destination's frequencies and METAR, the airfields and
prohibited / restricted areas near the route, and the alert settings below. The phone's figures
always win when it sends them.

## Staying on screen in flight

While a flight is running (a route with a next waypoint or a destination, or simply being in the air, also with no route or off it), the app doesn't give way to the watch face when the screen dims. It shows the next-waypoint card, dimmed, on black, without the chart. Raise your wrist or tap and the pages are back where you left them. With no route the card shows track, speed and altitude. On the ground with no route it goes back to the watch face, to save the battery.

- **Pixel Watch (Wear OS):** stays on through the whole flight.
- **Apple Watch:** watchOS returns to the clock after 2 minutes, and an app can't change that. You can: **Settings › General › Return to Clock › NavAid › After 1 hour**. The app reminds you of this once, on your first flight.

## On the watch face

- **Wear OS**: the NavAid **tile** (swipe from the watch face) and **complication** (on any watch
  face) show the next waypoint, its distance, bearing, ETE and ETA in flight. With no flight they
  show your **home base** (Pilot details): open or closed now and until or from when, the wind and
  ceiling, **Below minima**, and its new NOTAMs. Before the phone has sent anything: *No data from
  phone*.
- **Apple Watch**: add the **NavAid** complication to a watch face or the Smart Stack
  (rectangular, inline or round). It works the same way: in flight, the next waypoint with its ETE
  counting down and its ETA (or *Off route*); with no flight, the home base: open or closed, wind
  and ceiling, new NOTAMs.

The home-base summary is the one on the phone's [home-screen widget](Phone-Layout#home-screen-widget):
the app sends it to the watch whenever it runs, in the app's language. A tap opens the watch app.
The complications carry NavAid's logo in the watch face's colour (on Apple Watch the round and
rectangular ones; inline has room only for text), and the tile shows it on top.

**QNH** is a complication of its own on both watches — **NavAid: QNH (nearest METAR)** on Wear OS,
**NavAid QNH** on Apple Watch (round, corner or inline): the QNH of the nearest airfield with a
current METAR, in inches with its ICAO (**LLHA 29.92**). The watch fetches it itself about every
15 minutes, over Wi-Fi, LTE or the phone's Bluetooth, so it keeps a setting with the NavAid phone
app closed; the phone sends one too, and the newer report is shown. Nearest to where the watch last
was: its own GPS or the phone's position (within the last 6 hours), else the airfield the phone
last took its QNH from, else your home base. It goes blank once the report is 90 minutes old.

### The NavAid watch face (Wear OS)

**NavAid watch face** is a watch face of its own, installed from Google Play (it is a separate
listing, as Google Play requires for watch faces). A dashed route runs round the edge and a small
plane flies it as the seconds hand, the part flown this minute drawn solid. In the middle: the logo,
the date, the local time large and the **Zulu** (UTC) time under it, in blue with a *Z*.
Three complication slots: left and bottom start on NavAid's complication (home base or next
waypoint; the bottom one as a single line), right on the **QNH**. The battery level is always shown under them, a
battery filled to the level and the number. Touch and hold the face to change any of the slots. If
the right slot shows something else (a face chosen before the QNH existed keeps its old choice),
pick another face and NavAid again, or set the slot to **NavAid: QNH (nearest METAR)**. Always-on draws only the outlines and the time, without the plane.

## Alerts

The watch vibrates, with a line of text over whatever page is showing:

- about a minute before each waypoint, and again when the next one becomes active;
- when you have been more than 200 ft off the planned altitude for 15 s (in the air);
- when you go off the route;
- before you enter a prohibited or restricted area at your altitude (two minutes ahead on your
  track), or when you are inside one;
- every 30 minutes in the air, to check the fuel or switch tanks.

Warnings (airspace, altitude, off route) vibrate harder than reminders. Each alert comes once.

## The look, from the gist

The route's look on the watch, and the alerts' thresholds, are gist settings, so a change reaches the watch with no new
store build:

| Setting | Default |
| --- | --- |
| `watchRouteColor`, `watchRouteWidthPx` | `#00ff00`, 5 |
| `watchWaypointColor`, `watchWaypointRadiusPx` | `#00ff00`, 6 |
| `watchWaypointOutlineColor`, `watchWaypointOutlinePx` | `#000000`, 3 (0 = no outline) |
| `watchNextWaypointColor`, `watchNextWaypointRadiusPx`, `watchNextRingColor` | `#ffffff`, 9, `#00ff00` |
| `watchOwnshipColor` | `#0b62d6` |
| `watchChartDim` | 0.25 (0 = none) |
| `watchAlertWpAheadSec` | 60 s before a waypoint (0 = off) |
| `watchAlertAltDevFt`, `watchAlertAltDevSec` | 200 ft, for 15 s (0 = off) |
| `watchFuelReminderMin` | 30 min (0 = off) |
| `watchAirspaceLookaheadSec` | 120 s ahead (0 = only inside) |
| `watchMinCeilingFt`, `watchMinVisKm`, `watchMaxCrosswindKt` | 1500 ft, 5 km, 15 kt: the destination weather in orange |
| `watchTakeoffKt`, `watchLandingKt`, `watchLandingSec` | the flight timer: starts above 40 kt, stops below 30 kt held 30 s |
| `watchLogFieldNm` | 3 NM: a takeoff or landing this close to an airfield is logged at it |

`featureWear` turns the phone's feed to the watch off.

In-flight alerts still reach any paired watch as ordinary notifications; see
[GPS Track Recording](GPS-Track-Recording#in-flight-alerts).
