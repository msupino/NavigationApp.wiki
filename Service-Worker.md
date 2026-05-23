# Service Worker

NavAid's service worker (`docs/sw.js`) makes the app installable, fast on repeat visits, and usable offline.

## Cache name

```js
const CACHE = 'navaid-v4';
```

Increment the suffix when you change the SW logic itself. Versioned **asset** URLs are handled separately (see below) — they don't require a cache bump.

## Strategies

### HTML navigations — network-first

```js
if (e.request.mode === 'navigate') {
  e.respondWith(
    fetch(e.request)
      .then(resp => { caches.open(CACHE).then(c => c.put(e.request, resp.clone())); return resp; })
      .catch(() => caches.match(e.request)));
  return;
}
```

So a newly deployed page is picked up immediately. Falls back to the cache when offline.

> ⚠️ The `cache.put` is fire-and-forget and the response is cached regardless of `resp.ok` — tracked in [issue #84](https://github.com/msupino/NavigationApp/issues/84).

### Versioned assets — cache-first with sibling pruning

```js
e.respondWith(
  caches.open(CACHE).then(async cache => {
    const hit = await cache.match(e.request);
    if (hit) return hit;
    const resp = await fetch(e.request);
    if (resp && (resp.ok || resp.type === 'opaque')) {
      cache.put(e.request, resp.clone());
      if (url.search.includes('v=')) {
        const keys = await cache.keys();
        for (const k of keys) {
          const ku = new URL(k.url);
          if (ku.pathname === url.pathname && k.url !== e.request.url) {
            cache.delete(k);
          }
        }
      }
    }
    return resp;
  }));
```

Cache-first for speed. On a cache miss for a `?v=`-bumped URL, sibling entries for the same path are deleted so stale versions don't accumulate forever.

### Non-cacheable / map tiles

```js
function cacheable(url) {
  return url.origin === self.location.origin || url.host === 'unpkg.com';
}
```

Map tiles and other cross-origin requests pass through to the network. The browser tile cache handles them.

## Activation / cleanup

```js
self.addEventListener('activate', e => {
  e.waitUntil(
    caches.keys()
      .then(ks => Promise.all(ks.filter(k => k !== CACHE).map(k => caches.delete(k))))
      .then(() => self.clients.claim()));
});
```

So bumping `CACHE = 'navaid-vN'` cleans up the previous cache fully.

## Updating in production

You usually do not need to bump `CACHE`. Source `docs/index.html` keeps consistent `?v=` placeholders and Deploy rewrites them to the branch short SHA; the next visit fetches the new copy, caches it, and prunes the older sibling. Dataset fetch URLs such as `nav-waypoints.json?v=N` and `airfields.json?v=N` are separate and are bumped when those datasets change.

Bump `CACHE` only when:

- The SW logic itself changes (so you want the previous SW caches forgotten entirely).
- You changed something not addressed by `?v=`, e.g. a tile URL pattern.

## Known issues

- Navigation responses cached regardless of `resp.ok` → can pin a 404 page offline ([issue #84](https://github.com/msupino/NavigationApp/issues/84)).
- Navigation `cache.put` not awaited / `waitUntil`'d → can lose intermittent caches on slow devices ([issue #84](https://github.com/msupino/NavigationApp/issues/84)).
- See the open issues tagged `bug` / `medium` for the full list.

## Debugging

Chrome DevTools → **Application** → **Service Workers** / **Cache Storage**:

- **Unregister** to force a clean state.
- **Clear storage** to wipe everything including `localStorage`.
- **Update on reload** while developing.
