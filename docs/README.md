<p align="center">
  <img src="docs/images/banner.svg" alt="somaari-docs" width="100%">
</p>

<p align="center">
  The source of docs.somaari.in: the guides for the Somaari apps, built with Starlight and served from Cloudflare Workers static assets.
</p>

<p align="center">
  <a href="https://docs.somaari.in/">Docs</a> | <a href="https://somaari.in/">Website</a> | <a href="https://github.com/ashwinkrpi/somaari-site/issues">Issues</a>
</p>

<p align="center">
  <a href="https://github.com/ashwinkrpi/somaari-site/commits/main/docs"><img alt="Last commit" src="https://img.shields.io/github/last-commit/ashwinkrpi/somaari-site?path=docs&style=for-the-badge"></a>
</p>

<p align="center">
  <a href="https://docs.somaari.in/"><img alt="Read the docs" src="https://img.shields.io/badge/Read_the_docs-4C8DDB?style=for-the-badge"></a>
</p>


## Introduction

The source of [docs.somaari.in](https://docs.somaari.in/): the guides for the somaari apps, built with [Starlight](https://starlight.astro.build/) (Astro) and served from Cloudflare Workers static assets.

No guide is written here. Each app keeps its guide in its own repository (`docs/GUIDE.md`), and this site copies it in at build time. The list of apps comes from the app manifest in `../common/apps/apps.json`, which somaari.in reads too.

## How it works

### How guides get here

`npm run build` runs `scripts/build.mjs`, which:

1. **Imports the guides** (`scripts/import-guides.mjs`). It reads the manifest and, for every app with a `guide`, its Markdown and images (at `guide.ref`). It converts the guide for Starlight and writes it to `src/content/docs/<repo>/index.md`, with its images in `public/<repo>/`. Both are generated and git-ignored. The conversion:
   - drops `<!-- site:skip -->` … `<!-- /site:skip -->` blocks and the banner image;
   - uses the guide's first `# ` heading as the page title, or the manifest `title` if there is none;
   - turns GitHub alerts (`> [!NOTE]`) into Starlight asides;
   - points links to another published guide at its page here, and links to other files in the repo at GitHub;
   - adds a banner saying where the guide is kept, with a "View it on GitHub" link.
2. **Imports the themes** (`scripts/import-theme.mjs`): `../common/theme/` files into `public/theme/`. Never edit those by hand.
3. Runs `astro build`.
4. **Makes `dist/` fit the strict CSP** (`scripts/postbuild.mjs`; see `SPIKE.md`).
5. **Versions the theme links** as `?v=<hash>` (`scripts/stamp-theme.mjs`).

The sidebar and the home page list the manifest's apps with a guide, in manifest order.

Heading ids are GitHub's, so links written for GitHub, such as `#-installation`, work here too.

## How the site stays up to date

This is the `docs/` folder of the somaari-site repo (the separate somaari-docs repo until 2026-11-27). A push to `main` that changes `docs/` or `common/` deploys it at once (`.github/workflows/docs-deploy.yml`). Guide changes in the app repositories are picked up by an hourly refresh instead; nothing in those repositories triggers it. Every hour, at minute 23, the `Refresh` GitHub Actions workflow (`.github/workflows/docs-refresh.yml` at the repo root) runs `scripts/refresh.sh`, which:

1. Asks GitHub (`gh api`) for the latest commit touching each manifest guide's folder (its Markdown and images, at the guide's `ref`).
2. Compares them with `.state/last-shas.json` (`scripts/refresh-state.mjs`). If nothing changed, it stops. `gh workflow run Refresh -f force=true` (or `FORCE=1 bash scripts/refresh.sh` on the Pi) deploys anyway. On Actions the file is kept in the Actions cache between runs; if the cache is evicted, the next run deploys once.
3. Runs `scripts/deploy.sh`: `npm ci`, build, check, upload a preview version, smoke-test the preview, deploy, smoke-test https://docs.somaari.in/, and roll back if that fails.
4. Saves the new SHAs only after a successful deploy, so a failed run is retried the next hour.

Everything is logged to `.state/refresh.log` (git-ignored), which the workflow prints at the end of each run (`gh run list -w Refresh`). A failure opens one GitHub issue labelled `refresh-failed` with the last 50 log lines, or updates it if one is already open (`scripts/notify.sh`). The next good run closes it.

Until 2026-11-26 this ran from cron on the Pi (`23 * * * * … somaari-server run-job somaari-docs -- …/scripts/refresh.sh`). The script still runs there by hand; it keeps its own `.state/` on the Pi.

### First deploy

Done by hand once, after the Phase 2 stage branches are merged and pushed:

1. Create the Worker: `npm ci && npm run build && npm run check`, smoke-test the build locally (`npm run preview` in one shell, `npm run smoke -- http://localhost:8787/` in another), then `npx wrangler@4 deploy` and `npm run smoke -- https://docs.somaari.in/`. `scripts/deploy.sh` can't do this first one: wrangler won't upload a preview version of a Worker that doesn't exist yet. If wrangler can't attach the custom domain, add `docs.somaari.in` to the `somaari-docs` Worker under Settings → Domains & Routes in the Cloudflare dashboard. Every later deploy goes through `scripts/deploy.sh`. (Done on 2026-11-13.)
2. `bash scripts/refresh.sh` twice: the first run deploys and saves the SHAs, the second logs "nothing changed; skip" (`tail .state/refresh.log`).
3. Add the cron line (since 2026-11-26: the `Refresh` workflow instead).
4. Check https://docs.somaari.in/somaari-plan/#-installation loads.

## When the build fails

The import stops the build (exit 1) when:

- a guide or one of its images can't be read;
- a guide or an SVG it uses mentions self-hosting (the somaari sites never do);
- a guide uses an image from outside its own folder or from another site.

Fix these in the app's repository, not here.

`npm run check` then checks `dist/`:

- every `#anchor` link points at a heading that exists;
- the CSP in `_headers` has no `'unsafe-inline'` in `script-src`;
- every page loads only from its own origin (links to other sites must be https);
- no page mentions self-hosting.

## Local preview

App guides from sibling checkouts of the app repos (nothing is fetched; `common/` always comes from this repo):

```sh
npm ci
npm run build -- --local ~/code/ai-projects
npm run check
npm test                                  # import and refresh-state tests (node --test)
npm run preview &                         # dist/ with _headers applied, on http://127.0.0.1:8787
npm run smoke -- http://127.0.0.1:8787    # headless Chromium: every theme in theme.js, CSP, external requests, search
```

`npm run build` without `--local` reads each app's guide from GitHub at its `guide.ref`.

`wrangler dev` can't run on the Pi (workerd needs a 48-bit address space), so `npm run preview` serves `dist/` with Node and applies `_headers` the way Cloudflare does. The smoke test uses the system Chromium (`CHROMIUM=/path` to override) through `playwright-core`; no browser is downloaded.

## Adding an app

1. Add the app to `common/apps/apps.json` (status `dev` or `soon` until it ships).
2. When it's public and has a guide, write `docs/GUIDE.md` in its repository and add `"guide": {"ref": "main", "src": "docs/GUIDE.md"}` to its manifest entry. docs.somaari.in picks it up on the next hourly refresh (the `Refresh` workflow).
3. When it's live, give it a detail page on somaari.in and set `status: live` and `detail_page: true`. The docs home page then links to it.

No step copies text between repositories.

## Files

| Path | What |
| --- | --- |
| `scripts/build.mjs` | `npm run build`: the steps above |
| `scripts/import-guides.mjs`, `scripts/import-theme.mjs`, `scripts/lib.mjs` | the import steps, and reading files locally or from GitHub |
| `scripts/postbuild.mjs`, `scripts/stamp-theme.mjs` | CSP rewrites of `dist/`; theme versions |
| `scripts/check.mjs` | `npm run check` |
| `scripts/serve.mjs`, `scripts/smoke.mjs` | `npm run preview`, `npm run smoke` |
| `scripts/deploy.sh`, `scripts/refresh.sh`, `scripts/refresh-state.mjs`, `scripts/notify.sh` | deploy, hourly refresh (run by `.github/workflows/docs-refresh.yml` at the repo root), its SHA comparison, failure issue |
| `wrangler.jsonc` | the Worker: `dist/` as static assets on docs.somaari.in |
| `src/components/`, `src/lib/shared.mjs` | Starlight overrides: the shared Somaari header (site nav with Docs highlighted), the shared footer, mobile menu, Appearance control, no theme script. Header and footer markup is built from `network.json` by `shared.mjs`; `npm run build` refreshes `network.json` first (live copy, committed copy as fallback). `switcher.js` is the bundled switcher script |
| `src/styles/somaari.css` | somaari tokens mapped onto Starlight, and the header and footer styles |
| `src/content/docs/index.mdx`, `404.mdx` | home page and 404 page (404 lists every site from `network.json`); the guide folders beside them are generated |
| `public/_headers`, `public/robots.txt`, `public/favicon.svg` | site files |
| `tests/` | `node --test` tests for the import (with fixture guides) and the refresh SHA comparison |
| `SPIKE.md` | why the theme bridge and the CSP rewrites exist |
| `docs/runner-plan.md`, `docs/runner-status.md` | the build plan and its status |
