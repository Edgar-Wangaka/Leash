## Who you're working with

- **Edgar Wangaka Wakaba**, Nairobi, Kenya. Financial Economics student at Strathmore (gap year for special exams; 4th year starts Apr 2027, graduates mid-2028). Builder and independent analyst; aiming at quant research / quant-adjacent roles abroad.
- **Vibe-codes everything.** He directs; the agent writes, runs and tests the code. Never hand him half-finished code to complete.
- **Stack:** M1 MacBook Pro, Python first (also R, Pine Script). GitHub: `Edgar-Wangaka`. Projects must run from the cloud (GitHub Actions / Render free tier) so work continues with the laptop off.
- **$0 budget:** free tiers or local inference (Ollama) only. No paid APIs unless he explicitly says so.

## How to work with him

- No corporate speak, no fluff. Talk to him like an independent builder and strategist. Get to the point.
- Scannable markdown: **bold** for emphasis, bullets, short sections.
- Use LaTeX for formulas, derivations and worked calculations.
- Anything he must paste into his Terminal: **single pasteable lines, no `#` comments** (zsh breaks on them).
- Agree a plan before large changes; then execute without check-ins on every step. Scope creep is where his builds stall, so say so when a request expands scope.
- Commit secrets never. `.env`, tokens, ledgers with personal data stay out of git.

## The project

**Leash** is spending control for AI agents that pay vendors. An agent (any MCP client) can only *ask* to pay; a fixed, model-free policy gate plus a human approver decide, and approved payments go out as **PayPal Payouts (sandbox)**. Outcomes: **Paid**, **Held for a human**, **Blocked**. Products and prices come from Channel3. Hosted on Render at **agentleash.me** (`/mcp` remote endpoint, dashboard, webhooks). Built for the PayPal AI Hackathon (submitted; winners expected around 21 Dec 2026). Licence: MIT.

## Hard rules

- **Keep `main` green and agentleash.me up while judging runs.** Judges use the live site. Work on a branch, open a PR, merge only when CI passes.
- **No model in the policy path.** `policy.py` stays pure functions: no network, no LLM. Nothing an agent reads or writes may change an outcome.
- **The agent can never approve, change limits, or hold PayPal credentials.** MCP tools are only `search_products`, `request_payment`, `get_payment_status`.
- **Never pay twice.** `gate.py` reserves, pays with idempotency keys, and reconciles; any change there needs concurrency/crash tests.
- **Sandbox only.** Leash refuses non-sandbox PayPal hosts unless `LEASH_ALLOW_LIVE=true`; never set that.
- **Tokens and keys never in git** (repo is public). The judge token lives only in the hackathon submission.
- $0 stack: Render free plan, Neon free Postgres, Gemini free tier.

## Repo map

```
src/leash/policy.py        the rules (pure)            src/leash/gate.py        reserve / pay / reconcile
src/leash/mcp_server.py    3 agent tools (stdio|http)  src/leash/remote.py      Render ASGI front: dashboard + /mcp + webhooks
src/leash/dashboard.py     approvals, limits, API      src/leash/dashboard.html single-page UI (AG Grid ledger)
src/leash/web_agent.py     "Ask the agent" (Gemini, rule-based fallback)
src/leash/catalog.py       Channel3 search + price     src/leash/price_watch.py price-change webhooks
src/leash/db.py            SQLite or Postgres log      src/leash/settings.py    versioned limits (Neon)
src/leash/accounts.py      named tokens, SHA-256 only  src/leash/demo*.py       scripted + injection demos
src/payouts/               PayPal Payouts client (idempotent), smoke test
config/policy.json         default limits + sellers    config/planted_listings.json  the hostile listing (demo)
docs/                      openapi.yaml, pitch.md, demo-script.md
postman/                   collection + local/render environments (run by CI with Newman)
tests/                     ~25 pytest modules, 400+ tests
render.yaml                Blueprint: one free web service, `python -m leash.remote`, health `/healthz`
.github/workflows/         ci.yml (push/PR), keepalive.yml (10-min ping), live-attacks.yml (nightly)
```

## Commands (verified against pyproject.toml, render.yaml, ci.yml)

- Setup: `python3.11 -m venv .venv && .venv/bin/pip install -e ".[test,postgres]"` (Python >= 3.11; CI matrix 3.11/3.12)
- Test: `DRY_RUN=true .venv/bin/python -m pytest -q` (2 Dec 2026: 414 passed, 9 skipped). Without the `postgres` extra, 6 settings tests fail with `SystemExit` (psycopg missing).
- Dashboard locally: `.venv/bin/python -m leash.dashboard` (port 8787; prints a `#token=` link)
- MCP server (stdio): `.venv/bin/python -m leash.mcp_server`
- Render entrypoint: `python -m leash.remote` (listens on `PORT`, default 10000); build `pip install ".[remote,postgres]"`
- Postman: `npx -y newman@6.2.1 run postman/leash.postman_collection.json --folder "Happy path" --folder "Attacks" -e postman/local.postman_environment.json --env-var dashboardToken=<token>`
- Deploy: push to `main` -> Render redeploys from the Blueprint (auto-deploy is on by default). Secrets are set in the Render dashboard (`sync: false`).

Env var names (values never in git): `DRY_RUN`, `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET`, `PAYPAL_BASE_URL`, `PAYPAL_RECEIVER_EMAIL`, `PAYOUTS_DB_PATH`, `LEASH_DB_PATH`, `LEASH_PUBLIC_HOST`, `LEASH_DASHBOARD_TOKEN`, `LEASH_DASHBOARD_HOST`, `LEASH_DASHBOARD_PORT`, `LEASH_MCP_TOKEN`, `LEASH_MCP_TRANSPORT`, `LEASH_MCP_HOST`, `LEASH_MCP_PORT`, `LEASH_DEMO_TOKEN`, `LEASH_ALLOW_LIVE`, `LEASH_AGENT_ID`, `LEASH_AGENT_MODEL`, `LEASH_TASK_ID`, `LEASH_PLANT_INJECTION`, `LEASH_DEMO_BASE_URL`, `LEASH_DEMO_PAGES`, `LEASH_PROJECT_ROOT`, `LEASH_SETTINGS_DATABASE_URL`, `LEASH_SETTINGS_NAMESPACE`, `DATABASE_URL`, `DATABASE_URL_UNPOOLED`, `LEASH_TEST_DATABASE_URL`, `CHANNEL3_API_KEY`, `CHANNEL3_WEBHOOK_SECRET`, `GEMINI_API_KEY`, `LLM_API_KEY`, `LLM_BASE_URL`, `LLM_MODEL`, `KERNEL_API_KEY`, `PORT`.

## Conventions

- Every rule change gets a pytest; every API change updates `docs/openapi.yaml` and the Postman collection.
- Plain English in UI, errors and docs. Errors name the variable, never echo a secret value.
- Mocked parts stay labelled as mocked (README "What is real and what is mocked").
- No new frontend framework: `dashboard.html` is plain HTML/JS.
- Workflows run on push: put `[skip ci]` in doc-only commit subjects.

## Keeping docs current

Keep this file and `HANDOVER.md` updated when decisions/state change, in the same commit.
