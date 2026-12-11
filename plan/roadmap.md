# Roadmap

Phases are tracked in `PLAN.md` at the repository root. This page is the
public summary.

## Delivered in v0.1.0 (2026-12-08)

| Phase | Scope | Evidence |
|---|---|---|
| F0 Foundations | repos, submodules, toolchain, licenses | `git submodule status`, `cargo metadata` |
| F1 Knowledge contract | `sources.toml`, frontmatter schema, router | `ruststack validate` |
| F2 `ruststack` CLI | fetch/index/install/status/doctor/feedback/eval/lint/version-drift/search/route/scan/verify/metrics/notice + observability | 125 tests, clippy clean |
| F3 Skill content | router + 6 domain skills + 6 adapters | `validate`, `eval`, `install --check` |
| F4 Hybrid docs | `docs/public` + `docs/internal` submodules | submodule commits |
| F5 Quality/CI | golden evals, quality gate, ci.yml, sync.yml | `scripts/quality-gate.sh` |
| F6 Publication | main + docs pushes, `v0.1.0` tag | `git ls-remote` |

## Feedback round (2026-12-08)

Derived from the isolated sandbox test and review of the living pipeline:

- `ruststack search`: deterministic retrieval over the snapshot.
- `ruststack route`: deterministic skill ranking from trigger metadata.
- `ruststack scan --strict`: prompt-injection marker gate over fetched content.
- Rust snippet syntax validation in `lint` (rustfmt, no name resolution).
- Installed references now live at `<dest>/references/`, matching what skills
  say (previously `<dest>/rust-super-skills-references/`).
- Router clarifies that `requires` is prerequisite knowledge, not transitive
  loading (the two-skill budget still holds).
- Dioxus full-text source (`llms-full.txt`) after agents had to leave the pack
  for API details.
- Multi-agent validation: 5/5 OpenCode probes routed correctly, Codex routed
  correctly, injection probe rejected the payload.
- HTTP retries with exponential backoff and per-request timeouts.
- `ruststack verify` re-hashes the snapshot against the lockfile (CI gate).
- `ruststack metrics` aggregates runs and latency percentiles.
- Install manifest with pack version and targets.
- CI matrix across Linux, macOS and Windows with LF normalization.
- Scan v2 with severity, zero-width normalization and reviewed waivers.
- Sparse checkout with exact matched paths for raw-git sources.
- `fetch --prune`, `ruststack notice` and `install --with-cli`.
- Word-boundary routing and non-vacuous eval expectations.
- Branch protection on `main` with the CI matrix as required checks.
- MSRV 1.88 declared and checked in CI.
- Seven more official Rust documentation sources (Cargo, rustc, Clippy,
  Edition Guide, API Guidelines, Style Guide, Unsafe Code Guidelines).
- Criterion benchmarks for the core paths.
- Bundle size budget for `install --with-references`.
- Dependabot, staleness monitor workflow, issue/PR templates and CODEOWNERS.

## Next (v0.2 candidates)

- **Full snippet compilation harness**: compile opt-in `rust,compile` blocks
  with a scratch crate; `lint` already validates syntax with rustfmt.
- **Semantic search index** (optional embeddings) exposed as an MCP server for
  agents that prefer retrieval over `grep`.
- **More sources**: Bevy, Tauri, Embassy, SeaORM, Diesel, Ratatui, `rustc` dev
  guide.
- **`install --link`** (symlink mode) for hackable local setups.
- **Version-aware Dioxus docs**: derive the `llms.txt` path from the
  `dioxus-crate` version instead of a hardcoded `0.7`.
- **CI matrix** across Linux/macOS/Windows for the CLI.
- **Automatic staleness issues**: `monitor.yml` opening an issue when
  `status --fail-on-stale` trips (version drift already opens one).
- **Reference subsets**: fetch only the pages a domain skill actually cites,
  via per-source `include` filters.

## Non-goals

- Training or fine-tuning models.
- Executing fetched code.
- Auto-merging knowledge PRs.
