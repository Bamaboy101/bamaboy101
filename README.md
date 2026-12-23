# Bamaboy101 AI Automation Portfolio

This repository is a portfolio page that links to four publicly deployed AI automation demo apps and their source repositories.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.svg"><img src="docs/diagrams/architecture-light.svg" alt="A visitor opens the portfolio page, which links to the MarketMesh AI, AgentGuard AI, ActionFlow AI and BusinessFlow AI live apps and to their source repositories. As the portfolio describes it, each app calls its own Cloudflare Worker with its own D1 database, and only MarketMesh reads the Binance public API."></picture>

[View the portfolio page](https://bamaboy101.github.io/bamaboy101/)

## Contents

* [What it does](#what-it-does)
* [Quick start](#quick-start)
* [How it works](#how-it-works)
* [Project layout](#project-layout)
* [Status and next steps](#status-and-next-steps)
* [License](#license)

## What it does

| Application | Live app | Source | What it does |
|---|---|---|---|
| **MarketMesh AI** | [Open →](https://bamaboy101.github.io/marketmesh-ai/) | [Repo](https://github.com/Bamaboy101/marketmesh-ai) | Market watchlist across several assets with explainable RSI 14 and moving average signals and a signal history |
| **AgentGuard AI** | [Open →](https://bamaboy101.github.io/agentguard-ai/) | [Repo](https://github.com/Bamaboy101/agentguard-ai) | Agent heartbeat records, incidents raised on bursts of failures, acknowledge and resolve steps with an audit trail |
| **ActionFlow AI** | [Open →](https://bamaboy101.github.io/actionflow-ai/) | [Repo](https://github.com/Bamaboy101/actionflow-ai) | Turns pasted text or a simple uploaded PDF into actions you review and approve, plus a downloadable ICS calendar |
| **BusinessFlow AI** | [Open →](https://bamaboy101.github.io/businessflow-ai/) | [Repo](https://github.com/Bamaboy101/businessflow-ai) | Customer inquiry intake, intent classification, draft replies based on policy, approval or escalation with sandbox logging |

The portfolio describes the apps as running on free cloud tiers, with no login or installation needed. This repository holds no app code, so each app repository documents its own behaviour and limits.

### What is real and what is demonstration

| Real | Demonstration or limit |
|---|---|
| Live Binance public market candles (MarketMesh) | Fallback candles when the upstream feed is unavailable, labelled `demo-fixture` |
| Rule based RSI 14 and moving average crossover signals | No LLM inference is claimed |
| PDF text extraction for uncompressed text streams (ActionFlow) | Compressed text streams are not read, and there is no OCR for scanned PDFs |
| Records and audit trails stored in D1 | BusinessFlow sends nothing: approvals are recorded to a sandbox log only |
| Incidents raised from bursts of failures, without duplicates | AgentGuard accepts any service id, not only the seeded `svc-demo-*` ones. Missed heartbeat detection is not in the deployed Worker |

**Safety scope.** The portfolio states there is no live trading, no brokerage actions, no customer email sending, no CRM mutation and no paid services. Market signals are not financial advice and results are not guaranteed.

**Known problem.** On the live ActionFlow site, clicking a sample card blanks the page.

## Quick start

To view the portfolio page on your own machine you need Git and Python 3. These commands were run in a fresh clone:

```bash
git clone https://github.com/Bamaboy101/bamaboy101.git
cd bamaboy101
python3 -m http.server 8000
```

Then open `http://localhost:8000/index.html` and stop the server with Ctrl+C.

### Running one of the apps (not verified)

These steps come from the portfolio and were not run for this README. Each app repository has its own instructions.

```bash
git clone https://github.com/Bamaboy101/<app>.git
cd <app>/apps/api && npm ci && npm test     # API unit tests
npx wrangler dev                            # API on :8787
# frontend: open apps/web/index.html via any static server
cd ../../e2e && npm ci && npx playwright install chromium && npx playwright test
```

## How it works

`index.html` is a static page with one card per app, each linking to the live app and its repository. GitHub Pages serves it from the `gh-pages` branch. The sections below summarise what the portfolio says about the apps.

<details>
<summary>Frontend, backend and storage</summary>

* **Frontend:** a single `apps/web/index.html` per app (React from CDN, Tailwind) with no build step, served by GitHub Pages.
* **Backend:** Cloudflare Workers running Hono, one Worker per application, called over HTTPS.
* **Storage:** Cloudflare D1 (SQLite), one database per application.
* **External data:** only MarketMesh reads the Binance public API.

</details>

<details>
<summary>Anonymous sessions and data isolation</summary>

Visitors are anonymous and there are no accounts. The Worker issues an opaque session id (UUID) which the browser keeps in `localStorage` and sends as `x-demo-session`, so your own history survives a reload. Some lists are shared between visitors (AgentGuard services are one example), so do not enter private data.

The apps are described as having rate limits per session, a request body size limit and an origin allowlist for CORS. Check each app repository for what it actually enforces.

</details>

<details>
<summary>Testing and publishing</summary>

Each app repository is described as having three GitHub Actions workflows: `pages.yml` (publish the frontend), `ci.yml` (API typecheck and unit tests) and `e2e.yml` (headless Chromium against the live public URL, uploading screenshots and Playwright reports). Publishing the frontend is separate from the backend tests.

For run history, reports and current results, see each app repository.

</details>

## Project layout

| Path | Contents |
|---|---|
| `index.html` | The portfolio page |
| `README.md` | This overview |
| `docs/diagrams/` | Source and exported SVGs of the diagram above |

## Status and next steps

The portfolio page and all four live app links returned HTTP 200 when this README was revised. That shows the pages load, not that every feature works. This repository has no tests or workflow files of its own.

Open items:

* The wording in `index.html` has not been revised and is broader in places than this README.
* The ActionFlow sample card problem described above is unresolved.

## License

The portfolio states that the app source code is under the MIT license. See each repository. This repository has no license file of its own.
