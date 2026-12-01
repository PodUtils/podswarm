Core implementation milestones for `podswarm` derived from `GitHub #1`,
`spec/21-crates.md`, and `spec/22-roadmap.md`.

# T-002: Refresh podcrates pin from v0.34.0 to v0.86.0+ and reconcile the 33 PodUtils asks (GitHub #1)

**Source:** GitHub #1
**Category:** feature
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

`GitHub #1` and `spec/21-crates.md` record 33 asks (20 to `podcrates`
`P-1` to `P-21` excluding `P-7`, 8 to `podvm` `V-1` to `V-8`, 5 to
`podnet` `N-1` to `N-5`) read against `PodUtils/podcrates` `v0.34.0`,
`podvm` `v0.2.0-beta.6`, and `podnet` `v0.4.0-beta.6`. `podcrates` has
advanced to `v0.86.0` (60+ crates) and `podvm`/`podnet` have advanced
significantly. Per the refresh rule in `spec/21-crates.md` and the
2026-11-13 owner ruling (`docs/decisions.md`), `podswarm` must audit each
ask against current releases, adopt everything already available, and
implement local fallbacks in `podswarm-*` crates for anything still open
in `podcrates` M8.

## Premise

* Read: `GitHub #1`, `spec/21-crates.md`, `docs/decisions.md`, and
  `PodUtils/podcrates` crate list at `v0.86.0`.
* The seven new crate names (`pod-proc`, `pod-tty`, `pod-fuse`,
  `pod-cas`, `pod-view`, `pod-attest`, `pod-ssh`) are reserved on
  crates.io (`PodUtils/podcrates@T-438`).
* Not measured: exact API diffs between `v0.34.0` asks and `v0.86.0`
  crates (`pod-ws`, `pod-tls`, `pod-link`, `pod-hostprobe`, `pod-job`,
  `pod-core`, `pod-proxy`, `pod-hold`, `pod-guest`, `pod-enter`).

## Approach

1. Inspect `PodUtils/podcrates` at `v0.86.0` (or latest tag), `podvm`, and
   `podnet` for every item in `P-1` to `P-21`, `V-1` to `V-8`, and `N-1`
   to `N-5`.
2. Record the reconciled adoption-vs-fallback table in `docs/HANDOFF.md`
   and `docs/decisions.md`.
3. Open a COORD issue `(to podcrates)` only for new generic extensions
   needed by siblings; keep `podswarm`-only code in `podswarm-*` crates.

## Prove

```sh
cargo todo check
```

## Start condition

`T-001` is done.

# T-003: Implement spec M0 local core, simulation harness, executor, and HyperShell CLI (GitHub #1)

**Source:** GitHub #1
**Category:** feature
**Milestone:** M0
**Priority:** P1
**Effort:** L
**Status:** open

## Problem

Deliver spec M0 (`spec/22-roadmap.md`, section 3): local execution and
batch face on the caller's machine (`podswarm x`, `podswarm run --local
-- CMD`) with deterministic state transitions, protocol codec, template
language, SQLite store, simulation oracle with mutation plants, and
subreaper/session/job process-tree containment.

## Premise

* Read: `GitHub #1`, `spec/05-attempts.md`, `spec/09-queue.md`,
  `spec/10-queue-engine.md`, `spec/11-storage.md`, `spec/12-execution.md`,
  `spec/18-cli.md`, `spec/20-hypershell-parity.md`, `spec/22-roadmap.md`,
  and `spec/23-testing.md`.
* All wire records validate against the 17 JSON Schemas in
  `spec/schemas/`.

## Approach

Implement `podswarm-core` (transitions T1 to T11, invariants I1 to I7,
scheduler step), `podswarm-proto` (messages, zstd codec, limits, error
codes), `podswarm-tmpl`, `podswarm-store` (`MemStore` and `SqliteStore`
for `x --db FILE` at `batched`), `podswarm-sim` (simulation contract,
oracle, mutation plants), `podswarm-exec` (spawner, keeper, tree kill,
polled limits), and `podswarm` CLI (`x` and `run --local`). Verify exit
criteria M-01 to M-08, U-tmpl, U-gnu, F-19, F-20, F-23, F-24, and A-07
(`seq 100 | podswarm x echo {}` within 35 ms).

## Prove

```sh
cargo test --workspace --all-features
```

## Start condition

`T-002` is done.

# T-004: Implement spec M1 single remote machine run, holder, live view, and shield private (GitHub #1)

**Source:** GitHub #1
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** L
**Status:** open

## Problem

Deliver the first usable release (`v0.1.0-beta.1`, `spec/22-roadmap.md`,
section 4): `podswarm run HOST -- CMD` over `ssh` with compressed binary
self-copy, session holder, reattach after cut, live directory view
(`fuse`, `fuse-userns`, `sync`), git-visible write-back and `podswarm
pull` (ruling R-16), attached terminal/signals/exit codes, and default
remote shield `private` (memory-backed area, `memfd_secret` keys,
credential deny rules, `--no-trace`, `podswarm forget`).

## Premise

* Read: `GitHub #1`, `spec/04-roads.md`, `spec/06-view.md`,
  `spec/13-trust.md`, `spec/18-cli.md`, and `spec/22-roadmap.md`.
* Depends on `T-003` (M0 local core and executor).

## Approach

Implement the `ssh` and `local` roads over `pod-link`, holder lifecycle
and reattach, FUSE/userns/sync live view with write-back log and deny
list, shield `private` rungs (`ramfs-ns`, `tmpfs-noswap`, `runtime`), and
`podswarm pull`. Prove M1 exit criteria: U-run-exit, U-run-tty, view
faults F-40 to F-47, U-view-back, shield tests E-10 to E-18, and road
cut/reattach tests.

## Prove

```sh
cargo test --workspace --all-features -- m1
```

## Start condition

`T-003` is done.

# T-005: Implement pool placement, exec spreading, durable coordinator swarm, and checkpoints (GitHub #1)

**Source:** GitHub #1
**Category:** feature
**Milestone:** M2
**Priority:** P2
**Effort:** L
**Status:** open

## Problem

Deliver spec milestones M2 through M6 (`spec/22-roadmap.md`, sections 5
to 9): pool file and placement with `trap` view rung, sealed-store
overflow, and `exec:`/`podssh://` roads (M2); Linux exec-level spreading
via seccomp takeover and `shim` fallback (M3); durable `podswarm coord`
over `wss` with mutual-TLS Ed25519 pins, invites, `podswarm join`, and
queued runs (M4); fleet bootstrap, `autostart`, and pre-auth rate limits
(M5); and content-addressed staging, checkpoints, resume, MCP server,
hooks, and plugins (M6).

## Premise

* Read: `GitHub #1`, `spec/07-spread.md`, `spec/08-pool.md`,
  `spec/15-data.md`, `spec/16-security.md`, `spec/17-extending.md`, and
  `spec/22-roadmap.md`.
* Split into smaller child entries in `TODO/` when implementation of M2
  begins (no XL entries).

## Approach

Decompose into per-milestone entries upon starting M2, proving each
milestone's exit criteria in `spec/23-testing.md` before cutting its
beta tag (`v0.2.0-beta.1` through `v0.6.0-beta.1`).

## Prove

```sh
cargo test --workspace --all-features -- pool
```

## Start condition

`T-004` is done.

# T-006: Implement confined boundary, podnet policies, guest and sealed shields, and multi-platform workers (GitHub #1)

**Source:** GitHub #1
**Category:** feature
**Milestone:** M3
**Priority:** P2
**Effort:** L
**Status:** open

## Problem

Deliver spec milestones M7 through M10 (`spec/22-roadmap.md`, sections 10
to 13): boundary `confined` (Landlock and seccomp) and `podnet` network
policies (M7); `guest` shield, `sandbox`/`vm` boundaries through `podvm`,
and `sealed` SEV-SNP attestation (M8); regional cells, org statements,
and hub relay (M9); and Windows/macOS far workers (M10), along with blind
QA and release signing.

## Premise

* Read: `GitHub #1`, `spec/13-trust.md`, `spec/14-network.md`,
  `spec/22-roadmap.md`, `spec/24-later.md`, and
  `spec/26-risks-and-rulings.md`.
* Split into per-milestone entries once M4/M6 land.

## Approach

Coordinate `podvm` (`V-1` to `V-8`) and `podnet` (`N-1` to `N-5`) asks
via COORD when approaching M7 and M8, while keeping local fallbacks
functional so milestones never block. Verify release binaries in
`pod-lab` host profiles and blind QA before tagging `v0.7.0-beta.1`
through `v0.10.0-beta.1`.

## Prove

```sh
cargo test --workspace --all-features -- security
```

## Start condition

`T-005` is done.
