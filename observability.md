# Observability

The five pillars are implemented as concrete artifacts, not aspirations.

| Pillar | Implementation | Artifact / command |
|---|---|---|
| **Monitor** | freshness + health checks, weekly sync, version-drift issues | `ruststack status`, `status --fail-on-stale`, `doctor`, `sync.yml` |
| **Measure** | one JSONL line per command run, aggregated on demand | `.ruststack/metrics.jsonl`, `ruststack metrics` |
| **Trace** | `tracing` spans and events | stderr, `RUSTSTACK_LOG=debug` |
| **Observe** | stable JSON reports + provenance + deterministic retrieval | `--json`, `references/INDEX.md`, `.ruststack/lock.json`, `ruststack search`, `ruststack route`, `ruststack verify` |
| **Test** | unit, integration, golden evals, lint, injection scan, CI gate | `cargo test`, `ruststack eval`, `ruststack lint`, `ruststack scan --strict`, `index --check`, `scripts/quality-gate.sh` |

## Measure: metrics schema

Each run appends:

```json
{"command":"fetch","started_at":"2026-12-08T07:06:38Z","duration_ms":1204,
 "counters":{"bytes_fetched":416283,"files_fetched":23,"sources_fetched":3,
 "sources_failed":1,"sources_selected":4},"errors":1}
```

Aggregate with `jq`:

```bash
jq -s 'group_by(.command)
  | map({command: .[0].command, runs: length,
         errors: (map(.errors) | add),
         ms: (map(.duration_ms) | add)})' .ruststack/metrics.jsonl
```

The file is git-ignored (ephemeral). CI keeps it as a build artifact when
needed.

## Trace: logging contract

- Destination: stderr (stdout stays parseable).
- Default filter: `info`; override with `RUSTSTACK_LOG` (e.g. `debug`).
- Stable fields: `source` (source id), `mode` (fetch mode), `elapsed_ms`,
  `error`.
- ANSI colors only when stderr is a terminal.

## Observe: stable reports

`--json` emits one document per command with documented types
(`ValidateReport`, `FetchReport`, `IndexReport`, `InstallReport`,
`StatusReport`, `DoctorReport`, `EvalReport`). `status --json` is exercised by
the integration test suite, so field drift breaks CI.

## Test: what is covered where

| Layer | Where | Count |
|---|---|---|
| Frontmatter parser | `frontmatter.rs` | 4 |
| Config registry | `config.rs` | 5 |
| Project discovery | `project.rs` | 2 |
| Ingestion (fake HTTP, local git, retry) | `fetch.rs` | 22 |
| Index determinism | `index.rs` | 5 |
| Install plans | `install.rs` | 11 |
| Skill generator | `new_skill.rs` | 6 |
| Status/doctor | `status.rs` | 2 |
| Feedback | `feedback.rs` | 2 |
| Evals | `eval.rs` | 5 |
| Authored Markdown lint | `lint.rs` | 7 |
| Version drift | `versions.rs` | 3 |
| Deterministic routing | `route.rs` | 5 |
| Knowledge search | `search.rs` | 4 |
| Injection scan | `scan.rs` | 9 |
| Lockfile verification | `verify.rs` | 7 |
| Third-party notice | `notice.rs` | 4 |
| Contract validation | `validate.rs` | 2 |
| Metrics | `metrics.rs` | 2 |
| CLI end-to-end | `tests/cli.rs` | 10 |

Total: **125 tests** (107 unit + 18 integration).

## Operating checklist

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo run -p ruststack -- validate
cargo run -p ruststack -- index --check
cargo run -p ruststack -- verify
cargo run -p ruststack -- eval
cargo run -p ruststack -- lint
cargo run -p ruststack -- scan --strict
cargo run -p ruststack -- doctor
```

`scripts/quality-gate.sh` runs exactly this sequence.
