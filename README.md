# fctc-site

The code-owned hub for [fctc.fun](https://fctc.fun) — the Filament Coffee
Track Club's landing page, plus the routing table and brand tokens for every
FCTC property on the domain. Replaces the old Framer apex.

Built with [Astro](https://astro.build), fully static. Client JS is limited to
the theme toggle, the scroll reveals, and the Easter eggs.

## Develop

```bash
npm install
npm run dev        # localhost:4321
npm run build      # static output in dist/
npm run preview    # serve dist/ locally
```

## How the domain works

This project owns `fctc.fun`. The landing page is served from here; every
other FCTC app stays its own Vercel project and is proxied in via external
rewrites in [`vercel.json`](vercel.json):

| Path | Goes to |
| --- | --- |
| `/` | this site |
| `/dashboard` | `fctc2025.cpd.dev` (cpdis/fctc2025) |
| `/2025wrapped` | `fctc2025.cpd.dev/wrapped` (path rename) |
| `/2026wrapped` | `fctc-wrapped-2026.vercel.app/2026wrapped` (the Wednesday lap, not in the menu until it is shared after 30 December 2026; built in cpdis/fctc-attendance, `prototypes/herdsman`) |
| `/cup` | `fctc-cup-2026.vercel.app/cup` |
| `/assets/*`, `/data/*`, `/fctc_logo.jpeg`, `/coffee.svg` | dashboard's root-namespace files (reserved) |

**Adding a page or app to the domain** = one rewrite entry in `vercel.json`
+ one entry in the `APPS` list in `src/layouts/Base.astro` (nav + footer).

**Reserved paths:** the hub must never emit files under `/assets` or `/data`
(Vercel serves the filesystem before rewrites, so a hub file there would
shadow the dashboard's). Astro keeps everything under `/_astro/`, so this is
only a concern for files added to `public/`.

### Route parity check

Before and after any deploy or DNS change, run the parity matrix against a
preview URL (or fctc.fun itself):

```bash
scripts/check-routes.sh https://<deployment-url>
```

It asserts every pre-existing URL (dashboard, wrapped deep links, cup,
reserved root assets) resolves identically through the hub's rewrites.

## Brand tokens

`src/styles/tokens.css` is the canonical token sheet for all FCTC
properties — "The Poster" system from the 2026-06 Claude Design pass
(`docs/plans/design_handoff_poster_redesign/`): espresso/crema base, pink
`#d75b77` as the hero color, Cup gold `#ffd23f`, sock-stripe ember/flame,
seafoam, pink-duotone photography, and Anton (display) + Archivo (body) +
Space Mono (labels). Square corners and hard offset shadows everywhere; no
soft radii. Light/dark via `data-theme` on `<html>` — saved choice beats OS
preference, set by a no-flash inline script in `src/layouts/Base.astro`
(which also gates all entrance motion on `js-anim` + reduced-motion).

## Easter eggs

All in `src/scripts/eggs/` (runtime styles in `src/styles/eggs.css`). The
site-wide ones load from `Base.astro`; the rest wire up in their pages. Every
moving egg respects `prefers-reduced-motion` via the `js-anim` gate, since the
global reduced-motion CSS doesn't reach rAF loops or `element.animate()`.

| Egg | Trigger | Where |
| --- | --- | --- |
| Cam on a stick | Tap **Surprise?** (5 fast taps: the crowd) | `cam.ts`, homepage |
| Tradition bursts | Tap a tradition | `fx.ts`, homepage |
| Cold Brew Neon + Run to Filament | ↑↑↓↓←→←→BA, or swipes + two taps on a phone | `konami.ts`, `neon.ts`, `game.ts` (lazy-loaded) |
| Magpie season | Scrolling, August–November | `magpie.ts` |
| Coffee's going cold | Switching tabs | `site.ts` |
| Console hello | Opening devtools | `site.ts` |
| Custom 404s | `/parkrun`, `/pb`, `/sleep-in`, `/cam`… | `src/pages/404.astro` |
| Date takeovers | Anzac Day, Sep 1 (Aaron), December | `dates.ts` |

Dates are Perth's. Preview any day with `?eggdate=YYYY-MM-DD` (e.g.
`/?eggdate=2026-09-01` for Aaron's birthday; any date in Aug–Nov also sends
the first magpie within a couple of seconds of scrolling). Cam's cutout is
`src/assets/eggs/cam-head.webp`, optimized at build time via `getImage()` in
`Base.astro` — keep egg assets out of `public/assets/` (reserved path).

## Assets

Full-res photo originals (and a 225MB video) live in `assets/`, which is
gitignored. Shipping copies are downscaled into `src/assets/photos/` and
optimized further by Astro at build time. `public/og.jpg` is the social
card, generated from the club-singlet photo.

## Deploy / cutover

Not yet deployed. The full cutover runbook (Vercel project, DNS flip from
Framer, Worker retirement, firewall) lives in
[`docs/plans/2026-06-10-001-feat-fctc-hub-site-plan.md`](docs/plans/2026-06-10-001-feat-fctc-hub-site-plan.md)
under U4/U5.
