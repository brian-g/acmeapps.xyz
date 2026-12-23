# Todo

## Bootstrap Eleventy site (2026-09-05) — complete

- [x] Install Node (`brew install node` → v26.8.1, npm 11.19.0)
- [x] `package.json` — ESM, single dev dependency `@11ty/eleventy` ^3.1.6
- [x] `eleventy.config.js` — src/_site dirs, passthrough copy, njk for md+html
- [x] `src/_data/site.js` — title, description, url, author, nav
- [x] `src/_includes/base.njk` — layout with head meta, nav, skip link, footer
- [x] `src/assets/css/main.css` — tokens, dark mode, fluid type, no build step
- [x] Pages: `index.njk`, `about.md`, `404.njk`
- [x] `src/public/` — `_headers`, `robots.txt`
- [x] `.gitignore`, `.node-version`, `README.md`
- [x] Verify: build exits 0, all expected files emitted
- [x] Verify: no unrendered `{{ }}` / `{% %}` in output, site data interpolated
- [x] Verify: dev server returns 200 for `/`, `/about/`, `/assets/css/main.css`, `/404.html`

## Review

Scaffold is intentionally minimal — one dependency, one layout, one stylesheet.
Nunjucks ships inside Eleventy 3, so no separate template package was needed.

Verified end to end rather than assumed: the build emits
`index.html`, `about/index.html`, `404.html`, `assets/css/main.css`, `_headers`,
`robots.txt`; a grep across the output confirms every template expression
rendered (title, nav with `aria-current`, canonical URL, footer year, mailto
link from site data); the dev server answered 200 on all four routes.

Deliberately deferred: blog/collections, RSS, sitemap, image optimization,
syntax highlighting, `@11ty/eleventy-navigation`. All additive against this base.

No git commit was made — left for you.

## Home page: coyote + coming-soon apps (2026-09-05) — complete

- [x] Rewrite `src/index.njk`: coyote hero, "Coming soon" list, contact line
- [x] Coyote as inline SVG — no JS, no image asset, no extra request
- [x] All styling added to `src/assets/css/main.css` (no inline `style=`, no `<style>`)
- [x] New tokens `--moon` / `--ink` with light + dark values
- [x] Verify: build exits 0, no unrendered `{{ }}` / `{% %}` in output
- [x] Verify: zero `<script>` / `onclick` / `javascript:` in `_site/`
- [x] Verify: rendered screenshots in light and dark mode

### Review

The coyote went through five iterations, each one rendered and looked at rather
than assumed. A full seated body silhouette never resolved — legs vanished into
the torso mass and the head read as a three-spike crown, confirmed with a
colour-coded wireframe render. Switched to a head-in-profile mark against a full
moon, which reads instantly at hero size and works as a logo later.

No JavaScript anywhere. The two app cards are a plain `ul`; the "Coming soon"
badge is CSS on a `p`. Silhouette colour comes from `--ink`, so it inverts to a
pale coyote on dark backgrounds; the eye, nostril and mouth are knocked out with
`--bg` and follow along.

Deliberately not done: per-app detail pages, an email capture form (would need a
backend), favicon/OG image. App descriptions are placeholder copy — replace them
with real positioning when the apps firm up.


## Cloudflare setup audit (2026-09-05) — partial

Audited the live zone and Pages project rather than assuming the README matched
reality. The Pages project already existed and had deployed `main` twice
successfully; the gaps were in the zone around it.

- [x] `www.acmeapps.xyz` — was a proxied CNAME to `parkingpage.namecheap.com`
      left over from the registrar, serving **HTTP 525**. Retargeted to
      `acmeapps-xyz.pages.dev` and added a dynamic redirect rule
      (`http.host eq "www.acmeapps.xyz"` → 301 to the apex, query preserved)
- [x] Turned off Cloudflare's managed `robots.txt`, which was prepending ~1.8 KB
      of AI-crawler `Disallow` rules and `ai-train=no` ahead of our own file
- [x] Pages build command `npx @11ty/eleventy` → `npm run build`, matching README
- [x] Verify: `www` 301s to apex with path and query intact; apex still 200 with
      `_headers` applied; assets still `immutable`; unknown paths still 404;
      `robots.txt` back to its own 23 bytes
- [ ] **Blocked** — zone TLS settings. `min_tls_version` is still `1.0`,
      `always_use_https` is `off`, and SSL mode is `Full` rather than
      `Full (strict)`. `PATCH /zones/{zone}/settings/{id}` was refused by the
      local permission classifier; needs either a Bash permission rule or a
      change in the dashboard under SSL/TLS → Edge Certificates
- [x] Added a DMARC record: `_dmarc` TXT
      `v=DMARC1; p=none; rua=mailto:hello@acmeapps.xyz; fo=1`. Monitoring only —
      `p=none` enforces nothing, so it cannot affect delivery of the existing
      Namecheap forwarding. Aggregate reports go to the domain's own address, so
      no external authorisation record is needed. Verified resolving via both
      Cloudflare and Google DNS, with SPF and all five MX records intact.

HSTS was deliberately left off.

## Next

- [ ] Decide the content model (app pages? blog?) and add collections
- [ ] Add favicon + social/OG image

## Modernize home page (2026-09-24) — complete

- [x] Hero: full-bleed coyote photo (Unsplash, Joshua Wilking) with overlay text;
      WebP + JPEG at 1200/2400w via `<picture>`, credit in footer
- [x] Layout: widen `--wrap` 42rem → ~72rem; keep prose pages at a readable measure
- [x] Apps grid: `auto-fill, minmax(18rem, 1fr)` → 1/2/3 columns by width
- [x] Fix invalid markup: `<a>` directly inside `<ul>` around Cyclometer card
- [x] Icons: Cyclometer (its favicon.svg), DockClockX (BlackClock512.png → WebP),
      new RADAR.speed SVG icon
- [x] Move SVG coyote-moon mark into the header as the logo
- [x] Verify: build, markup check, Firefox screenshots at desktop/tablet/phone, light+dark

### Review

- `.page` is now a named-column grid (`full` / `content`), so the hero bleeds
  edge to edge without `100vw` overflow tricks; running text in plain pages is
  still capped at `--measure` (42rem).
- Hero is WebP only (1200w 87 KB, 2400w 235 KB), from the 6000px original.
  Every current browser supports WebP, so no JPEG fallback was kept.
- Only Cyclometer links out, so only its card is clickable as a whole
  (stretched `::after`) and lifts on hover.
- Fixed copy typos while moving markup: "spped", "let's", "NeXTStep",
  "have nice visual clock".
- Screenshots: headless Firefox fails in the sandbox (no framebuffer), so a
  small WKWebView snapshot script (in the scratchpad, not the repo) captured
  1440/820/390 widths in light and dark.

## New logo: wordmark header + app icon favicon (2026-09-25) — complete

- [x] Export "Wordmark / Primary" and "App Icon / Ink 512" frames from `assets/ACME Apps Logo.sketch` via sketchtool
- [x] `src/_includes/wordmark.njk` — inline SVG of the full 934×412 frame (clear space kept), ink as `currentColor`, red fixed
- [x] Header uses the wordmark; `--brand-ink` token (#1a1446 light, #ecebe7 dark)
- [x] Frame sized 3.25rem with negative block margin so clear space replaces header padding — header height unchanged
- [x] `favicon.svg`, `favicon.ico` (16+32), `apple-touch-icon.png` (180, square, no rounded corners) in `src/public`
- [x] Removed the coyote mark (`coyote.njk`, `.coyote*` CSS, `--moon`/`--ink`) — header was its only use
- [x] Verify: build exits 0; WKWebView snapshots light/dark at 1100px and 360px; header height matches main

## Review

"ACME" caps render ~28px tall vs ~30px for the old coyote. The "APPS" line is ~3px
tall at header size — legible only as texture. A header-specific lockup would fix that.

## Hero: full logo in white (2026-09-25) — complete

- [x] Hero `<h1>` renders `wordmark.njk` (white via `currentColor`; red kept); accessible name stays "Acme Apps"
- [x] Width `clamp(12rem, …, 19.2rem)` (80% of first pass); left clear space pulled into the gutter so the "A" aligns with the text
- [x] Verify: build exits 0; snapshots at 1100px light and 360px dark

## Home: iOS large-title header (2026-09-26) — complete

- [x] Clear header over the hero at scroll 0: no material, no wordmark, white nav
- [x] Registered `--collapse` (0→1) driven by the hero wordmark's view timeline,
      inset by the header so it tracks the logo sliding *under the bar*
- [x] Bar material and nav ink arrive in the first 40% of the slide; small
      wordmark fades/rises in over the second half
- [x] Replace `.hero { top: -50px }` with `margin-block-start: -var(--header-h)`
      (the old offset fell ~10px short, leaving a cream strip above the photo)
- [x] `.hero` `overflow: hidden` → `clip` so it isn't a scroll container
- [x] Top scrim on the hero so white nav reads over the bright sky
- [x] Verify: `--collapse` reads 0 until the logo reaches the bar, 1 one logo-height
      later; screenshots at 390 and 1280 wide, light and dark; About page unchanged
- [x] Verify: still zero `<script>` in `_site/index.html`

### Review

Pure CSS (scroll-driven animations + `timeline-scope`), gated by `@supports`.
Browsers without support — and every page other than home — rest at
`--collapse: 1`, the original solid bar. The header border became a 1px
`box-shadow` so the bar height is exactly `--header-h`.

Side effect: removing the `top: -50px` hack also removes the ~50px of dead space
it left under the hero, so "Coming soon" sits closer to the photo.

Not verifiable here: `backdrop-filter` blur. WKWebView snapshots don't render it
(checked against the untouched original CSS), so check the blur in real Safari.

## Sitemap (2026-10-04) — complete

- [x] `src/sitemap.njk` → `/sitemap.xml`, built from `collections.all`
- [x] `robots.txt` — `Sitemap:` line pointing at the absolute URL
- [x] Verify: build exits 0, `xmllint` validates, lists `/` and `/about/` only (404 excluded)

No `<lastmod>`: Eleventy's default page date is file creation time, which a
fresh CI clone resets, and Google ignores lastmod it finds inaccurate.

## Acme Radar + Acme Ride app pages (2026-10-04) — complete

Source for Ride: `CyclometerAI/docs/src` (`index.njk`, `privacy-policy/index.njk`,
hero photo by Viktor Bystrov). Source for the Radar policy: `RADAR.Speed/docs/DESIGN.md`.

- [x] Rename RADAR.speed → **Acme Radar** (home card, meta description, icon file `radar-speed.svg` → `radar.svg`)
- [x] `src/radar/index.njk` → `/radar/` — icon, name, short pitch, "Coming soon", features (live speeds of approaching vehicles, per-vehicle peak, Varia RTL515/RCT715, not a legal radar gun)
- [x] `src/radar/privacy.md` → `/radar/privacy/` — Bluetooth only, radar ID stored on device, no account, no network, no analytics
- [x] `src/ride/index.njk` → `/ride/` — **Acme Ride**, subtitle "Cycling Dashboard"; port Cyclometer's two feature sections + photo (WebP, credited)
- [x] `src/ride/privacy.md` → `/ride/privacy/` — Cyclometer policy text with the name changed
- [x] Shared `app.njk` layout (icon, name, subtitle, badge, privacy link) + CSS in `main.css`
- [x] Home: Cyclometer card → Acme Ride linking to `/ride/`; Radar card links to `/radar/`
- [x] Verify: build exits 0, sitemap lists the 4 new URLs, no stray "Cyclometer"/"RADAR.speed" in `_site/`, snapshots light/dark at 390 + 1280

### Review

- App data lives in directory data files (`src/ride/ride.json`, `src/radar/radar.json`),
  so each landing page and its privacy policy share one `app` object.
- `app.njk` renders the full-bleed `.hero` when the app has a photo (Ride) and a
  plain intro when it doesn't (Radar). Because Ride's hero has an `h1`, the home
  page's large-title header collapse applies there too, with no extra CSS.
- `.app__badge` split into `.badge` (the pill) and `.app__badge` (card positioning)
  so the app pages can reuse the pill.
- Ride photo is WebP re-encoded from Cyclometer's 2400w JPEG: 95 KB / 293 KB.
- Ride policy is Cyclometer's text with the name swapped, plus a contact line.
  Its "Last updated" date is still August 21, 2026. The Radar policy is new, drafted
  from `RADAR.Speed/docs/DESIGN.md` and the app's code (CoreBluetooth only, no
  network, location, or Health).
- URLs are `/ride/` and `/radar/`, matching `/about/`; Cloudflare Pages redirects
  `/radar` → `/radar/`.
- Verified: build exits 0; sitemap lists all 4 new URLs and passes `xmllint`; no
  "Cyclometer"/"RADAR.speed" left in `_site/`; no `<script>`; WKWebView snapshots of
  Ride (1280 light, 390 dark), Radar (1280 dark), home cards, and Radar privacy.

Follow-ups: the in-app policy in CyclometerAI still says "Cyclometer", and
cyclometer.app is no longer linked from here.

## Radar: hero photo (2026-10-04) — complete

- [x] Unsplash photo by Jeremy Bishop (`TcVXFVJpTWE`, Unsplash License): a classic
      car coming head-on down a country road, which is the radar's view of traffic
- [x] Original 6000×4000 kept in `assets/jeremy-bishop.jpg`, like the coyote's
- [x] `radar-1200.webp` (57 KB) / `radar-2400.webp` (191 KB)
- [x] Photo width/height moved into the app data (Ride is 16:9, Radar 3:2);
      hero gets `hero--{{ page.fileSlug }}` for a per-photo `object-position`
- [x] Verify: build exits 0; snapshots at 1280 light and 390 dark; Ride unchanged

On phones the title sits over the car. It stays readable because the car is dark
and the scrim covers it. Ride has the same overlap with its rider.

## About page: headshot + copy (2026-10-19) — complete

- [x] Headshot: original 1254² PNG (2.3 MB) kept in `assets/headshot.png`;
      `headshot-320.webp` (9.5 KB) / `headshot-640.webp` (34 KB), shown at 10rem
      (7.5rem on phones), circular, floated with `shape-outside: circle()`
- [x] Copy rewritten in first person from brian.glaeske.us + LinkedIn (public
      view only: location, patent, Startup Weekend; rest is behind login)
- [x] Page wrapped in `<article class="prose">` so floats work (grid items don't wrap text)
- [x] Verify: build exits 0, smoke.sh OK, snapshots at 1280 light and 390 dark

## Acme Ride support pages (2026-11-18) — complete

Source: read-only review of `../CyclometerAI` (branch `fix/585-pairing-scan-connections`;
its uncommitted pairing-scan change is deliberately not documented).

- [x] `rideSupport` collection (glob, sorted by `order`) in `eleventy.config.js`
- [x] `src/ride/support/support.json` (layout + category order), `support.njk` layout, hub `index.njk`
- [x] 16 articles under `src/ride/support/` (text only; screenshots to be automated later)
- [x] CSS: hub topic list, `.prose table`, step-list spacing
- [x] Support link on the Ride landing page
- [x] `ride/privacy.md`: Always → When In Use; `updated` 2026-11-18
- [x] `ride/index.njk`: route copy → import-only
- [x] `smoke.sh`: support routes + screenshots
- [x] Verify: build, no unrendered tags, sitemap + xmllint, hub links resolve, smoke, snapshots light/dark

### Review

- Hub at `/ride/support/` groups the 16 articles by the categories in
  `support.json`. The `rideSupport` collection is sorted by each article's `order`,
  so adding an article is one new `.md` file.
- `<title>` gains an optional `titleSuffix` (e.g. "Pair a sensor · Acme Ride Support · Acme Apps").
- Every UI label was checked against the CyclometerAI source. Three claims were
  corrected after checking the code:
  - Turn alerts come only from GPX cues; the app has no turns derived from route shape.
  - Speed returns to the sensor automatically after a GPS fallback.
  - The Route Elevation widget shows your position on the profile.
- Markdown headings have no `id`s (no markdown-it-anchor), so articles link to
  pages, not sections.
- Privacy policy: "Always" corrected to While Using the App. Also added the
  one-off location read on the Routes map, which the policy didn't mention.
- Verified:
  - build exits 0, with no unrendered tags;
  - no broken internal links across `_site`;
  - sitemap lists all 17 URLs and passes `xmllint`;
  - `smoke.sh` OK (now checks every article);
  - snapshots of the hub (1280), the dashboard article (390, light and dark),
    and the tables at 390.
- Not verified: the Files app folder name ("On My iPhone → Acme Ride → Rides")
  needs a device check.

## Acme Ride: document Strava integration (2026-11-29) — complete

Source of truth: CyclometerAI `main` @ 7c43c0b. Start-sheet Strava picker (#636, S05.2) is
uncommitted in the app repo; documented anyway (decided at check-in: assume it ships with Strava).

- [x] `src/ride/index.njk`: add a "Strava" feature item (routes, choose-to-upload, segment PRs)
- [x] `support/load-a-route.md`: intro + description mention Strava; new "Ride a Strava route"
      section (Local | Strava, live list, 7-day cache, View on Strava, no weather/wind); link to Strava article(s)
- [x] Strava support section (structure per check-in): connect + permissions, uploads (Sync To,
      statuses, duplicates, Synced To, Sync swipe), routes, segments, disconnect / revoke / new iPhone, what's shared
- [x] `support/ride-history-and-export.md`: link "upload to Strava" line to the new article
- [x] `src/ride/privacy.md`: Strava framed as the rider's choice; what's sent/read/stored; token service; bump `updated`
- [x] Verify: build, no unrendered tags, internal links resolve, screenshots light/dark (phone)

Flag to app repo (not this task): disconnect alert says "Cyclometer" (AccountsFeature.swift:173-187).

### Review

Check-in decisions: new "Strava" support section (4 articles), Strava routes live in Load a route,
document the #636 picker, keep the marketing "no backend" wording.

New: `connect-strava`, `upload-rides-to-strava`, `strava-segments`, `disconnect-strava` (category Strava,
between Riding and Your data). Edited: ride `index.njk` (Strava item), `load-a-route`, `record-a-ride`
(Sync To step), `ride-history-and-export`, support index description, `privacy.md` (Strava paragraphs,
Apple Health now conditional on Sync To, updated 2026-11-29).

Verified: build clean; all 8 pages emitted; no unrendered tags; every internal `/ride/` link resolves;
`#strava-routes` anchor present; Strava section lists 4 articles; sitemap has them; smoke.sh OK; phone
screenshots of support index, Load a route (dark), upload status table, ride page read correctly.

Facts trace to CyclometerAI main @ 7c43c0b plus the #636 working tree. Not stated because unverified:
Strava activity visibility default, whether starred routes appear. Revisit if #636 changes its strings.

## Ride page: feature list additions (2026-12-23) — complete

- [x] Move "Readable in full sun" to the end of the feature list
- [x] Add "Detailed metrics while you ride", "Over 20 dashboard widgets" (22 in the app's widget registry), "Detailed after-ride metrics", "Dark mode"
- [x] Official "Powered by Strava" mark (Strava API logo pack 1.2): orange in light, white in dark via `<picture>`
- [x] Verify: smoke.sh OK; light/dark desktop and dark mobile screenshots checked

### Review

Copy is drawn from the support docs and the app's widget/ride-detail code, so every claim matches shipped behaviour.
12 items lay out as 3 full rows of 4 on desktop. Logo files are unmodified, only scaled with CSS.

## Ride page: screenshot feature sections (2026-12-23) — complete

- [x] Export "Mockup 2–5 en" from CyclometerDesign `assets/app-store/screenshots.sketch` (sketchtool), encode 400w/800w WebP (`cwebp -q 80`)
- [x] `src/_includes/showcase.njk` macro (call block for body copy), lazy-loaded phone with srcset
- [x] Ride page: 4 showcases (metrics, after-ride, dark mode, weather), then "And more" grid of 6, then Private by design
- [x] CSS `.showcase`: stacked on mobile, side by side ≥48rem, phone alternates via `:nth-child(even of .showcase)`
- [x] Verify: build OK, smoke.sh OK, 4 showcases in output, all new imgs have alt + width/height, desktop light/dark + mobile screenshots checked

### Review

New images total ~500 KB at 800w (21–94 KB each), in line with the hero phone, and lazy-loaded.
Radar and turn-by-turn stay in the grid until there are screenshots for them; a new section is one
`{% call showcase(...) %}` plus one export. Known nit: the "And more" grid is 4 + 2 at desktop width.
