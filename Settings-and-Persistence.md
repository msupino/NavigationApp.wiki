🇮🇱 [עברית](Settings-and-Persistence-he)

# Settings and persistence

NavAid stores browser state under `navaid.*` keys. The working route and view,
UI choices, overlays, profile fields, and saved-route library survive reloads.
Transient selection/modal state uses `sessionStorage`.

The enforceable key policy lives in `tests/settings-sync-allowlist.spec.js`:
every key literal must be in the Drive settings allowlist or have a documented
device-local reason. See [LocalStorage Schema](LocalStorage-Schema) for the
families and sync protocol.

**A second copy in the app.** iOS may clear a web view's storage when the phone is short of space,
and every route, the library, the aircraft and the settings live there. The installed app (iPhone and
Android) therefore keeps a copy of every `navaid.*` key in the phone's own app preferences, saved
every 15 s after a change and on going to the background. If NavAid starts with its storage wiped,
it writes the copy back and reloads once. Storage that is intact is never overwritten, and **Clear local
store** forgets the copy too, so a deliberate wipe stays wiped. The browser version has no such copy.

## Google Drive

Drive is opt-in: nothing goes to Drive until you press **Sync with Google Drive** in
**Saved routes**. On every Sync:

| What | Box unticked | **Match display settings across my devices** ticked |
|---|---|---|
| Saved routes (and saved GPS tracks) | synced both ways | synced both ways |
| Your aircraft and its figures, default speed, climb rate, the flight plan form's pilot details, your frequency and chart-placement corrections | synced both ways | synced both ways |
| Display settings: layers, overlays, colours, sizes, opacities, page setup, language, AI provider and model | **backed up** only; this device's own are kept | synced both ways |
| **Theme** (Light / Dark) | **backed up** only; each device keeps its own | **backed up** only; each device keeps its own |
| API keys, the AIS filing address, window positions, the working route, per-device switches (voice, follow, lock, brightness, sharing, offline maps) | never leave the device | never leave the device |

- Routes are in `navaid-routes.json`. Settings sync both ways in `navaid-settings.json`, with
  tombstones, conflict handling, monotonic timestamps and a local baseline snapshot. Unticked,
  a device leaves the other devices' display settings in that file untouched.
- **Backup:** every Sync also writes all of this device's settings to
  `navaid-settings-backup.json`, ticked or not, and the **Theme** with them. **Restore this device from backup**
  brings them back on this device, Light or Dark included, once, and reloads. A device that has never backed up is asked first
  (*Restore it on this device?*, then *Replace the backup?*), so a new phone's first Sync
  never overwrites the real backup unasked.
- The note under the box says it plainly: the backup includes your pilot details (name,
  licence, phone, email) and aircraft.

Clearing browser storage removes local state but does not implicitly delete
Drive app-data. The route library UI owns its Drive actions.

## Data flows

Most editing is local. Route/profile content leaves the browser only when the
user enables or invokes a feature: Drive sync, an AI-provider request using the
user's key, or flight-plan filing. Ordinary external map/asset and selected
live weather/aviation requests also occur. Separately, startup automatically
fetches a small tuning-config JSON from a GitHub Gist unless `?nogist` or
`?gist=0` is used; that request carries no route/profile payload. It is not
correct to describe the app as always local-only.

The shipped defaults now carry the deployed configuration, so that fetch corrects
nothing on an ordinary load — it exists so a value can be changed without a
release. The last config seen is cached in `navaid.gistCache` and applied
**before the first paint**, which is what stopped colours and sizes visibly
jumping a moment after every load; the fetch still wins when it lands, and
`?nogist` ignores the cache as well as the request.
