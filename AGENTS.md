# AGENTS.md

Shared rules for Claude and Grok Bot in this repository. When a command, path, or convention changes, update this file in the same change.

## What the app is

AnonScore scores Bitcoin address privacy in the browser, and it also scores a Lightning node pubkey. The heuristics, the score, and the fix plan run in the page. There is no application server behind the score.

Chain lookups go to a public explorer (blockstream.info or mempool.space). By default the page sends them through the Cloudflare Worker in `workers/relay/`. That worker forwards a new GET and has no storage bindings. The optional Privacy Assistant calls the Cloudflare Worker in `workers/ai/`, which builds its own system prompt, forwards the analysis context the consent gate shows (not the scanned address), and stores a 24-hour rate-limit counter.

The site is the static files `index.html`, `sw.js`, and the built `anonscore.js`. Cloudflare Pages publishes them from `main`. The live site is <https://anonscore.com>. The relay the page calls is `https://anonscore-relay.netassetpremium.workers.dev` (`RELAY_URL` in `src/client/relay.jsx`).

## Setup, test, build, and deploy

GitHub Actions pin Node 22 (`node-version: 22` in `.github/workflows/test.yml`, `build.yml`, `deploy-workers.yml`, and `smoke-live.yml`). `package.json` has no `engines` field, and there is no `.nvmrc`. The commands below were run with Node v22.24.0 and npm 10.9.9.

Verified here, in this order:

```bash
npm install
npx playwright install --with-deps chromium
npm test
npm run build
```

- `npm install` finished (`added 50 packages, and audited 51 packages`, `found 0 vulnerabilities`) and left `package-lock.json` unchanged.
- `npx playwright install --with-deps chromium` finished. `npm test` launches that Chromium. The Test workflow runs the same install.
- `npm test` (`node scripts/test.mjs`) exited 0 and printed `✓ All checks passed`. It covers build invariants, relay and AI worker unit tests, a local static server, headless-browser smoke, engine checks against the built bundle, and axe accessibility.
- `npm run build` (`node build.mjs`) finished. `anonscore.js` stayed identical to the committed file (`git hash-object` matched `HEAD:anonscore.js`).

`package.json` also has `npm run smoke:live` and `npm run fetch-fonts`. Neither was run here. `smoke:live` is the failing check in [Known issues](#known-issues). `fetch-fonts` (`scripts/fetch-fonts.mjs`) re-fetches the self-hosted font files.

### What CI runs

**Test** (`.github/workflows/test.yml`) runs on every pull request to `main` and on pushes to `main`. On Node 22 it runs `npm install`, `npx playwright install --with-deps chromium`, `npm run build`, a check that `anonscore.js` and `sw.js` are unchanged, then `npm test`.

**Build anonscore.js** (`.github/workflows/build.yml`) runs on pushes to branches other than `main` when `src/**` or `build.mjs` changes. On Node 22 it runs `npm install` and `npm run build`, and commits `anonscore.js` when the build changed it.

### Deploy

No deploy command was run. Deploys publish production.

Cloudflare Pages publishes the static site from `main`. `package.json` has no Pages deploy script. `smoke-live.yml` and `deploy-workers.yml` wait on a push to `main` so that Pages publish can finish before the live smoke.

Workers deploy from `.github/workflows/deploy-workers.yml`:

- A push to `main` that changes `workers/relay/**` or `workers/ai/**` deploys the workers whose files changed. Actions → Deploy workers → Run workflow can deploy `relay`, `ai`, or `both`.
- The workflow runs the same install, Playwright, build, and `npm test` steps as Test, then Wrangler `deploy` (`workers/relay` or `workers/ai`). Deploys run only from `refs/heads/main`.
- Repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` have to be set or the job stops in **Require Cloudflare credentials**.
- The AI job skips the deploy, and stays green, while `workers/ai/wrangler.toml` still has `id = "<your-kv-namespace-id>"` and the repository variable or secret `AI_KV_NAMESPACE_ID` is unset. `ANTHROPIC_API_KEY` and `IP_HASH_SALT` are Worker secrets set with `wrangler secret put`. The workflow does not upload them.
- After a successful relay deploy, the same workflow runs `npm run smoke:live`.

**Live smoke** (`.github/workflows/smoke-live.yml`) runs `npm run smoke:live` on the cron `17 6 * * *`, on `workflow_dispatch`, and on pushes to `main`. It is failing. See [Known issues](#known-issues).

## Repo layout and conventions

`src/` is the source of truth. `build.mjs` concatenates the 39 modules in the `MODULES` array, then Babel-compiles them to `anonscore.js` with the classic React runtime (`React.createElement`). The modules share one script scope. They do not `import` or `export` each other. A name defined in an earlier module is visible to later ones. Keep `MODULES` in its current order.

Do not hand-edit `anonscore.js`. Run `npm run build` and commit the result when `src/` changes. `build.mjs` does not rewrite `sw.js`. The service worker precache name is the manual `anonscore-v4` in `sw.js`; bump it only when the precache list changes.

| Path | Role |
|---|---|
| `src/theme.jsx` | Global CSS and the `T` color tokens. UI uses inline style objects plus `T`. |
| `src/copy.jsx` | Landing facts, `FUNDING`, `NEWSLETTER`, coach copy. |
| `src/i18n.jsx` | `STRINGS` and `t()`. English is the default and the fallback. `?lang=es` selects Spanish. |
| `src/catalog/` | Tool and affiliate URLs (`tools.jsx`), wallet directory (`wallets.jsx`), case files (`cases.jsx`). |
| `src/client/` | Relay toggle, explorer choice, address fetch. |
| `src/scoring/` | Bitcoin engine, Lightning score, cluster and poisoning, verdict copy. |
| `src/ui/` | Pages and panels. |
| `src/app.jsx` | Shell, query-param routing, mount. |
| `workers/relay/worker.js` | Explorer relay and its path allowlist. |
| `workers/ai/worker.js` | Optional assistant. |
| `scripts/test.mjs` | The `npm test` suite. |
| `scripts/smoke-live.mjs` | Live relay and site checks. Not part of `npm test`. |
| `vendor/` | Self-hosted React, ReactDOM, canvas-confetti, dom-to-image-more, and fonts. |
| `_headers` | Cloudflare security headers, CSP (`script-src 'self'`), cache rules. |

There is no ESLint or Prettier config. Match the surrounding file: two-space indent, semicolons, and the existing comment style.

Routing is query params parsed in `src/app.jsx`: `?scan=` (confirm prompt; the scan does not start by itself), `?case=<id|slug>`, and `?page=` of `coach`, `wallets`, `inspector`, `xpub`, `cases`, or `methodology`.

Runtime scripts, fonts, and images stay self-hosted. `index.html` has no executable inline script. Outbound calls are the explorer (direct or through the relay) and, after consent, the AI worker.

The test suite fails the build when a public claim drifts from the code (localStorage keys documented in `README.md`, CSP `connect-src` covering `RELAY_URL`, guarantee labels, the "11 checks" scanning line). axe critical and serious violations must stay at 0. `T.textDim` and `T.textMid` are set to clear WCAG AA.

## Collaboration protocol

- Claude works on `claude/` branches. Grok Bot works on `grok/` branches. Each reviews the other's pull requests.
- Requests go through issues or PR review comments labeled `for-claude` or `for-grok`. Say what is wrong, where, and how to verify the fix. A fix PR links back to the issue.
- Every review ends with one verdict line: `Verdict: approve`, `Verdict: request changes`, or `Verdict: needs Nav`.
- Loop limit: after two back-and-forth rounds on the same PR without agreement, stop and label it `needs-nav`.
- No agent merges any PR. Nav (GitHub `netasset`) merges everything. The "Auto-merge claude PRs" workflow (`.github/workflows/auto-merge.yml`) is disabled in GitHub Actions (`disabled_manually`) and must stay disabled.
- Never claim tests pass without running them. Never invent data, APIs, or features.
- Keep this file current when commands or conventions change.

`main` is protected. Open a pull request. Do not push to `main`.

## Known issues

**Live smoke fails on transaction and history paths.** The Live smoke workflow is failing. The run on 2026-12-10 ([run 48664290491](https://github.com/netasset/anonscore/actions/runs/48664290491)) got HTTP 404 `{"error":"not found"}` from `https://anonscore-relay.netassetpremium.workers.dev` for:

- `/btc/tx/<txid>`
- `/btc/tx/<txid>/outspends`
- `/btc/address/<addr>/txs/chain/<cursor>`
- the same three paths under `/btcm/`

That is 8 failed checks: each shape on `/btc` and `/btcm`, with `/txs/chain` hit twice (the genesis txid and the page cursor from `/txs`). Address summary, `/utxo`, `/txs`, the Lightning node lookup, malformed-txid rejection, and the site bundle hash passed in that run. `npm run smoke:live` was not re-run for this change.

The smoke script and the source allowlist agree. `scripts/smoke-live.mjs` requests those paths, and `ALLOW` in `workers/relay/worker.js` matches them (`/btcm?/tx/<64 hex>`, `/btcm?/tx/<64 hex>/outspends`, and `/btcm?/address/<addr>/txs/chain/<64 hex>`). The current worker answers a blocked path with HTTP 403 `{"error":"path not allowed"}`. Its comment says `{"error":"not found"}` on HTTP 404 was the previous block body, for the worker that is still deployed. The deployed relay is the side that is wrong: it is still that older build. Redeploying the current `workers/relay/worker.js` is what puts those paths on the live allowlist.
