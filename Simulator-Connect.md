🇮🇱 [עברית](Simulator-Connect-he)

# Simulator Connect

NavAid can display your **live aircraft position** on the map by polling a local SimConnect HTTP bridge running alongside your flight simulator. The aircraft is drawn as a top-down airplane icon that rotates to match your real heading.

## Requirements

| Component | Details |
|-----------|---------|
| **Flight simulator** | Microsoft Flight Simulator 2020/2024, X-Plane 11/12, or any simulator supported by Little NavMap |
| **SimConnect bridge** | [Little NavMap](https://albar965.github.io/littlenavmap.html) with SimConnect integration enabled, or a compatible bridge on port 2020 |
| **NavAid** | Running locally (`http://localhost:8000`) or on the web — any origin works as long as the bridge is reachable from the browser |

## Setup

### 1 — Start your SimConnect bridge

**Little NavMap** is the most common bridge. In Little NavMap:

1. Open **Tools → Options → Simulator Aircraft**
2. Enable **Fetch Aircraft Data**
3. Start the **SimConnect** connection (Connect button in the toolbar)

The bridge exposes a JSON endpoint on `http://localhost:2020` by default.

> **No Little NavMap?** Any HTTP server that returns the following JSON on a GET request works:
> ```json
> { "latitude": 32.0, "longitude": 34.9, "altitude": 1500, "heading": 350, "ias": 90 }
> ```

### 2 — Open the Simulator panel in NavAid

1. Click the small **✈ plane icon** in the toolbar footer (next to Terms /
   Privacy) — it opens the Simulator panel.
2. Check the **Bridge URL**, then click **Connect to simulator** — NavAid starts polling every
   second and the window closes; the plane icon lights up.
3. A short message says **Simulator connected** when data arrives, or that there is **no data**
   from the bridge (check that it is running and the URL is right).

The panel is the Bridge URL field (with a line on what to enter there), **Find X-Plane** in the
apps, and the **Connect to simulator** button.

While connected, the plane icon is lit like Location and Record beside it, and it is a switch:
pressing it **disconnects** (a toast says *Simulator disconnected*) instead of opening the panel.
Disconnected, it opens the panel again.

Following and centring are **not** in this panel: they are the map's own
[follow switch and orientation compass](The-Map#the-control-column-bottom-right), the same two
controls a real fix uses. The panel used to carry its own copies, and requiring
both meant the map's switch could do nothing while the panel's flag was off.

### 3 — Fly

Your aircraft appears on the map as a **blue top-down high-wing airplane** with a white outline, rotating with your heading. If the map is rotated (via the bearing dial), the icon compensates so it always points in the correct screen direction.

A **heading line** runs ahead of the icon, marked at 2 / 5 / 10 nm and at 2 / 5 min; in a turn it becomes a quarter circle bending the way you turn, with the distance marks only (see [The heading line](GPS-Track-Recording#the-heading-line)). The footer shows ground speed, altitude and magnetic heading from the sim feed, and the [in-flight alerts](GPS-Track-Recording#in-flight-alerts) — next leg, TOP, altitude, drift, off route — run off a simulator position exactly as they do off a GPS fix, which is the easiest way to try them on the ground.

**⏺ Record** while connected records the **simulator's flight**, not the device GPS. A recording
that Record started on the device GPS before the simulator connected carries on from the
simulator, and Location goes off (one you turned on yourself stays on, and the GPS keeps
precedence). Disconnecting the simulator ends its recording and saves it.

## Instructor station

Change the simulator while someone flies it: for a pilot practising alone, or for an instructor on a
second device watching the same route. X-Plane 12 with the
[navaid-sim-bridge](https://github.com/msupino/navaid-sim-bridge) plugin.

**Opening it:** connect (**Simulator** at the foot of the page, **Connect to simulator**). A
**sliders button** appears beside the layers button, at the top of the map's left-hand column, while
the simulator answers: a tap opens the panel beside the map (lit while open), another closes it.

**Putting the aircraft on a spot:** right-click the map (desktop) or long-press it (phone) and choose
**Put the sim aircraft here**. A flying aircraft keeps its altitude, heading and speed; one on the
ground is put in the air at 3000 ft and 90 kt (tunable). Only shown while a simulator is connected.

**Allowing it:** the bridge takes no changes until you allow them, because anyone on your network can
reach it. In X-Plane tick **Plugins > navaid-sim-bridge > Allow NavAid to control the sim** (kept
across runs); the Python bridge needs `--allow-control`. Until then the panel says which step is
missing and every control is dimmed.

| Section | What it does |
|---------|--------------|
| **Now** | What the simulator reports: wind, QNH, its clock, and what has failed |
| **Weather** | Wind (°M), gusts, visibility, cloud and its base, QNH, temperature. **Set this weather** sends it. **Calm, clear**, **Planned wind** (the route's wind) and **Live weather at** the departure field (its METAR) fill the form first. Needs X-Plane 12.3 or later |
| **Time** | **Set the time**: a local clock time on this device |
| **Failures** | Engine, Vacuum, Pitot, Static port, GPS, Radios, Alternator. Tap to fail; tap again to restore. Lit while failed |
| **Position** | **Put the aircraft here**: at a waypoint of the route or the centre of the map, flying at the altitude, heading and speed shown (the leg's, to start with). **On the runway at** puts it on a runway of the field a waypoint stands on |
| **When the aircraft reaches…** | **Arm** a change for a waypoint: the weather above, or a failure. It happens when the aircraft comes within 1 NM of it (tunable). Armed changes last until you disconnect; ✕ cancels one |
| **Reset** | Clears every failure and armed change and gives the simulator its own weather back |

The Python bridge can set the time and failures only; weather and position need the plugin.

## Options

| Control | Description |
|---------|-------------|
| **Bridge URL** | URL of the SimConnect HTTP endpoint. Default `http://localhost:2020`. Change this if your bridge runs on a different machine or port. |
| **Follow** | The map's own follow switch, which works off a simulator position exactly as it does off a GPS fix — including the pan/zoom grace before it resumes. |

## Persistence

All simulator settings survive a page refresh:

| Setting | Stored key |
|---------|------------|
| Bridge URL | `navaid.simUrl` |
| Connected state | `navaid.simOn` |
| Following | `navaid.gpsFollow` — the map's switch, shared with GPS |

When **Connected** was on before the page was refreshed, NavAid automatically reconnects on the next load.

You do not have to open the panel to see that: the footer **✈** icon itself carries the
connected state, latched and coloured the same way the ⏺ and 📍 buttons carry theirs, so one
glance at the bar reads all three sources alike. Its tooltip and accessible name say
**Simulator connected** while data is arriving.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| **⚠ No data** instantly | Bridge not running or wrong URL | Start Little NavMap and check the URL |
| **⚠ No data** after a few seconds | Simulator not connected to bridge | Click Connect in Little NavMap |
| Aircraft icon jumps | Bridge returning stale/cached data | Restart the bridge |
| Icon visible but wrong heading | Heading field missing from bridge JSON | Ensure bridge returns `heading` in degrees true |
| CORS error in browser console | Bridge blocks cross-origin requests | Use the NavAid **Android or iOS app** with an `http://` bridge address (no CORS there, see below), use NavAid locally (`localhost:8000`), or configure CORS on the bridge |

### In a browser vs in the app

**In a browser** two web rules can stop the connection, both before NavAid sees any data:

- **CORS:** the bridge must answer with `Access-Control-Allow-Origin` (the fake bridge below
  does; some bridges do not), or the browser hides its reply.
- **HTTPS page → HTTP bridge:** the live site is `https://`, and a browser will not let it fetch
  an `http://` address on the network ("mixed content"). The exception is the same computer:
  `http://localhost` and `http://127.0.0.1` work in Chrome, Edge and Firefox (not Safari).

**In the Android and iOS apps neither applies** to an `http://` bridge address: the app fetches
it through the phone's own network stack, not the web page, so there is no CORS check and no
mixed-content block. Enter the simulator computer's LAN address, for example
`http://192.168.1.20:2020`, or use **Find X-Plane**.

- **Android:** plain HTTP is allowed to any address.
- **iOS:** plain HTTP is allowed to **local** addresses only (the LAN, `.local`, localhost). The
  first connection asks for **Local Network** permission; if it was declined, turn it on in
  Settings → NavAid → Local Network.
- An `https://` bridge address in the app goes through the web view like a browser, so CORS does
  apply to it.

## Testing without a simulator

`scripts/fake-sim-bridge.py` (in the NavigationApp repo: a fake simulator bridge, copied from the navaid-sim-bridge repo) serves the
bridge's JSON on port 2020 with a synthetic aircraft, so the connection and the in-flight features
can be tried without X-Plane. Standard library Python only:

```bash
python3 scripts/fake-sim-bridge.py                       # flies scripts/routes/LLHZ-to-LLHA.json, looping
python3 scripts/fake-sim-bridge.py --route my-route.json # an exported NavAid route
python3 scripts/fake-sim-bridge.py --figure-eight        # rate-1 figure-8 over LLBG
python3 scripts/fake-sim-bridge.py --speed-factor 10 --wind-dir 270 --wind-speed 20
```

Then connect to `http://localhost:2020` (or the computer's LAN address from the phone app).
`--reverse` flies the route back again; a crosswind really drifts the aircraft, for the drift alert.

## Compatible bridges

- **[Little NavMap](https://albar965.github.io/littlenavmap.html)** (MSFS 2020/2024, X-Plane, P3D, FSX) — recommended
- **[navaid-sim-bridge](https://github.com/msupino/navaid-sim-bridge)** (formerly cvfr-bridge) — X-Plane 12 bridge (C plugin + Python UDP, maintained for NavAid); also takes the [instructor station](#instructor-station)'s changes
- **[CVFR Map SimConnect](https://github.com/arielbider/cvfr-map)** — reference implementation
- Any HTTP server returning `{ latitude, longitude, altitude, heading, ias }`
