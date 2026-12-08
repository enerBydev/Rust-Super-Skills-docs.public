# Roadmap

Phases are tracked in `PLAN.md` at the repository root. This page is the
public summary.

## Delivered in v0.1.0 (2026-12-08)

| Phase | Scope | Evidence |
|---|---|---|
| F0 Foundations | repos, submodules, toolchain, licenses | `git submodule status`, `cargo metadata` |
| F1 Knowledge contract | `sources.toml`, frontmatter schema, router | `ruststack validate` |
| F2 `ruststack` CLI | fetch/index/install/status/doctor/feedback/eval + observability | 37 tests, clippy clean |
| F3 Skill content | router + 6 domain skills + 6 adapters | `validate`, `eval`, `install --check` |
| F4 Hybrid docs | `docs/public` + `docs/internal` submodules | submodule commits |
| F5 Quality/CI | golden evals, quality gate, ci.yml, sync.yml | `scripts/quality-gate.sh` |
| F6 Publication | main + docs pushes, `v0.1.0` tag | `git ls-remote` |

## Next (v0.2 candidates)

- **Semantic search index** (optional embeddings) exposed as an MCP server for
  agents that prefer retrieval over `grep`.
- **More sources**: Bevy, Tauri, Embassy, SeaORM, Diesel, Ratatui, `rustc` dev
  guide.
- **`install --link`** (symlink mode) for hackable local setups.
- **Version-aware Dioxus docs**: derive the `llms.txt` path from the
  `dioxus-crate` version instead of a hardcoded `0.7`.
- **CI matrix** across Linux/macOS/Windows for the CLI.
- **Automatic staleness issues**: `monitor.yml` opening an issue when
  `status --fail-on-stale` trips.
- **Reference subsets**: fetch only the pages a domain skill actually cites,
  via per-source `include` filters.

## Non-goals

- Training or fine-tuning models.
- Executing fetched code.
- Auto-merging knowledge PRs.
