# Leash: handover (state as of 2 Dec 2026)

Read `.github/copilot-instructions.md` first.

## Where it stands

- **Submitted** to the PayPal AI Hackathon (deadline was 12 Nov 2026); winners expected around 21 Dec 2026. Demo video is linked in the README. **Judging may still be live: treat `main` and agentleash.me as production.**
- **Live:** Render free web service behind agentleash.me (also `leash-1pqh.onrender.com`), PayPal sandbox, Channel3 real listings, Gemini agent with rule-based fallback, Neon Postgres for log/limits/accounts.
- **Tests:** `pytest` 414 passed, 9 skipped (2 Dec 2026, with `.[test,postgres]`, `DRY_RUN=true`). The 9 skips need `LEASH_TEST_DATABASE_URL` or live keys.
- **CI:** `ci.yml` (pytest 3.11/3.12 + Newman) on every push/PR; `keepalive.yml` pings every 10 min; `live-attacks.yml` runs nightly against the live site.
- **Loose ends:** several stale remote branches (`accounts`, `cleanup`, `demo-video-prep`, `readme-final`, `sponsor-integrations`, `claude/submission-video`, `edgar-wangaka-fix-audit-gaps`); `pyproject.toml` package name is still `paypal-payouts`; `.env.example` lists only the PayPal/Channel3 subset of variables.

## Ranked TODOs

1. **Keep the demo healthy until results (~21 Dec).** Check the keepalive and live-attacks runs weekly; if Render or Neon free tier breaks, fix config, not features. Don't merge risky changes to `main` before results.
2. **Prune branches.** Confirm each stale branch is merged into `main` (`git branch -r --merged origin/main`), then delete merged ones. Ask Edgar before deleting any unmerged branch.
3. **Bring `.env.example` in line with the code** (all variable names from the instructions file, placeholder values, comments on which are optional). Docs-only.
4. **Rename the package** in `pyproject.toml` from `paypal-payouts` to `leash` (check nothing imports by distribution name; run full tests + Newman).
5. **Post-hackathon direction (Edgar decides):** PayPal Orders checkout integration (README "next integration"), persistent disk vs Neon-only, or extracting a reusable "agent spending gate" library. Agree a plan before building.

## Pitfalls

- Free Render plan has **no disk**: SQLite is wiped each deploy; persistence depends on `DATABASE_URL`/`DATABASE_URL_UNPOOLED` (Neon). Each copy uses its own schema via `LEASH_SETTINGS_NAMESPACE`; never point local runs at the `render` namespace.
- First request after idle takes 30 to 60 s (Render sleep); keepalive only runs from `main` and GitHub disables schedules after 60 days with no commits.
- Missing `psycopg` makes settings tests exit, which looks like a real failure; install `.[postgres]`.
- `LEASH_MCP_TOKEN`, `LEASH_DASHBOARD_TOKEN` and `LEASH_DEMO_TOKEN` must all differ; the app refuses otherwise.
- Loosening limits through the API requires `"confirm_loosening": true`; tightening applies at once.
- The planted hostile listing is on by default (`LEASH_PLANT_INJECTION`); it's part of the demo, not a bug.
- Gemini free tier is rate-limited; the agent box allows 3 runs a minute.

## Ready-to-paste Copilot agent prompts

1. `On a new branch, rewrite .env.example so it lists every environment variable the code in src/ reads (os.getenv/os.environ), with safe placeholder values and a one-line comment each saying what it does and whether it is optional. No code changes. Run DRY_RUN=true pytest -q and open a PR.`
2. `List every remote branch and whether it is fully merged into origin/main. For merged ones, give me the exact git push --delete commands as single lines; for unmerged ones, summarise what they contain. Don't delete anything.`
3. `Rename the distribution in pyproject.toml from paypal-payouts to leash, check nothing depends on the old name (CI, render.yaml, devcontainer, docs), run pip install -e ".[test,postgres]" and DRY_RUN=true pytest -q, and open a PR.`
4. `Read the last 10 runs of the keep-awake and live-attacks workflows with gh run list/view and tell me whether agentleash.me has been up and refusing unauthenticated requests. Change nothing.`
5. `Draft docs/ROADMAP.md with three post-hackathon options for Leash (PayPal Orders checkout, persistent storage, reusable spending-gate library), each with scope, effort in hours, risks and what stays $0. Plan only, no code.`
