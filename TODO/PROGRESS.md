# Progress

`TODO/INDEX.md` holds 6 entries: 6 open, 0 partial, 0 blocked, 0 done.

## State

- Specification tree under `spec/` is complete and verified
  (`spec/README.md`, 29 files, 17 JSON Schemas, evidence data).
- Root agent rules, session scripts, `.github/workflows/issue-sync.yml`,
  `docs/`, and `TODO/` work record are initialized.
- No Rust implementation or release exists (`T-001` to `T-006`).
- Open GitHub issue `#1` mapped to `T-002` to `T-006`.
- `PodUtils/podcrates` pin: `v0.86.0` (`22d1a7557c982b8eb5bef5b8c0e030f5ac54f6ef`).

## Work order

1. `T-001`: Bootstrap workspace, static musl CI, spec verification gate,
   release workflows, `pod-manual`, `pod-lab`, and POSIX installer.
2. `T-002`: Refresh `podcrates` pin from `v0.34.0` to `v0.86.0`+ and
   reconcile the 33 PodUtils asks (`GitHub #1`).
3. `T-003`: Spec M0 local core, simulation harness, executor, and
   HyperShell CLI (`GitHub #1`).
4. `T-004`: Spec M1 single remote machine (`podswarm run HOST -- CMD`),
   holder, live view, shield `private`, and first usable beta (`GitHub #1`).
5. `T-005`: Spec M2 to M6 (pool, spread, swarm, data/checkpoints) (`GitHub #1`).
6. `T-006`: Spec M7 to M10 (isolation, guests, cells, Windows/macOS) (`GitHub #1`).

## Questions for the owner

None.
