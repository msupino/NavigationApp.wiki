🇮🇱 [עברית](GPS-Track-Recording-he)

# GPS track recording

NavAid can record the path you actually fly from your device's GPS and save it
as a **track overlay** — a coloured line on the map, kept separately from your
planned waypoint route. This is handy for debriefing a flight, comparing the
flown line against the plan, or exporting the track to another tool.

The controls live in the toolbar **footer** (next to Terms / Privacy and the
Simulator ✈ icon), so they're reachable no matter which section is open.

## The two footer buttons

| Button | What it does |
|---|---|
| **⏺ Record GPS track** | Starts recording your flown path from the device GPS. While recording the label changes to **⏹ Stop & save**. |
| **📍 Show my location** | Shows your live own-ship on the map **without** recording. While active the label changes to **Hide my location**. |

A small live **readout** next to the buttons shows, while recording: number of
points, elapsed time (`MM:SS`), and — when the fix provides them — ground speed
(kt) and GPS altitude (ft), e.g. `142 pts · 07:31 · 96 kt · 1250 ft`.

Both buttons are disabled when the browser has no Geolocation support.

## Recording a track

1. Tap **⏺ Record GPS track**. NavAid draws a live breadcrumb as you move and
   keeps your own-ship centred (it follows you).
2. Fixes are filtered as they arrive: readings worse than ~100 m accuracy are
   dropped, and sub-10 m jitter steps are ignored.
3. Tap **⏹ Stop & save**. The track is simplified (redundant points removed
   while keeping the flown line's shape) and saved to your
   [Saved routes](Toolbar#exportimport) library as a timestamped entry named
   `Record - YYYY-MM-DD HH:MM`.

Saved tracks are stored as a **track** (a line), not a waypoint route, so a long
flight doesn't bloat your saved-routes storage. In the Saved routes list a track
row shows point count, distance in NM, and the date — and offers **Show / Hide**
and **GPX** actions instead of the usual route Load / Save / Duplicate.

## Showing a recorded track (one-at-a-time, zoom & glow)

When you show a track — either from **Saved routes → Show**, or automatically
right after a recording stops — NavAid now:

- **shows only one recorded track at a time** — showing one hides any other that
  was on the map;
- **zooms / fits the map** to the shown track so you can see the whole line;
- **highlights it with an amber glow for 10 seconds**, then reverts to the plain
  coloured line.

Tapping **Show** again on a track that's already shown re-zooms and re-glows it.
Use **Hide** to remove it. The shown track survives a reload.

## Show my location (live, no recording)

**📍 Show my location** just puts your live position on the map as an own-ship
marker — nothing is recorded and nothing is saved. The map recenters on your
first fix and, while following, keeps you in view. Tap **Hide my location** to
turn it off. (If a recording is running, the recording drives the own-ship.)

## On Android (the APK)

Inside the [Android app](Offline-and-PWA#mobile-app-android-apk):

- recording holds a **screen wake-lock** so the phone doesn't sleep mid-track,
  and
- runs an Android **foreground service** (with a persistent notification) via the
  background-geolocation plugin, so fixes **keep flowing while the phone is
  locked**.

In a plain browser / PWA there's no background plugin, so recording falls back to
the standard geolocation watch, which the browser pauses when the tab is hidden
or the screen locks. The wake-lock is re-acquired automatically when you return
to the page.

## Exporting a track

Each saved track has a **GPX** button in the Saved routes list that downloads it
as a GPX `<trk>` (track), the natural format for a flown path — with elevation
and timestamps where recorded. See [Print and Export](Print-and-Export).

## See also

- [Toolbar](Toolbar) — where the GPS buttons and Saved routes live.
- [Offline and PWA](Offline-and-PWA) — installing the app and the Android APK.
- [Settings and Persistence](Settings-and-Persistence) — what's stored on device.
