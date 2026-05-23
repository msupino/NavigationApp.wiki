# Deployment

NavAid deploys to **GitHub Pages** via a workflow (`.github/workflows/deploy.yml`). There is no build step — the workflow simply assembles two source folders and uploads them as the Pages artifact.

## URLs

| Branch | URL |
| --- | --- |
| `main` (production) | https://msupino.github.io/NavigationApp/ |
| `dev` (staging) | https://msupino.github.io/NavigationApp/staging/ |

A single Pages site hosts both — the workflow checks out both branches in CI and assembles:

```
main/docs/   →  /          (production)
dev/docs/    →  /staging/  (staging)
```

So a push to either branch redeploys the whole site (taking the latest of the other branch as-is).

## Branches

| Branch | Purpose |
| --- | --- |
| `main` | Production. Protected: PR required, admin can override (`enforce_admins: false`). Force-pushes blocked. Branch deletion blocked. |
| `dev` | Staging. Default working branch for AI agents and humans. |
| `original-plotter` | Frozen Unity 2019 reference (renamed from `master`). Don't commit web changes here. |
| `export-leg-attributes` | Old draft PR branch. Leave alone. |

## Typical workflow

```text
   feature → dev  →  staging deploys, you test
                  └─ PR → main → production deploys
```

Common one-liners (run from the repo root):

```bash
# Update dev with your work, push, wait for staging to deploy
git switch dev
# ...make changes, commit...
git push origin dev

# Open a PR dev → main
gh pr create --base main --head dev --title "<title>" --body "<body>"

# After PR is merged, fast-forward dev so it matches main again
git fetch origin
git switch dev
git merge --ff-only origin/main
git push origin dev
```

## Pages workflow internals

Sketch of `.github/workflows/deploy.yml`:

1. Trigger on `push` to `main` or `dev`.
2. Check out `main` into `./_prod` and `dev` into `./_stage`.
3. Copy `_prod/docs` → `_site/`, `_stage/docs` → `_site/staging/`.
4. Upload `_site` as the Pages artifact.
5. Deploy to GitHub Pages.

Cache busting is **per-asset** via the `?v=N` query string in `docs/index.html`. Bump it for any asset you changed. See [Service Worker](Service-Worker).

## Custom domain

Not configured at the time of writing. To enable:

1. Add `docs/CNAME` containing the domain (e.g. `navaid.app`).
2. Configure DNS (CNAME / ALIAS) to point at `msupino.github.io`.
3. In repo Settings → Pages, set the custom domain and enable HTTPS.

## SEO / discoverability

The site ships:

- `docs/robots.txt`
- `docs/sitemap.xml` (with `xhtml:link` hreflang annotations)
- `<link rel="canonical">`, `hreflang` (he/en/x-default), and a `WebApplication` JSON-LD block in `docs/index.html`
- `docs/BingSiteAuth.xml` for Bing Webmaster Tools verification

Google Search Console verification uses the existing GA4 property; no extra meta tag needed.

## Rollback

If a `main` deploy breaks production:

1. `git revert <bad-merge-sha>` on `main` (open as a PR).
2. Merge the revert PR.
3. Pages redeploys to the previous good state.

If the SW caches a bad asset:

1. Bump the SW `CACHE` constant (`navaid-vN+1`).
2. Bump `?v=` on affected assets in `index.html`.
3. Push to `main`. Next visit clears the old cache.
