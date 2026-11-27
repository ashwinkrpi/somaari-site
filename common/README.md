# somaari-common

The `common/` folder of the somaari-site repo (a separate repo until 2026-11-27). Single source of truth for what somaari apps share:

- the **About** section, used by all somaari apps (somaari-terminal, somaari-disk, somaari-plan, and future apps). The standard is [docs/ABOUT_SPEC.md](docs/ABOUT_SPEC.md).
- the **footer** (the one footer every Somaari site shows: `theme/footer.mjs` and `theme/footer.css`; see [docs/FOOTER_SPEC.md](docs/FOOTER_SPEC.md)). It ships in `theme/`, so every site that gets the themes gets the footer.
- the **themes** (the theme list, every theme's standard tokens, the seasonal schedule, the theme picker and fonts), used by the themed web apps: somaari.in (`../site/`), docs.somaari.in (`../docs/`), somaari-plan, somaari-server, somaari-chat, the blog at blog.somaari.in (somaari-blog), the book and games.somaari.in (somaari-games). The standard is [docs/THEME_SPEC.md](docs/THEME_SPEC.md).

somaari-common is not versioned: apps always use the latest `main`.

## Contents

- `about/developer.json`: developer info (schema: `about/developer.schema.json`)
- `about/debug-fields.json`: debug fields every app must report
- `python/`: `somaari_about`, the Python adapter
- `scripts/sync-about.sh` / `sync-about.ps1`: vendor the JSON into non-Python apps
- `theme/`: `theme.js`, `themes.css`, `fonts/` and `files.json` (the files an app serves at `/theme/`)
- `python/somaari_theme`: serves `theme/` from Python web apps (`static_dir()`, `files()`)
- `apps/`: `apps.json`, the list of somaari apps (schema: `apps/apps.schema.json`). Both somaari.in (`../site/`) and docs.somaari.in (`../docs/`) read it from this repo, so a push that changes it rebuilds both sites. `apps/APPENDIX_A.md` is the snapshot of the landing cards that the tests check `apps.json` against

## Integrating

**Python apps:**

```
somaari-common @ git+https://github.com/ashwinkrpi/somaari-site#subdirectory=common/python
```

```python
from somaari_about import collect, as_text, load_developer
text = as_text(collect("my-app", __version__), load_developer())
```

**Other languages:**

```sh
../somaari-site/common/scripts/sync-about.sh vendor/somaari-about
```

Then write a native collector that outputs exactly the keys in `debug-fields.json`, in the text format from the spec.

## Themes

Themes are added, changed and removed here only: every theme sets every standard token in `themes.css`, and each app derives its own tokens from those once for all themes, so no app needs a CSS change (an app's per-theme blocks are optional fine-tuning). The apps that copy the files still need their sync step (table below).

Serve `theme/` at `/theme/` and load `/theme/theme.js` and `/theme/themes.css` before the app's own stylesheet. A Python web app serves `somaari_theme.static_dir()`; a static site (`../site/`, `../docs/`) copies the files in `theme/files.json` from this folder at build time. somaari-blog (Astro) instead commits a copy made by its `npm run sync:common`, so run that there after changing `theme/` or `about/`. Markup, tokens and the rules for changing them: [docs/THEME_SPEC.md](docs/THEME_SPEC.md).

A push that changes `common/` on `main` rebuilds somaari.in (Cloudflare Pages) and docs.somaari.in (`.github/workflows/docs-deploy.yml`) in the same commit; `.github/workflows/common-tests.yml` runs the tests.

## How apps pick up changes

Every app reads `main`, but each one picks up a change at a different time. somaari.in, docs.somaari.in, somaari-chat and games.somaari.in update on their own; the others need a step from you.

![How somaari apps pick up changes to somaari-common](docs/integration.svg)

| App | Uses | How it gets somaari-common | Picks up a change when |
|---|---|---|---|
| somaari.in (`../site/`) | themes, app list | its build reads `theme/` and `apps/apps.json` from this folder | automatically: Cloudflare Pages rebuilds on a push that changes `site/` or `common/` |
| docs.somaari.in (`../docs/`) | themes, app list | its build reads `theme/` and `apps/apps.json` from this folder | automatically: `docs-deploy.yml` redeploys on a push that changes `docs/` or `common/` |
| somaari-terminal, somaari-disk | About | uv git dependency, pinned in `uv.lock` (somaari-disk also bundles it into its `.deb` and Windows builds, from `main`) | you run `uv lock --upgrade-package somaari-common` and commit; for somaari-disk users, the next release |
| somaari-plan | About, themes | uv git dependency, pinned in `uv.lock` | you run `uv lock --upgrade-package somaari-common` and commit |
| somaari-server | About, themes | committed copy in `vendor/somaari-about/` and `web/theme/`, embedded in the binary | you run `scripts/sync-common.sh`, commit and release |
| somaari-blog | About, themes, fonts | committed copy from `npm run sync:common` | you run `npm run sync:common` and commit |
| somaari-build-guru | About | uv git dependency, pinned in `uv.lock` | you run `uv lock --upgrade-package somaari-common` and commit |
| somaari-chat | themes | `npm run sync:theme` downloads the files in `theme/files.json` from `main` before every dev run and build (not committed) | automatically: its next build |
| ai-assisted-development-book | themes, fonts | committed copy from `scripts/sync-common.sh` | you run `scripts/sync-common.sh` and commit |
| somaari-games (games.somaari.in) | About, themes | `pipeline/sync_common.py` downloads the files in `theme/files.json` and the About JSON from `main` at each weekly run (not committed) | automatically: the next weekly run (Sunday 23:00 IST) |

**After changing somaari-common:**

1. Run the tests (reinstall `./python` first) and push to `main`. Any change here rebuilds somaari.in and docs.somaari.in from the same push; `common-tests.yml` runs the tests.
2. Update each app that should get the change, using the step in the table. For somaari-blog, also diff its `public/theme/themes.css` to check the colours in its `global.css`.
3. The sync scripts read the committed `main` of the somaari-site checkout next to the app (`../somaari-site/common`, or `SOMAARI_COMMON`), not the working tree. They refuse to run while `theme/` has uncommitted changes.

**After changing an app:**

- Nothing reaches common/. A shared change has to be made here.
- Don't edit the vendored copies (`vendor/somaari-about/`, somaari-server's `web/theme/`, somaari-blog's and the book's `public/theme/`). The next sync overwrites them.
- In somaari-plan, somaari-disk and somaari-trip, a push to `docs/**` on `main` runs `site-docs.yml`, which calls the somaari.in deploy hook (secret `SOMAARI_SITE_DEPLOY_HOOK`) so the site picks up new screenshots and demos.

## Development

```sh
uv venv
uv pip install pytest jsonschema ./python
.venv/bin/python -m pytest
```

Reinstall `./python` after editing `about/*.json`, `theme/` or the package. Tests check the installed copy against the source. The theme tests need `node`.

## Contributing

This is a personal project and doesn't accept pull requests; only collaborators can open them.
You're welcome to fork it and adapt it for yourself, and bug reports in
[Issues](https://github.com/ashwinkrpi/somaari-site/issues) are appreciated.
