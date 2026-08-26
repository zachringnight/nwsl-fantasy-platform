# Current state

Updated: 2026-08-26

- `main` is canonical.
- The current user request defines the active objective.
- Current code, tests, data manifests, and observed deployment state outrank dated handoffs or plans.
- No unchecked item in an old plan or session handoff is implicitly active.

## Read by task

- Web application: nearest README and current files under `src/`
- Python model: `nwsl-model/README.md`
- Data refresh: the refresh section in `nwsl-model/README.md` and current Makefile target
- A specifically assigned historical workstream: the one dated plan named by the task

Do not read every plan or model document by default.

## Review and deployment behavior

- Use one branch and one draft PR per coherent objective.
- Pull requests receive a lightweight lint, typecheck, and test status.
- Normal branches do not create Vercel previews.
- Use `preview-*` only when rendered browser review is needed.
- Documentation-only changes should skip CI and Vercel builds.
- Merge, deployment, publication, and production mutation require explicit authorization.
