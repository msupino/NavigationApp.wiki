# Deployment

NavAid deploys to **GitHub Pages** via `.github/workflows/deploy.yml`. There is no build step - the workflow assembles two source folders and uploads them as the Pages artifact.

## URLs

| Branch | URL |
| --- | --- |
| `main` (production) | https://msupino.github.io/NavigationApp/ |
| `dev` (staging) | https://msupino.github.io/NavigationApp/staging/ |

A single Pages site hosts both. The workflow checks out both branches in CI and assembles:

```text
main/docs/   ->  /          (production)
dev/docs/    ->  /staging/  (staging)
```

So a push to either branch redeploys the whole site, taking the latest of the other branch as-is.

## Branches

| Branch | Purpose |
| --- | --- |
| `main` | Production. Protected: PR required, admin can override (`enforce_admins: false`). Force-pushes blocked. Branch deletion blocked. |
| `dev` | Staging. Default working branch for AI agents and humans. |
| `original-plotter` | Frozen Unity 2019 reference (renamed from `master`). Don't commit web changes here. |
| `export-leg-attributes` | Old draft PR branch. Leave alone. |

## Typical workflow

```text
   feature -> dev  ->  staging deploys, you test
                  └─ PR -> main -> production deploys
```

Common one-liners (run from the repo root):

```bash
# Update dev with your work, push, wait for staging to deploy
git switch dev
# ...make changes, commit...
git push origin dev

# Open a PR dev -> main
gh pr create --base main --head dev --title "<title>" --body "<body>"

# After PR is merged, fast-forward dev so it matches main again
git fetch origin
git switch dev
git merge --ff-only origin/main
git push origin dev
```

## Pages workflow internals

Sketch of `.github/workflows/deploy.yml`:

1. Trigger on `push` to `main` or `dev`, or manual `workflow_dispatch`.
2. Check out `main` into `m/` and `dev` into `d/`, with Git LFS enabled.
3. For each branch, rewrite every `?v=` in `docs/index.html` to that branch's short commit SHA.
4. For each branch, rewrite `NavAid.version` in `docs/core.js` from `1.0` to `1.0-<short-sha>` so the toolbar identifies the deployed commit, for example `v1.0-abc1234`.
5. Copy `m/docs` -> `site/`, `d/docs` -> `site/staging/`.
6. Upload `site` as the Pages artifact and deploy with `actions/deploy-pages@v4`.

`concurrency` is queued with `cancel-in-progress: false`, so a burst of pushes deploys each commit instead of cancelling intermediate staging builds.

## CI workflow

`.github/workflows/ci.yml` runs on PRs, pushes to `main` / `dev`, and manual `workflow_dispatch`. The current lint job checks:

- JS syntax via `node --check` for app scripts, service worker, and locale strings.
- JSON parse for `docs/manifest.json` and `docs/nav-waypoints.json`.
- XML parse for `docs/sitemap.xml` and `docs/BingSiteAuth.xml`.
- HTML well-formedness for `docs/index.html`, `docs/en/index.html`, and `docs/he/index.html`.
- Cache-bust consistency: every `?v=` in `docs/index.html` must match.
- Service-worker cache name sanity: `const CACHE = 'navaid-vN';`.

## Cache busting and version display

Source `docs/index.html` keeps a shared placeholder such as `?v=143`; authors do not bump it per commit. CI only enforces that all placeholders agree. Deploy rewrites those placeholders to the branch short SHA at upload time.

Source `docs/core.js` keeps the stable app version `1.0`. Deploy appends the same short SHA, so users see values such as `v1.0-abc1234` in the toolbar. Do not manually increase the source version for each release.

Dataset fetch URLs inside the app, such as `nav-waypoints.json?v=3` and `airfields.json?v=1`, are separate from the `index.html` rewrite. Bump those only when the dataset itself changes.

## Admin-bypass gotcha

Admin pushes that bypass branch protection can occasionally record a bypass event without firing `CI` or `Deploy`. If no run appears within about 30 seconds after a push, dispatch manually:

```bash
gh workflow run CI --ref dev
gh workflow run Deploy --ref dev
```

Prefer PRs when possible; pull-request events fire reliably.

## Custom domain

Not configured at the time of writing. To enable:

1. Add `docs/CNAME` containing the domain, e.g. `navaid.app`.
2. Configure DNS (CNAME / ALIAS) to point at `msupino.github.io`.
3. In repo Settings -> Pages, set the custom domain and enable HTTPS.

## SEO / discoverability

The site ships:

- `docs/robots.txt`
- `docs/sitemap.xml` with `xhtml:link` hreflang annotations
- `<link rel="canonical">`, `hreflang` (he/en/x-default), and a `WebApplication` JSON-LD block in `docs/index.html`
- `docs/BingSiteAuth.xml` for Bing Webmaster Tools verification

Google Search Console verification uses the existing GA4 property; no extra meta tag needed.

## Rollback

If a `main` deploy breaks production:

1. Revert the bad merge on `main` through a PR.
2. Merge the revert PR.
3. Pages redeploys to the previous good state.

If the service worker caches a bad asset, bump `CACHE = 'navaid-vN'` in `docs/sw.js` and redeploy. The deploy workflow handles `docs/index.html` asset SHA rewriting automatically.
