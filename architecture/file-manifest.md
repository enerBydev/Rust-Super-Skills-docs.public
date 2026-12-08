# File Manifest

Every file exists for a reason, and every reason is verifiable. This manifest
is the audit trail for the repository.

**Coverage policy.** Hand-written, stable files are listed individually.
Generated trees (`references/**`, `.ruststack/lock.json`) are covered by a
pattern row plus their generator and checker: the lockfile records a hash per
source and `index --check` proves the manifests match the tree, so per-file
listing would be redundant and would rot weekly. Runtime artifacts
(`.ruststack/metrics.jsonl`, `inbox/feedback.jsonl`) are git-ignored and
covered by their module tests.

## Repository root

| Path | Kind | Purpose | Verification |
|---|---|---|---|
| `SKILL.md` | skill (router) | Entry point: routing table, loading protocol, trust rules | `ruststack validate` (name/related/triggers), `install` copies it, `eval` routes through it |
| `PLAN.md` | plan | Canonical phased plan, acceptance criteria, quality pillars, risks | Reviewed at each phase; roadmap mirrors it |
| `README.md` | doc | Public entry: what, quickstart, layout, docs links | Quickstart commands are exercised by the QA checklist |
| `VERSION` | metadata | Single release version (`0.1.0`) | Release runbook bumps it together with `CHANGELOG.md` and the tag |
| `CHANGELOG.md` | doc | Keep-a-Changelog history | Release process appends before tagging |
| `SYNC_LOG.md` | generated doc | Markdown summary appended by `fetch --report` in CI | `fetch --report` unit test; sync workflow |
| `CONTRIBUTING.md` | doc | Workflow, frontmatter contract, source/skill extension rules | Referenced by docs and PR template expectations |
| `SECURITY.md` | doc | Disclosure policy and threat-model summary | Reviewed with the internal threat model |
| `LICENSE-MIT` | legal | Dual license option 1 | Matches `Cargo.toml` `license` |
| `LICENSE-APACHE` | legal | Dual license option 2 (canonical Apache text) | Matches `Cargo.toml` `license` |
| `Cargo.toml` | build | Workspace root: members, shared edition/version/license | `cargo metadata --no-deps` |
| `Cargo.lock` | build | Reproducible dependency resolution (committed: binaries) | `cargo build --locked` |
| `rust-toolchain.toml` | build | Stable channel + rustfmt/clippy | `rustup show`, CI uses stable |
| `.editorconfig` | config | Whitespace/charset baseline (2 spaces, 4 for Rust) | `cargo fmt --check` agrees for Rust |
| `.gitattributes` | config | Forces LF on every platform so hashes/index match | Windows CI + `index --check` |
| `.gitignore` | config | Excludes build, fetch cache, metrics, local feedback | `git status --ignored` |
| `.gitmodules` | config | Submodule URLs: public docs (HTTPS), internal docs (SSH) | `git submodule status` |
| `.github/workflows/ci.yml` | CI | Gate on push/PR: fmt, clippy, test, validate, index, eval, doctor | Runs the same steps as `scripts/quality-gate.sh` |
| `.github/workflows/sync.yml` | CI | Weekly (Mon 06:00 UTC) or manual knowledge refresh → PR | `workflow_dispatch` + PR review policy |

## Knowledge contract and content

| Path | Kind | Purpose | Verification |
|---|---|---|---|
| `sources/sources.toml` | config | Allowlisted upstream sources with mode, domain, license, priority | `ruststack validate`; `fetch` per source |
| `skills/rust-core/SKILL.md` | skill | Language fundamentals: ownership, errors, traits, unsafe policy | `validate` + `eval` case `core-borrow-checker` + `install` |
| `skills/rust-async/SKILL.md` | skill | Tokio/futures: spawn, channels, `select!`, cancellation, backpressure | `validate` + `eval` case `async-cancellation` |
| `skills/rust-web/SKILL.md` | skill | Axum layering, extractors, errors, middleware, SQLx, shutdown, deploy | `validate` + `eval` case `web-axum-middleware` |
| `skills/dioxus/SKILL.md` | skill | RSX, components, signals, resources, router, server functions, SSR, `dx` | `validate` + `eval` case `dioxus-fullstack` |
| `skills/rust-data/SKILL.md` | skill | SQLx/Diesel/SeaORM choice, migrations, transactions, Polars | `validate` + `eval` case `data-sqlx-polars` |
| `skills/rust-tooling/SKILL.md` | skill | Cargo workspaces, fmt/clippy, testing pyramid, Miri, release, CI | `validate` + `eval` case `tooling-clippy-miri` |

## Adapters

| Path | Kind | Purpose | Verification |
|---|---|---|---|
| `adapters/AGENTS.md` | template | OpenCode/Codex/generic pointer to router and skills | `validate` requires it; `install --target opencode/codex` copies it |
| `adapters/CLAUDE.md` | template | Claude Code pointer (skills under `.claude/skills`) | `validate`; `install --target claude` |
| `adapters/GEMINI.md` | template | Gemini CLI pointer | `validate`; `install --target gemini` |
| `adapters/cursor/rust-super-skills.mdc` | template | Cursor rule (frontmatter + routing) | `validate`; `install --target cursor` |
| `adapters/copilot/copilot-instructions.md` | template | GitHub Copilot instructions | `validate`; `install --target copilot` |
| `adapters/commands/rust-sync.md` | template | `/rust-sync` command for OpenCode/Claude Code | `validate` requires it; `install` writes it to both command dirs |

## Evals, inbox and generated knowledge

| Path | Kind | Purpose | Verification |
|---|---|---|---|
| `evals/golden.toml` | test data | Six routing cases (one per skill) with expected triggers/terms | `ruststack eval`; `validate` checks referenced skills |
| `evals/README.md` | doc | Explains the deterministic harness and `skip` semantics | Mirrors `eval.rs` behavior |
| `inbox/README.md` | doc | Feedback channel usage | `feedback` writes next to it |
| `references/README.md` | doc | Layout and trust rules for the snapshot | Describes the generator output |
| `references/INDEX.md` | generated | Provenance inventory: domain, source, files, bytes, date, crate version, license | `ruststack index --check` (deterministic) |
| `references/llms.txt` | generated | Compact agent-facing map per domain | `ruststack index --check` |
| `references/<domain>/<source-id>/**` | generated | Verbatim fetched documents (Markdown/JSON/RSS) | `.ruststack/lock.json` hash + `INDEX.md` + `eval` term checks |

## Tooling: `tools/ruststack`

| Path | Kind | Purpose | Verification |
|---|---|---|---|
| `tools/ruststack/Cargo.toml` | build | Crate manifest: clap, serde, toml, tracing, ureq, sha2, walkdir, globset, chrono | `cargo build -p ruststack` |
| `src/lib.rs` | code | Module map and crate-level pipeline documentation | `cargo doc -p ruststack` |
| `src/main.rs` | code | CLI wiring, tracing init, metrics lifecycle, exit codes | `tests/cli.rs` |
| `src/cli.rs` | code | Clap command/flag contract | `ruststack --help`; docs/reference/cli.md |
| `src/config.rs` | code | `sources.toml` schema, defaults, semantic validation | 2 unit tests |
| `src/project.rs` | code | Pack discovery by `SKILL.md` + `sources/sources.toml` | 2 unit tests |
| `src/frontmatter.rs` | code | Dependency-free YAML-subset parser for skill metadata | 4 unit tests |
| `src/validate.rs` | code | Contract checks: sources, skills, router, adapters, evals | Unit-covered through fixtures; real-pack integration test |
| `src/fetch.rs` | code | Ingestion (raw-git/http/crates-api), retries with backoff, atomic staging, hashing, lockfile, injectable transport | 9 unit tests (fake HTTP, local git, retry) |
| `src/index.rs` | code | Deterministic `INDEX.md`/`llms.txt` generation, tree stats | 3 unit tests + `index --check` integration |
| `src/install.rs` | code | Target expansion, portable + native skill trees, plan de-duplication, write/check/force semantics | 6 unit tests + install integration |
| `src/status.rs` | code | Freshness report and doctor checks | 2 unit tests + `status --json` integration |
| `src/feedback.rs` | code | JSONL feedback append with kind/message validation | 2 unit tests + feedback integration |
| `src/lint.rs` | code | Authored-Markdown link, code-fence and Rust snippet syntax checks (rustfmt; online mode injectable) | 7 unit tests + `lint` integration |
| `src/route.rs` | code | Deterministic skill ranking from trigger metadata | 3 unit tests + `route` command |
| `src/scan.rs` | code | Heuristic prompt-injection markers in fetched knowledge | 2 unit tests + `scan --strict` gate |
| `src/search.rs` | code | Full-text search over references with domain/source filters | 3 unit tests + `search` command |
| `src/versions.rs` | code | Compatibility-line drift between lockfiles | 3 unit tests + `version-drift` command |
| `src/eval.rs` | code | Golden-case execution and domain snapshot term search | 3 unit tests + real-pack eval |
| `src/observability.rs` | code | Tracing subscriber (stderr, env filter, ANSI only on TTY) | Exercised by every CLI run |
| `src/metrics.rs` | code | JSONL run metrics, latest-run reader, per-command aggregates (p50/p95) | 2 unit tests |
| `src/verify.rs` | code | Re-hashes the snapshot against the lockfile | 3 unit tests + `verify` gate |
| `src/test_support.rs` | code (cfg(test)) | Shared temporary-pack fixture | Compiled only for tests |
| `tests/cli.rs` | test | End-to-end binary tests (real pack + broken pack) | `cargo test --workspace` |

## Submodules and runtime artifacts

| Path | Kind | Purpose | Verification |
|---|---|---|---|
| `docs/public` | gitlink → `enerBydev/Rust-Super-Skills-docs.public` | Public documentation (this repo) | `git submodule status` |
| `docs/internal` | gitlink → `enerBydev/Rust-Super-Skills-docs.internal` (private) | Devlog, threat model, release runbook | `git submodule status` (requires access) |
| `.ruststack/lock.json` | generated, committed | Provenance: hash, date, files, bytes, crate version per source | `fetch` writes it; `status`/`index` read it |
| `.ruststack/metrics.jsonl` | runtime, ignored | One metrics line per command run | `metrics.rs` test; `jq` examples |
| `inbox/feedback.jsonl` | runtime, ignored | Agent feedback awaiting curation | `feedback.rs` tests |
| `.cache/`, `target/` | runtime, ignored | Fetch cache and build output | `.gitignore` |

## Verification matrix

| Command | Proves |
|---|---|
| `cargo fmt --all -- --check` | formatting contract |
| `cargo clippy --workspace --all-targets -- -D warnings` | lint-clean code |
| `cargo test --workspace` | 59 unit + 6 integration tests |
| `ruststack validate` | sources, skills, router, adapters, evals are coherent |
| `ruststack index --check` | generated manifests match the snapshot |
| `ruststack verify` | snapshot files match the lockfile hashes |
| `ruststack eval` | routing metadata and reference coverage |
| `ruststack lint` | authored Markdown links resolve, code fences balanced, Rust snippets parse |
| `ruststack scan --strict` | no prompt-injection markers in the knowledge snapshot |
| `ruststack doctor` | environment, structure and freshness |
| `ruststack install --target all --dest <tmp> --check` | installed layout matches the pack |
| `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps` | public docs build cleanly |
| `scripts/quality-gate.sh` | all of the above, in order |
