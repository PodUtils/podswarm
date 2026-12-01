Repository bootstrap, workspace scaffolding, CI gates, spec verification,
manual, lab, and installer tasks for `podswarm`.

# T-001: Bootstrap podswarm workspace, static musl CI, spec gate, release workflows, manual, lab, and installer

**Source:** Skeleton setup (2026-12-01)
**Category:** chore
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

`podswarm` holds the complete specification in `spec/` (`spec/README.md`)
but has no Cargo workspace, no `podswarm-todo` CLI wrapper, no static
musl CI workflow (running `spec/scripts/verify.sh` alongside workspace
checks), no `cargo deny` check, no release and dedicated publish workflow
(`crates-io = false`), no `pod-manual` command model, no `pod-lab`
profile checks, and no POSIX installer.

## Premise

* Read: `AGENTS.md`, `docs/decisions.md`, `spec/21-crates.md`,
  `spec/22-roadmap.md`, and `PodUtils/podcrates` at `v0.86.0` (`22d1a7557c982b8eb5bef5b8c0e030f5ac54f6ef`).
* `spec/scripts/verify.sh` already checks formatting, ids, pointers, JSON
  Schemas, and `spec/MANIFEST.sha256`.
* Not measured: static musl binary size of bundled C dependencies
  (SQLite, zstd, mimalloc, BLAKE3) against target `A-09` (10 MB).

## Approach

Create the Rust workspace (edition 2024, `rust-toolchain.toml`,
`rustfmt.toml`, `deny.toml`) following the crate layer rules of
`spec/21-crates.md`, with `podswarm-todo` calling `pod_todo::main` and a
skeleton `podswarm` binary wired to `pod-manual` and `pod-core`. Pin
`PodUtils/podcrates` dependencies by git tag `v0.86.0` (or latest tag). Add
CI workflows for fmt, clippy, tests, `(cd spec && sh scripts/verify.sh)`,
static musl verification (`PodUtils/podcrates:scripts/check-static.sh`),
`cargo deny`, workflow lint, release (`SHA256SUMS`,
`SHA256SUMS.sigstore.json`, `release-index.json`,
`ghcr.io/podutils/podswarm`, POSIX installer), and dedicated publish
workflow with `crates-io = false`.

## Prove

```sh
(cd spec && sh scripts/verify.sh)
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo todo check
```
