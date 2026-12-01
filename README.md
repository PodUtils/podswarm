# podswarm

"ssh, but what you get is compute": one static binary and one protocol
that give the processors, memory, and network of any machine you can
reach with `ssh` or a `PodUtils` road. `podswarm` copies itself to a
remote machine on first use, runs while a session needs it, and leaves no
service behind.

## Status

Specification complete (`spec/README.md`: 29 numbered specification
files, 17 JSON Schemas with 194 examples, verification scripts, and
prototype evidence under `spec/evidence/`). No Rust implementation or
release exists (`T-001` to `T-006`).

## Three faces

| Face | Command | Purpose |
| --- | --- | --- |
| One command | `podswarm run [HOST] -- CMD` | Run one command on a remote machine with live directory view, terminal, signals, and exit code |
| Many commands | `podswarm x`, `podswarm submit` | Run a list of commands across a pool (HyperShell parity, `spec/20-hypershell-parity.md`) |
| Long work | `podswarm submit`, `podswarm checkpoint` | Durable coordinator queue, dial-out workers, checkpoints, and resume |

Core architectural properties (`spec/00-summary.md`, `spec/22-roadmap.md`):

* **Live view first (`spec/06-view.md`):** remote processes see the
  caller's workspace at the same absolute path (`fuse`, `fuse-userns`,
  `trap`, `sync` fallback); git-tracked writes return while git-ignored
  build directories stay warm on the remote host (pullable with
  `podswarm pull`).
* **Single system image ladder (`spec/07-spread.md`):** placement of one
  command (`M2`), exec-level process spreading (`M3`), and checkpointed
  work (`M6`).
* **Two protection axes (`spec/13-trust.md`):** boundary (`none`,
  `confined`, `sandbox`, `vm`) protects the host from tasks; shield
  (`none`, `private`, `guest`, `sealed`) protects tasks from the host,
  defaulting to `private` on remote machines.
* **Verify the specification tree:** run `sh spec/scripts/verify.sh` from
  `spec/` (checks formatting, id definitions, section pointers, JSON
  Schemas, and `spec/MANIFEST.sha256`).

## Relationship to PodUtils

* `PodUtils/podcrates`: shared `pod-*` crates pinned by git tag
  (`v0.86.0` as of 2026-12-01; the spec was authored against `v0.34.0`
  and `T-002` reconciles the delta). Seven shared crate names
  (`pod-proc`, `pod-tty`, `pod-fuse`, `pod-cas`, `pod-view`,
  `pod-attest`, `pod-ssh`) are reserved on crates.io per the owner ruling
  of 2026-11-13; every ask in `spec/21-crates.md` has a local fallback in
  `podswarm-*` crates so no milestone blocks on upstream crates.
* `PodUtils/podvm`: `guest` shield and `sandbox`/`vm` boundary execution
  (`V-1` to `V-8`).
* `PodUtils/podnet`: run network policies and pooled uplinks (`N-1` to
  `N-5`).
* `PodUtils/podssh`: `podssh://` road transport (distinct from `podssh
  each`, which stays in `podssh`).

## Documents

* [AGENTS.md](AGENTS.md)
* [spec/README.md](spec/README.md)
* [spec/00-summary.md](spec/00-summary.md)
* [spec/22-roadmap.md](spec/22-roadmap.md)
* [spec/26-risks-and-rulings.md](spec/26-risks-and-rulings.md)
* [docs/HANDOFF.md](docs/HANDOFF.md)
* [docs/decisions.md](docs/decisions.md)
* [docs/hosted-sessions.md](docs/hosted-sessions.md)
* [docs/maintenance.md](docs/maintenance.md)
* [TODO/PROGRESS.md](TODO/PROGRESS.md)
* [TODO/ROADMAP.md](TODO/ROADMAP.md)
* [SECURITY.md](SECURITY.md)

## License

0BSD ([LICENSE](LICENSE)).
