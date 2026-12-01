# Index

Each entry of the work record, one row each, sorted by id. The entry is in
the area file that its row links.

`TODO/PROGRESS.md` has the only work order. `TODO/RULES.md` gives the
rules of the record. `TODO/issues.md` maps each GitHub issue to its
entries.

## Values

**Priority.**

- **P0**: correctness fails, data is lost, or the process stops.
- **P1**: foundation or first-release work.
- **P2**: later milestone capability.
- **P3**: follow-on improvement.

**Effort.** S is less than one day. M is some days. L is one week.

**Status.** `open`, `partial`, `blocked`, or `done` (`TODO/RULES.md`).

**Milestone.** `M0` to `M3`, as in `TODO/ROADMAP.md`.

**Category.** `defect`, `feature`, `measurement`, `release`, `chore`,
`research`, or `docs`.

## Entries

**6 entries: 6 open, 0 partial, 0 blocked, 0 done.**

| Priority | open | partial | blocked | done | total |
| --- | --- | --- | --- | --- | --- |
| P0 | 0 | 0 | 0 | 0 | 0 |
| P1 | 4 | 0 | 0 | 0 | 4 |
| P2 | 2 | 0 | 0 | 0 | 2 |
| P3 | 0 | 0 | 0 | 0 | 0 |
| **All** | 6 | 0 | 0 | 0 | 6 |

| ID | Priority | Effort | Milestone | Category | Status | Item |
| --- | --- | --- | --- | --- | --- | --- |
| [T-001](bootstrap.md) | P1 | M | M0 | chore | open | Bootstrap podswarm workspace, static musl CI, spec gate, release workflows, manual, lab, and installer |
| [T-002](core.md) | P1 | M | M0 | feature | open | Refresh podcrates pin from v0.34.0 to v0.86.0+ and reconcile the 33 PodUtils asks (GitHub #1) |
| [T-003](core.md) | P1 | L | M0 | feature | open | Implement spec M0 local core, simulation harness, executor, and HyperShell CLI (GitHub #1) |
| [T-004](core.md) | P1 | L | M1 | feature | open | Implement spec M1 single remote machine run, holder, live view, and shield private (GitHub #1) |
| [T-005](core.md) | P2 | L | M2 | feature | open | Implement pool placement, exec spreading, durable coordinator swarm, and checkpoints (GitHub #1) |
| [T-006](core.md) | P2 | L | M3 | feature | open | Implement confined boundary, podnet policies, guest and sealed shields, and multi-platform workers (GitHub #1) |
