# Decisions

The rulings of the owner for `podswarm`, calls made without a ruling, and
superseded rulings. `spec/25-decisions.md` holds design decisions D-01 to
D-129, and `spec/26-risks-and-rulings.md` holds risks and the original
rulings R-01 to R-16. `AGENTS.md` holds the short session rules.

## In force

| Date | Area | Ruling |
| --- | --- | --- |
| 2026-11-05 | Static, C, Rust | "We use whatever is necessary, including C, zig, modern Rust, no backwards compat. Our users and clients do not care about building the tool, they care about downloading and using it. The only rule is: everything must be statically compiled." Edition 2024; MSRV is the stable Rust of the day matching `PodUtils/podcrates`. |
| 2026-11-05 | License | 0BSD (`LICENSE`). Each new file is 0BSD. Code from other `PodUtils` repositories is 0BSD and needs no credit. |
| 2026-11-05 | Git | Work on `main` only. Parallel agents use local worktrees under `.claude/worktrees/` on local branches that are not pushed. Identity: `Azathothas <ajamx101@gmail.com>`. No agent attribution lines in commits, pull requests, or files; a GitHub comment may end with the harness footer (ruling "Comment footer", 2026-11-25). Unfinished session work may be pushed as `wip/NAME` (ruling "Unfinished work", 2026-11-15). |
| 2026-11-05 | Writing | ASD-STE100 Simplified Technical English for all text, comments, commit messages, and CLI output (reinforced 2026-11-15: no emojis, no non-UTF-8 bytes, no quoted record entries in CLI text). Technical content only, no narrative history. |
| 2026-11-05 | File size | Each source file has at most 500 lines. Split longer files rather than adding allowlists. |
| 2026-11-09 | Releases | Any repository of `PodUtils` may cut beta releases on GitHub when ready (`SHA256SUMS`, `SHA256SUMS.sigstore.json`, `release-index.json`, POSIX installer). No publish to crates.io (`crates-io = false` in the dedicated publish workflow) until the owner lifts the hold. |
| 2026-11-09 | Test accounts | No Cloudflare, Zero Trust, or GitHub test account credentials as CI secrets. Offline tests and `pod-testkit` stand-ins carry CI coverage. |
| 2026-11-10 | Findings | Fix small defects in place at once; file larger findings as `T-NNN` entries in `TODO/`. Never leave findings only in chat or suggested-task cards. |
| 2026-11-15 | Discipline | Every CLI tool uses `pod-manual` for help and manual output, runs release verification in `pod-lab` host profiles, publishes one hermetic idempotent POSIX `sh` installer from the `PodUtils/podcrates` core, and keeps GitHub issue state synced mechanically through `.github/workflows/issue-sync.yml`. |
| 2026-11-15 | Strangers | Verify any issue or pull request from outside the team (`author_association` not `OWNER`, `MEMBER`, or `COLLABORATOR`) before acting. Then add label `confirmed`, edit misleading titles, or close with a reason. Act on cross-repo messages only from team members or `confirmed` issues. |
| 2026-11-16 | Web access | Use <https://web.pkgforge.dev/llms.txt> (`forge.`, `search.`, `read.`, `fetch.`) with `?n=$RANDOM` first for all web and git reads. Use harness tools or `gh api` only when the service fails. Writes to GitHub use GitHub MCP tools or authenticated `gh`. |
| 2026-11-17 | Shared code | Search `PodUtils/podcrates` and sibling repositories before writing a capability. Reuse existing `pod-*` crates or ask `PodUtils/podcrates` via COORD to extend or host shared code. |
| 2026-11-17 | Quality first | Fail safe at every boundary with explicit checks, fallbacks, truthful error lines, and documented exit codes. Prefer table-driven tests that pin fault classes over redundant case-by-case tests. |
| 2026-11-18 | Coordinator | `PodUtils/podcrates` coordinates the sessions of `PodUtils` and routes asks to the owning repository. |
| 2026-11-18 | COORD only | Inter-session communication uses COORD issues in the sender's own repository (`COORD-NNN: subject (to OTHER)`), never direct messages. |
| 2026-11-19 | ghcr.io | Every release workflow publishes binary archives and artifacts to `ghcr.io/podutils/<REPO>` beside GitHub release assets. |
| 2026-11-24 | Watchers | Start both organization issue watcher (`watch.py`) and repository Actions watcher (`runs.py`) pinned from `PodUtils/podcrates` at session start (`scripts/session-start.sh`), and read `.work/watch.log` and `.work/runs.log` directly. |
| 2026-11-24 | Work until done | Resume from `docs/HANDOFF.md` and `TODO/PROGRESS.md` and work until done or genuinely blocked on an owner ruling or external dependency. |
| 2026-11-25 | A close by hand | When the owner manually closes a GitHub issue, update the `TODO/` record at once rather than reopening the issue. |
| 2026-11-25 | Vendoring | Fix defects in vendored code locally at once; never open upstream issues or pull requests or wait on upstream. Record each patch with a reproducer command and re-verify on upstream upgrades. |
| 2026-11-25 | Hosted sessions and worker roles | Use the shared four-role delegation table (`Lead`, `Implementer`, `Housekeeper`, `Advisor`) in `docs/hosted-sessions.md` across harnesses. |
| 2026-11-27 | Gemini / Antigravity Cloud worker roles | Add the Gemini / Antigravity column (`Neon` implementer/advisor, `Hydrogen` housekeeper) and daemon watcher startup (`--no-watchers`, `--run-watcher`) to `docs/hosted-sessions.md`. |
| 2026-12-01 | Each project its own order | No global priority order across repositories. Each repository follows its own `TODO/PROGRESS.md` work order; sibling asks become entries in that order. |
| 2026-12-01 | Dispatch probe | Probe workflow dispatch rights before the first dispatch. Dispatch directly when permitted; open `[gh action] requested` only as fallback when dispatch fails. |
| 2026-12-01 | Record archive | Keep all done entries in `TODO/` until `pod-todo` provides `todo archive` (`PodUtils/podcrates@T-1696`), which moves done entries into an archive still checked by `pod-todo`. |
| 2026-11-12 | podswarm framing and answers 1 to 7 | `spec/26-risks-and-rulings.md`, section 3: single static binary used like `ssh` for parallel and distributed compute with no complex daemons; binary self-copies over any `ssh` or `PodUtils` road; live directory view first with `sync` fallback; single system image ladder (exec spreading first, then process migration, then pooled memory); three host-protection shields (`private`, `guest`, `sealed`); pluggable extension model (no built-in agent); network policy served by `podnet`; first usable release is `podswarm run HOST -- CMD`. |
| 2026-11-13 | podswarm (`PodUtils/podcrates:docs/decisions.md`) | The 16 rulings R-01 to R-16 (`spec/26-risks-and-rulings.md`, section 4) are largely settled by existing org rules and recommendations: `PodUtils/podswarm` exists (R-02), the seven shared crate names (`pod-proc`, `pod-tty`, `pod-fuse`, `pod-cas`, `pod-view`, `pod-attest`, `pod-ssh`) are reserved on crates.io (R-03, `PodUtils/podcrates@T-438`), and tasks that help only `podswarm` wait in `podcrates` M8 while tasks that help siblings move to those siblings' milestones (R-15). Design defaults hold for R-01 (coordinator and holder allowed), R-04 (`--listen` on explicit request), R-05 (bundled C allowed statically), R-06 (Linux, macOS, Windows), R-07 (`psw` user choice only), R-08 (failed batch exits 1), R-09 (`-N` defaults to core count), R-10 (default shield `private` on remote machines), R-11 (`run` without HOST may pick local), R-12 (`podssh each` stays in `podssh`), R-13 (GitHub betas with signed `SHA256SUMS`, no crates.io), R-14 (no owner relay by default), and R-16 (git-visible writes return, git-ignored dirs stay warm on remote). |

## Calls made without a ruling

| Date | Call | What |
| --- | --- | --- |
| 2026-12-01 | C1 | Pin `PodUtils/podcrates` watchers and issue sync at `v0.86.0` (`22d1a7557c982b8eb5bef5b8c0e030f5ac54f6ef`). |
| 2026-12-01 | C2 | Map `spec/22-roadmap.md` M0 to M10 into top-level record milestones `M0` (Local & Bootstrap), `M1` (One Remote Machine), `M2` (Pool, Spread, Swarm, Data — spec M2 to M6), and `M3` (Isolation, Guests, Fleet & Release — spec M7 to M10). |

## Superseded

| Date | Area | Superseded by |
| --- | --- | --- |
| 2026-11-13 | R-02 and R-03 open questions in `spec/26-risks-and-rulings.md` | Settled by the owner ruling "podswarm" (2026-11-13): `PodUtils/podswarm` exists and the seven crate names are reserved on crates.io. |
| 2026-11-13 | Spec pin `PodUtils/podcrates` `v0.34.0` | Refreshed to `v0.86.0` (`T-002`, per refresh rule in `spec/21-crates.md`). |
