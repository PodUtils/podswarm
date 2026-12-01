# Session handoff

## Current state

`podswarm` holds a complete, self-verifying specification under `spec/`
(29 numbered files indexed in `spec/README.md`, 17 JSON Schemas with 194
examples in `spec/schemas/`, verification scripts in `spec/scripts/`, and
prototype evidence in `spec/evidence/`). Root agent configuration,
session scripts, `.github/workflows/issue-sync.yml`, `docs/`, and `TODO/`
are initialized. No Rust implementation code or release exists (`T-001`
to `T-006`).

## Open GitHub issues

| Issue | Kind | Subject | Entries |
| --- | --- | --- | --- |
| #1 | tracker | podswarm: meta tracker of the spec and of the asks of podswarm to PodUtils | `T-002` to `T-006` |

## First steps for a new session

1. Read `AGENTS.md`, `TODO/PROGRESS.md`, `docs/decisions.md`,
   `docs/hosted-sessions.md`, `docs/maintenance.md`, and
   `spec/00-summary.md`.
2. Run `sh scripts/session-start.sh` (on Gemini / Antigravity Cloud, run
   `sh scripts/session-start.sh --no-watchers` and start daemon tasks
   `--run-watcher watch` and `--run-watcher runs`). Load
   `. ./scripts/cloud-env.sh`.
3. Verify the untouched specification tree: `(cd spec && sh scripts/verify.sh)`.
4. Read `.work/watch.log` and `.work/runs.log` for incoming COORD
   messages or CI runs.
5. Start with `T-001` (workspace bootstrap), then `T-002` (refresh
   `podcrates` pin from `v0.34.0` to `v0.86.0`+ and reconcile the 33 asks),
   then `T-003` (spec M0 local core) and `T-004` (spec M1 first usable
   beta).

## Upstream crates in PodUtils/podcrates (v0.86.0)

`spec/21-crates.md` was written against `podcrates` `v0.34.0` (38
crates). `podcrates` is now at `v0.86.0` with 60+ crates including
`pod-core`, `pod-todo`, `pod-manual`, `pod-lab`, `pod-release`,
`pod-identity`, `pod-tls`, `pod-ws`, `pod-link`, `pod-proxy`,
`pod-hostprobe`, `pod-job`, `pod-hold`, `pod-confine`, `pod-supervise`,
`pod-enter`, `pod-guest`, `pod-relay`, `pod-session`, and `pod-testkit`.
`T-002` audits which of the 33 asks (`P-1` to `P-21`, `V-1` to `V-8`,
`N-1` to `N-5`) are already satisfied at `v0.86.0` and which keep local
fallbacks in `podswarm-*` crates.

## Open blockers and questions

None. Per the owner's 2026-11-13 ruling (`docs/decisions.md`), every ask
has a fallback inside `podswarm`, so no milestone waits on `podcrates`,
`podvm`, or `podnet`.
