# Hero-Adjacent Split Panel: Daily Panchanga Integration (somaari-site)

Goal: integrate the daily `somaari-panchanga` Telegram message into `https://somaari.in/` using the **Hero-Adjacent Split Panel** layout (a 60/40 split inside the Hero band, keeping `#apps`, `#explore`, and `#blog` full-width below).

Design reference: [mockup-2-hero-split-panel.html](file:///home/ashwin/.gemini/antigravity-cli/brain/7a3f81ee-1bbe-484a-8f26-200a06bd0019/mockup-2-hero-split-panel.html)

---

## Decisions

- **D1. Layout placement (Hero-only split):** Place the Panchanga card on the right side of the Hero band (`60/40` split on desktop, stacked below Hero actions on phones). Leave `#apps` (`.card-grid`), `Across Somaari` (`.explore-grid`), and `From the blog` (`.blog-band`) at full `72rem` width so app cards and demos never lose horizontal space.
- **D2. Preserve `explore.mjs` DOM contract:** `site/scripts/explore.mjs` (`appsFollowHero`) hides the redundant "Apps" tile from "Across Somaari" using `/<\/section>\s*<section class="apps\b[^>]*id="apps"/.test(pageHtml) && /<section class="hero\b/.test(pageHtml)`. Keep `<section class="hero" aria-labelledby="hero-heading">` as the outer element and put `<div class="container hero-split">` inside it so `</section>` still immediately precedes `<section class="apps" id="apps">`.
- **D3. Build-time HTML injection + scheduled daily rebuild (no external client fetch):**
  - `site/_headers` enforces `Content-Security-Policy: default-src 'self'; connect-src 'self' https://cloudflareinsights.com; script-src 'self' ...; style-src 'self'; img-src 'self';`.
  - To keep zero external runtime dependencies, zero third-party cookies/telemetry, and strict CSP compliance, fetch the daily Panchanga payload **at build time** in `scripts/build.mjs` (via a new `scripts/panchanga.mjs`, matching `scripts/explore.mjs`), inject it between `<!-- PANCHANGA -->` and `<!-- /PANCHANGA -->` in `index.html`, and trigger a scheduled daily rebuild right after the `05:30 IST` Telegram post.
  - Keep a `.cache/panchanga.json` fallback (mirroring `.cache/releases.json` in `scripts/build.mjs`) and a clean static fallback inside `site/index.html` so offline builds or temporary source outages never break deploys.
- **D4. No Telegram embed widget:** Do not embed `telegram.org` / `t.me` `<script>` or `<iframe>` widgets (blocked by `script-src`/`frame-src` CSP and conflicts with Somaari's "no analytics or telemetry" promise). Render native Somaari HTML styled as a Telegram message card with an inline SVG icon and plain outbound links (`rel="noopener"`).
- **D5. Theme-token-only CSS (`liquid-glass` safe):** Use only standard tokens from `common/theme/themes.css` and `site/shared.css` (`--card-bg`, `--page-bg`, `--line`, `--shadow`, `--card-radius`, `--accent`, `--accent-text`, `--muted`, `--subtle`, `--btn-radius`). Add `.panchanga-panel` to the `liquid-glass` `backdrop-filter` selector group in `site/style.css`, and explicitly keep `.hero-split` text left-aligned on desktop (`html[data-theme="liquid-glass"] .hero` currently sets `text-align: center`, which would center-align card copy if not scoped to `.hero-main` or overridden).
- **D6. Exclude transient daily data from Pagefind:** `scripts/build.mjs` (`searchable()`) adds `data-pagefind-body` to `<main>`. Add `data-pagefind-ignore` to `<aside class="panchanga-panel">` so daily Tithi/Nakshatra names do not pollute site search results for Somaari apps and docs.
- **D7. Full message inspection without leaving the page:** The `"Full message →"` link inside the panel can either link directly to the Telegram channel/message URL or open a lightweight native `<dialog>` (mirroring `.demo-dialog` in `site/index.html`) displaying the complete daily Telegram message (Samvatsara, Yoga, Karana, Yamaganda, Gulika) with a link to Telegram. Recommend `<dialog>` when `raw_text` is present, falling back to the Telegram link without JS.

---

## Findings from Current `somaari-site` Codebase

- `site/index.html`: `<section class="hero">` sits directly above `<section class="apps container" id="apps">`. All theme tokens are loaded from `/theme/themes.css` + `/shared.css` + `/style.css`.
- `site/scripts/build.mjs`:
  - `PUBLISH` array explicitly lists files/folders copied to `dist/`. Any new client script (e.g., `panchanga.js` if a `<dialog>` is added) must be added to `PUBLISH` and `site/scripts/asset-versions.mjs` (`ASSETS` array).
  - `exploreRow()` and `blogPosts()` already implement the marker-replacement pattern (`replaceMarker` / HTML comments) and `escapeHtml` from `site/scripts/partials.mjs`.
  - `.cache/` is used for `releases.json`; `npm run build` must succeed offline using cache/fallback.
- `site/scripts/check-shared.mjs` and `site/scripts/check-seo.mjs`: Validate header/footer parity and SEO tags across pages; homepage marker edits do not require new page entries unless a dedicated `/panchanga/` archive page is added later.
- `site/style.css`:
  - `.hero` sets `padding: 3rem 0 3rem;`.
  - `html[data-theme="liquid-glass"] .hero` sets `padding-top: 4rem; text-align: center;` and `.hero-actions { justify-content: center; }`.
  - All interactive links/buttons enforce `min-height: 44px` for touch targets.

---

## Data Contract (`panchanga.json`)

The build script expects a JSON document published by `somaari-panchanga` (for example, `https://panchanga.somaari.in/today.json` or a raw GitHub JSON file in the `somaari-panchanga` repo). Minimum schema:

```json
{
  "version": 1,
  "date_iso": "2026-12-18",
  "display_date": "Friday, 18 Dec 2026",
  "location": "Bengaluru",
  "samvatsara": "Parabhava",
  "masa": "Margashira",
  "paksha": "Shukla Paksha",
  "sunrise": "06:36",
  "sunset": "17:58",
  "tithi": "Navami (till 16:42), Dashami",
  "nakshatra": "Revati (till 21:15)",
  "yoga": "Parigha",
  "karana": "Kaulava",
  "abhijit_muhurta": "11:55 – 12:39",
  "rahu_kalam": "10:51 – 12:17",
  "yamaganda": "15:08 – 16:33",
  "gulika": "08:01 – 09:26",
  "posted_at_ist": "05:30 AM",
  "telegram_channel": "@somaari_panchanga",
  "telegram_url": "https://t.me/somaari_panchanga",
  "raw_text": "..."
}
```

**Staleness guard:** Compare `date_iso` against today's date in `Asia/Kolkata`. If `date_iso` is older than 1 day (e.g., feed failed to update), show a subtle `"Last synced <display_date>"` subtitle instead of `"Today in Bengaluru"` so visitors are never shown stale timings labeled as today.

---

## Tasks

### Stage 1: Feed Source & Configuration
- [ ] **[simple]** Decide and document the exact feed URL for `somaari-panchanga` (public JSON URL or repo path) and Telegram channel URL (`https://t.me/...`). Add `panchanga` entry (URL + Telegram channel link) to `site/network.json` so configuration lives alongside `sites` and `social`.
- [ ] **[simple]** Add `site/.cache/` gitignore check (verify `.cache` is already in `.gitignore`; if not, add `site/.cache/`).

### Stage 2: Build-Time Fetcher & Renderer (`site/scripts/`)
- [ ] **[moderate]** Create `site/scripts/panchanga.mjs`:
  - Fetch JSON with `AbortSignal.timeout(8000)` (same timeout pattern as `explore.mjs`).
  - Validate required fields (`date_iso`, `display_date`, `sunrise`, `sunset`, `tithi`, `nakshatra`, `rahu_kalam`).
  - Save successful responses to `site/.cache/panchanga.json`; on network failure or invalid payload, fall back to `.cache/panchanga.json`, and if no cache exists, keep the static fallback markup in `index.html` (warn only, never fail the build).
  - Format the Hero-Adjacent Split Panel HTML using `escapeHtml()` from `partials.mjs`, including `<time datetime="...">`, `.tg-bubble-wrap` message summary (5 compact rows: `Sunrise / Sunset`, `Tithi`, `Nakshatra`, `Abhijit Muhurta`, `Rahu Kalam`), channel footer, and Telegram link.
  - Detect stale `date_iso` relative to current `Asia/Kolkata` date and adjust the kicker label (`"Today in Bengaluru"` vs `"Latest · <date>"`).
- [ ] **[simple]** Wire `panchangaPanel()` into `site/scripts/build.mjs` (`main()`), replacing content between `<!-- PANCHANGA -->` and `<!-- /PANCHANGA -->` in `dist/index.html`, and log status (`panchanga: <date_iso> (live|cache|fallback)`).
- [ ] **[moderate]** Add unit tests (`site/scripts/panchanga.test.mjs` using `node:test`) covering: valid payload rendering, HTML escaping of untrusted strings, stale-date kicker fallback, and offline fallback when fetch throws.

### Stage 3: Hero-Adjacent Split Panel Markup & Styles (`site/index.html`, `site/style.css`)
- [ ] **[moderate]** Update `site/index.html` `<section class="hero" aria-labelledby="hero-heading">`:
  - Replace the single `<div class="container">` inside `<section class="hero">` with `<div class="container hero-split">`.
  - Wrap the existing `<h1>`, `.hero-sub`, and `.hero-actions` inside `<div class="hero-main">`, adding a secondary button `<a class="btn btn--secondary" href="https://t.me/..." rel="noopener">Join Panchanga channel</a>` beside `Explore apps`.
  - Add `<aside class="panchanga-panel" aria-labelledby="panchanga-heading" data-pagefind-ignore>` beside `.hero-main` containing `<!-- PANCHANGA --> ... <!-- /PANCHANGA -->` with a clean offline fallback message linking to the Telegram channel.
- [ ] **[moderate]** Add Hero-Adjacent Split Panel styles to `site/style.css`:
  - `.hero-split`: CSS Grid `grid-template-columns: minmax(0, 1.2fr) minmax(19rem, 0.9fr); gap: 2rem; align-items: center;` from `58rem` (`928px`) up; single column `1fr` below `58rem`.
  - `.panchanga-panel`: card surface (`--card-bg`, `--card-edge`, `--card-radius`, `--shadow`), internal `gap: 0.85rem`, `padding: 1.1rem`.
  - `.panchanga-kicker`, `.tg-pill` (inline Telegram SVG + timestamp), `.panchanga-date-row`, `.panchanga-title` (`id="panchanga-heading"`), `.panchanga-sub`.
  - `.tg-bubble-wrap`: tinted inner message box (`color-mix(in srgb, var(--page-bg) 22%, var(--card-bg))`, `1px solid var(--line)`, `border-radius: calc(var(--card-radius) * 0.75)`), `.tg-msg-meta`, `.tg-msg-lines`.
  - `.panchanga-foot`: `min-height: 44px` on the `"Full message →"` link for touch accessibility.
  - `liquid-glass` updates: add `.panchanga-panel` to the `backdrop-filter` glass selector block (`style.css` line 755); scope centered hero rules or set `.hero-split { text-align: left; }` at `min-width: 58rem` so the card rows stay crisp and readable while preserving centered mobile hero in `liquid-glass`.
- [ ] **[simple]** Run `node scripts/asset-versions.mjs` from `site/` so `?v=` query hashes on `style.css` update in every HTML file.

### Stage 4: Optional Full-Message Dialog (`panchanga.js`)
- [ ] **[moderate]** *(Optional if full message is shown on-site rather than linking straight to Telegram)*:
  - Render `<dialog class="demo-dialog" id="panchanga-dialog" aria-labelledby="panchanga-dialog-title">` in `index.html` (reusing `.demo-dialog` styling) populated at build time with `raw_text` plus Yamaganda & Gulika timings.
  - Add a tiny `site/panchanga.js` (~25 lines, progressive enhancement: `<a href="telegram_url">` becomes the dialog trigger when JS loads, or `<button>` opens it).
  - Register `panchanga.js` in `PUBLISH` (`scripts/build.mjs`) and `ASSETS` (`scripts/asset-versions.mjs`), then re-run `node scripts/asset-versions.mjs`.

### Stage 5: Daily Scheduled Refresh & QA
- [ ] **[moderate]** Add `.github/workflows/panchanga-refresh.yml` (mirroring `docs-refresh.yml`):
  - `schedule` cron at `10 0 * * *` (`00:10 UTC` = `05:40 IST`, shortly after the `05:30 IST` Telegram broadcast) + `workflow_dispatch`.
  - Triggers Cloudflare Pages deploy hook (or builds & deploys `site/` via Wrangler) so `somaari.in` reflects each morning's message automatically.
- [ ] **[simple]** Run `npm run build` and `npm run check` in `site/` (checks shared header/footer, SEO tags, asset versions, links, network config). Run `node --test scripts/panchanga.test.mjs`.
- [ ] **[manual]** Preview locally with `python3 scripts/demo/serve.py 8000` (applies `_headers` CSP) and inspect in Chromium across:
  - Desktop (`1440×900`) and phone (`360×800`) — verify zero horizontal overflow and clean Hero-to-Apps rhythm.
  - All 4 themes: `?theme=rangoli`, `?theme=monsoon`, `?theme=graphite`, `?theme=liquid-glass`.
  - Search page (`/search/`): verify searching for a Tithi name does **not** return noise if `data-pagefind-ignore` is set.
