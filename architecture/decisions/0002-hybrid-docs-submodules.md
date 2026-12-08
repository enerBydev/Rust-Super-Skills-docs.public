# ADR 0002 — Hybrid documentation via git submodules

- **Status:** accepted
- **Date:** 2026-12-08

## Context

The project needs both a **public** face (architecture, guides, reference for
users and contributors) and **internal** records (devlog, threat model, release
runbooks, decisions that are not ready to publish). Keeping both in the main
repo would either leak internal notes or force awkward redaction. Two separate
repositories preserve clean history and access control.

## Decision

`docs/public` and `docs/internal` are git submodules:

| Path | Remote | Visibility |
|---|---|---|
| `docs/public` | `enerBydev/Rust-Super-Skills-docs.public` | public |
| `docs/internal` | `enerBydev/Rust-Super-Skills-docs.internal` | private |

Each docs repo is independently versioned, reviewable and CI-checkable. The
main repo pins a commit (gitlink) so a checkout is reproducible.

## Consequences

- Clone with `--recurse-submodules`; the internal submodule requires access.
- Public CI checks out without submodules; `doctor` treats missing docs as a
  warning, never a failure.
- Docs can be published (e.g. as a static site) from their own repo without
  touching the code repo.
- Two extra push steps in the release process (documented in the internal
  runbook).
