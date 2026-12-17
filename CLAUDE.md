# AnonScore — repo guide

Free, client-side Bitcoin & Lightning privacy audit. Single-page app, no backend.
Deployed on Cloudflare Pages (static hosting; see `_headers`).

## Architecture

- **`src/`** — the source of truth. The app is split into modules (scoring,
  client, codecs, UI panels, share/plan). They share one script scope: no
  `import`/`export` between them. `build.mjs` concatenates `MODULES` in order,
  then Babel-compiles that script. Edit the module that owns the behavior.
- **`anonscore.js`** — AUTO-GENERATED from `src/`. Do not edit by hand.
  This is what the browser actually loads. Plain JS (classic React runtime), so
  there is **no in-browser Babel** — the page is fast.
- **`index.html`** — loads the self-hosted vendor scripts + `anonscore.js`, all
  deferred. Fonts via a preconnected `<link>`.
- **`vendor/`** — self-hosted React, ReactDOM, canvas-confetti, dom-to-image-more.
  No third-party CDN requests at runtime (faster, more robust, better privacy).
  Versions tracked in `vendor/VERSIONS.txt`.
- **`_headers`** — Cloudflare security headers + CSP (`script-src 'self'`) + caching.

## Build (required after editing src/)

```
npm install      # once
npm run build    # regenerates anonscore.js from src/
```

A GitHub Action (`.github/workflows/build.yml`) also rebuilds and commits
`anonscore.js` automatically on feature-branch pushes, so PRs into `main`
always carry a fresh build. Still, run `npm run build` locally before
committing so what you push is correct.

## Verify before committing

Open `index.html` via any static server and confirm the app mounts with no
console errors, then run a demo scan. The compiled `anonscore.js` must be in
sync with `src/`. Run the full suite with `npm test` (build invariants
+ headless-browser smoke + a11y; the same suite CI runs).

## Ship / pipeline (fully automated)

- **Never push to `main`** — it is not branch-protected (no protection rule, no
  rulesets), so GitHub will not stop a direct push. Work on a `claude/*` branch,
  open a PR.
- **Auto-merge is off**: `.github/workflows/auto-merge.yml` is still in the repo, but
  the "Auto-merge claude PRs" workflow is disabled in Actions (last run 2026-12-10).
  Nothing merges by itself: open the PR and Nav merges it. If the workflow is ever
  turned back on, it merges a `claude/*` PR only after the `test` check passes and a
  human who is not the author has approved it, and never one that touches the test
  suite, the build or CI. Cloudflare Pages deploys from `main`.
- Don't hand-edit `anonscore.js`; CI rebuilds it. Commit the rebuilt `anonscore.js`
  so the diff is correct. (`sw.js` is no longer touched by the build — it uses
  stale-while-revalidate, so there's no per-build cache hash to stamp or conflict on.)

## Conventions & invariants (the test suite enforces most of these)

- **Zero third-party runtime requests.** Everything self-hosted under `vendor/`
  (incl. fonts). No CDNs. For imagery use **inline SVG**, never external/CDN
  images (CSP is `img-src 'self' data: blob:`; big rasters would also hurt FCP).
- **Strict CSP** (`script-src 'self'`, no `unsafe-eval`/`unsafe-inline`). No
  inline `<script>`, no `eval`, no in-browser Babel.
- **Styling**: inline style objects + the `T` design-token color object. Dark
  cyberpunk Bitcoin aesthetic. No CSS framework (Tailwind CDN was removed).
- **Accessibility**: keep axe critical/serious at 0 — landmarks, labels on icon
  buttons, `T.textDim`/`T.textMid` are tuned to clear WCAG AA contrast.
- **No auto-firing UX.** Nothing should scan / navigate / pop up without the user
  asking (an auto-demo was removed in PR #17 for exactly this reason).
- **PWA**: `sw.js` precaches everything for offline and serves stale-while-revalidate; the cache key is a manual version (bump only when the precache list changes).

## Page routing (query params, parsed in `App`)

- `?scan=<addr>` — pre-fills a scan (shows a confirm prompt; never auto-fires).
- `?page=coach` — Privacy Coach waitlist · `?page=wallets` — wallet directory.
- `?case=<id|slug>` — opens a specific case file (also in `sitemap.xml`).
- `?lang=es` — Spanish. i18n via the `STRINGS` map + `t()`; English is the
  default and the fallback, so partial locales degrade gracefully.

## This repo is public — and that's the point

AnonScore is open and meant to be fully trusted: open source, no tracking, and
its funding model is disclosed to users right on the site ("How we're paid for").
There are no secrets here.

So this isn't about hiding anything — it's about keeping the repo *useful*. What
belongs here: the code, and engineering docs that help someone run or contribute
to it (this file, `README.md`). What doesn't: the operator's day-to-day planning
scratch — rough roadmaps, revenue projections, growth to-dos. Not because it's
secret, but because it goes stale fast, isn't useful to contributors, and reads
like internal notes rather than a shipped product. The operator keeps that in
their own working space; ask them for it if a task needs it. Write everything
here plainly, the way you'd say it to a user's face.
