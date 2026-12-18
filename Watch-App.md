🇮🇱 [עברית](Watch-App-he)

# Watch App

NavAid has a watch app for **Wear OS** (for example a Pixel Watch, installed from Google Play) and
for **Apple Watch** (it comes with the iPhone app). The phone does the navigation; the watch shows
it on your wrist.

## What the phone sends

- **The route** is sent as soon as it is made, changed or deleted, when the app starts and when the
  chart on the map changes, whether or not Location is on. An empty route clears the watch.
- **The live position**, the next waypoint and the times go while a position shows: Location, a
  recording or the simulator.
- **The chart** picked on the phone, and the look of the route (below).

## The card

The first page: an arrow to the next waypoint relative to your track, its name and n of m, the
distance and bearing, the time to go (it counts down by itself) and the ETA (Z), GS and altitude
against the plan, and the destination. Data more than 20 s old is dimmed with its age; after 60 s
the card says **No data from phone**. Off the route, it says so. English and Hebrew.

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

## The look, from the gist

The route's look on the watch is a set of gist settings, so a change reaches the watch with no new
store build:

| Setting | Default |
| --- | --- |
| `watchRouteColor`, `watchRouteWidthPx` | `#00ff00`, 5 |
| `watchWaypointColor`, `watchWaypointRadiusPx` | `#00ff00`, 6 |
| `watchWaypointOutlineColor`, `watchWaypointOutlinePx` | `#000000`, 3 (0 = no outline) |
| `watchNextWaypointColor`, `watchNextWaypointRadiusPx`, `watchNextRingColor` | `#ffffff`, 9, `#00ff00` |
| `watchOwnshipColor` | `#0b62d6` |
| `watchChartDim` | 0.25 (0 = none) |

`featureWear` turns the phone's feed to the watch off.

In-flight alerts still reach any paired watch as ordinary notifications; see
[GPS Track Recording](GPS-Track-Recording#in-flight-alerts).
