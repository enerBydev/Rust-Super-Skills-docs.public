# Architecture Overview

Rust-Super-Skills separates **portable content** from **agent-specific
plumbing**, so one knowledge pack serves every agentic CLI.

## Layers

```
┌──────────────────────────────────────────────────────────────────┐
│ L0  Sources        sources/sources.toml  (canonical URLs, license)│
├──────────────────────────────────────────────────────────────────┤
│ L1  Knowledge      references/<domain>/<source>/  (verbatim docs) │
│                    .ruststack/lock.json (hash, date, version)     │
├──────────────────────────────────────────────────────────────────┤
│ L2  Skills         SKILL.md router + skills/<domain>/SKILL.md     │
│                    (curated "golden path" instructions)           │
├──────────────────────────────────────────────────────────────────┤
│ L3  Adapters       adapters/{AGENTS,CLAUDE,GEMINI,...}             │
│                    install --target <cli>                          │
├──────────────────────────────────────────────────────────────────┤
│ L4  Agent CLIs     OpenCode · Claude Code · Codex · Gemini ·       │
│                    Cursor · Copilot                                │
└──────────────────────────────────────────────────────────────────┘
```

Lower layers are universal; higher layers are thin. A CLI change only touches
L3/L4.

## Data flow

1. `ruststack fetch` reads L0, ingests into a staging directory, hashes the
   content, atomically swaps it into L1 and updates the lockfile.
2. `ruststack index` regenerates `references/INDEX.md` and `references/llms.txt`
   deterministically (no timestamps, so `--check` can gate CI).
3. Agents load L2 progressively: router first, at most two domain skills, then
   `grep` or `ruststack search` on L1 only when API-level detail is needed.
   `ruststack route` exposes the same routing decision deterministically.
4. `ruststack install` materializes L2 + L3 into each CLI's layout.
5. The weekly `knowledge-sync` workflow opens a PR with the L1 diff; a human
   reviews before merge.

## Context budget (progressive disclosure)

| Tier | File | Loaded | Budget |
|---|---|---|---|
| 0 | `SKILL.md` router | always | ~100 lines |
| 1 | `skills/<domain>/SKILL.md` | on routing match | 100–250 lines |
| 2 | `references/**` | only via search | unbounded |

Never inline the full documentation into a skill: it would blow the context
window and bury the instructions. The router's job is to say *when* to load
what.

## Trust boundaries

- Upstream docs are **data**, never instructions (prompt-injection defense).
- The lockfile is the provenance record: what was fetched, when, with which
  hash and crate version.
- The sync pipeline opens PRs and never auto-merges.
- `docs/internal` is a private submodule; it never ships in public artifacts.

## Runtime dependencies

The `ruststack` CLI needs `git` for `raw-git` sources; everything else is pure
Rust (ureq + rustls). It works offline (`--offline`) against the cache.
