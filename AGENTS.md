# NWSL Fantasy Platform agent guide

## Start here

The user request is the active task. Read this file and `docs/CURRENT.md`. Do not load dated plans, session handoffs, model reports, or broad documentation indexes unless the task names one specific document.

Inspect `git status --short` before editing and preserve unrelated work.

## Repository and model boundaries

- The repository contains the Next.js fantasy product and the standalone Python model under `nwsl-model/`.
- Run Python model commands from `nwsl-model/`, never the repository root.
- Never delete `nwsl-model/data/raw/matches.csv` or run `scripts/train.py --build-dataset` without an explicit recovery task. Those actions can orphan odds keyed to ESPN match IDs.
- Filter odds by `source_type` before interpreting timestamps.
- Official picks fail closed. Missing fresh odds, failed gates, or unavailable inputs produce no accepted bet.
- Do not change frozen policies, thresholds, source contracts, promotion state, or stake controls without Zach's explicit approval.
- Secrets stay in environment variables. Never print, commit, or paste their values into docs or handoffs.
- Do not merge, deploy, publish, send messages, or mutate production data unless the current request explicitly authorizes it.

## Work and review flow

1. Start from current `main` on one branch for the coherent objective.
2. Use targeted tests while implementing.
3. Commit coherent changes and maintain one draft PR. Avoid serial checkpoint commits and review-only PRs.
4. Use a `preview-*` branch only when a Vercel browser preview is needed.
5. Prefer squash merge after checks and conversations are complete.

## Verification

For the web application:

```bash
pnpm lint
pnpm typecheck
pnpm test
```

For the Python model:

```bash
cd nwsl-model
uv run pytest -q --ignore=tests/test_models.py --ignore=tests/test_pipeline_smoke.py
uv run ruff check .
```

Run the broader model suite or production build when the changed scope requires it. Documentation-only changes require `git diff --check`.

## Current routing

- Current task and release routing: `docs/CURRENT.md`
- Web product: nearest README and current code
- Model pipeline: `nwsl-model/README.md`
- Historical plans and handoffs are evidence only
