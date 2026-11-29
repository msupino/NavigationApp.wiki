🇮🇱 [עברית](Deployment-he)

# Deployment

NavAid is a static site assembled by `.github/workflows/deploy.yml`. One build is published to
two hosts: production on **Cloudflare Pages**, and staging and the pull-request previews on
**GitHub Pages**.

## Public URLs

| Target | Host | URL |
| --- | --- | --- |
| `main` production | Cloudflare Pages | https://navaid.supino.org/ |
| `dev` staging | GitHub Pages | https://navaid-pr.supino.org/staging/ |
| pull request preview | GitHub Pages | https://navaid-pr.supino.org/pr/NNN/ |

- `navaid.supino.org` is a CNAME to the Cloudflare Pages project. The `deploy-cloudflare` job runs
  for `main` only (the Free plan allows 500 uploads a month). It publishes the same artifact as
  GitHub Pages, without `/pr/` and `/staging/`, and adds `_headers` (no-cache for `sw.js` and the
  update manifest) and a real `404.html`.
- Cloudflare serves a page without its `.html`: `/about.html` redirects (308) to `/about`. So
  canonical links and the sitemap name the bare path. Relative links keep `.html`: GitHub Pages
  and the installed app open those directly.
- The full app-update zip is over Cloudflare's 25 MiB file limit, so production's manifest points
  at the identical zip on GitHub Pages. The build is reproducible, so both hosts' copies match.
- A pull request **is** published at its preview URL, and the workflow comments the link on the
  PR. It is rebuilt on every push and is not indexed.

A preview runs on `navaid-pr.supino.org`, a different origin from the live app, so it cannot read
the live app's saved routes, settings or BYOK/Drive credentials. It does share that origin with
staging and with every other preview (each preview's storage is namespaced, which is not a
boundary). So open a preview the way you would run that branch locally: having looked at what it
does. Chart tiles are not shared: a preview draws them from our own mirror, never from
`flight-maps.com` (see [Map Layers](Map-Layers#tile-sources-and-cors)).

## Branch workflow

All changes use an issue and feature branch from updated `dev`, then a PR to
`dev`. Direct pushes to `main` or `dev` are not the normal workflow. A reviewed
`dev` release is promoted to `main` by maintainers through a separate PR.

## Workflow outline

1. `lint` mechanically runs `node --check` for every `docs/app/**/*.js` and
   `docs/i18n/**/*.js`, plus `docs/sw.js`; it also validates the current JSON,
   HTML, XML, spelling, and shared cache-bust placeholders.
2. `build` checks out `main` and `dev`, assembles production/staging, and
   rewrites `?v=`, dataset URLs, `NavAid.version`, and the service-worker cache
   name to each branch's short SHA.
3. The assembled artifact includes same-repository PR previews. Artifact E2E
   checks the rewritten preview and verifies its commit SHA.
4. The Pages deployment publishes production, staging and eligible previews.
   PR deployment records and the bot comment identify the published preview SHA.
   Fork PRs are not published. Consult the current workflow for job permissions
   and event conditions; a published preview is not an isolated test origin.

Pages publishes are serialized with `cancel-in-progress: false`.

## CI and rollback

`.github/workflows/ci.yml` runs the complete Playwright suite against a local
server, split across **six** shards (`e2e-shard (1..6)`, gated by the required `e2e` check); the
Deploy job runs the rewritten artifact the same way (`e2e-deployed-shard`, gated by
`e2e-deployed`). Six, not four: at four each shard ran 16-19 min against its 20 min cap, and a
slow runner day cut every shard off mid-run.

Rollback production by opening an issue and a revert/repair PR through the
same reviewed branch path. Do not bypass review with a direct `main` push.

## Cache busting

Source `?v=` values are equal placeholders. Deploy replaces them and the
source `NavAid.version: '1.0'` suffix with the short SHA automatically; authors
do not manually bump those values per change.
