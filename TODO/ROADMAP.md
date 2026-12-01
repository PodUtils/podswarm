# Roadmap

The top-level milestones of `podswarm`, mapping the detailed M0 to M10
ladder of `spec/22-roadmap.md`. Open work is recorded in `TODO/`.

## M0: Bootstrap and local core (spec M0)

Create the Rust workspace, `podswarm-todo`, static musl CI, spec
verification gate, release and publish workflows (`crates-io = false`),
`pod-manual`, `pod-lab`, and POSIX installer (`T-001`). Reconcile the 33
PodUtils asks against `PodUtils/podcrates` `v0.86.0`+ (`T-002`). Build
spec M0 (`podswarm x`, `podswarm run --local`, `podswarm-core`,
`podswarm-proto`, `podswarm-tmpl`, `podswarm-store`, `podswarm-sim`,
executor) (`T-003`).

## M1: One remote machine (spec M1, first usable beta)

Deliver `podswarm run HOST -- CMD` over `ssh` with self-copy bootstrap,
holder, live directory view (`fuse`, `fuse-userns`, `sync`), terminal and
signals, shield `private`, `podswarm pull`, and `v0.1.0-beta.1`
(`T-004`).

## M2: Pool, spread, swarm, and checkpoints (spec M2 to M6)

Deliver pool placement and `trap` view rung (spec M2), exec-level
spreading (spec M3), durable SQLite coordinator over `wss` with dial-out
workers (spec M4), fleet throughput and pre-auth limits (spec M5), and
staged data, checkpoints, MCP server, hooks, and plugins (spec M6)
(`T-005`).

## M3: Isolation, guests, cells, and multi-platform (spec M7 to M10)

Deliver `confined` boundary and `podnet` network policies (spec M7),
`guest`/`sealed` shields and `sandbox`/`vm` boundaries via `podvm` (spec
M8), cells and hub features (spec M9), and Windows/macOS far workers
(spec M10), plus blind QA and release automation (`T-006`).
