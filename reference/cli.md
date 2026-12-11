# `ruststack` CLI Reference

Binary: `tools/ruststack` (workspace member). Build with
`cargo build -p ruststack`; run with `cargo run -p ruststack -- <args>`.

```text
ruststack [--root <path>] [--json] <command>
```

Global options:

| Option | Meaning |
|---|---|
| `--root <path>` | Project root. Default: nearest ancestor containing `SKILL.md` and `sources/sources.toml` |
| `--json` | Machine-readable report on stdout (logs stay on stderr) |
| `--help`, `--version` | Usage / version |

Environment: `RUSTSTACK_LOG` sets the tracing filter (`error`, `warn`,
`info` default, `debug`, `trace`, or a full `EnvFilter` directive such as
`ruststack=debug`).

## Commands

### `validate`

Checks `sources.toml` semantics, every `skills/*/SKILL.md` frontmatter, the
router, cross-references, required adapter templates and golden cases.
Exit `1` if any error is reported.

### `fetch [--source <id>]... [--dry-run] [--offline] [--allow-partial] [--report <path>] [--prune]`

Ingests selected sources (all enabled by default), updates
`.ruststack/lock.json`, and writes `references/<domain>/<id>/`.
HTTP requests use a 30 s timeout and up to 3 attempts with exponential
backoff. `--report` appends a Markdown summary to a file (used for
`SYNC_LOG.md`) only when something was fetched, failed or pruned. `--prune`
removes references trees and lock entries of sources that are no longer
declared or are disabled (`--dry-run` reports without deleting).
Exit `1` if any source failed and `--allow-partial` is absent.

### `index [--check]`

Writes `references/INDEX.md` and `references/llms.txt`. With `--check`, writes
nothing and exits `1` when the committed files are stale.

### `install [--target <t>]... [--dest <path>] [--force] [--check] [--with-references] [--with-cli] [--max-bundle-bytes <bytes>]`

Materializes skills and adapters. Targets: `all`, `opencode`, `claude`,
`codex`, `gemini`, `cursor`, `copilot` (default `all`). `--dest` defaults to
the project root. `--check` verifies without writing. `--force` overwrites
differences. `--with-references` copies the knowledge snapshot;
`--with-cli` ships the running `ruststack` binary under
`.rust-super-skills/bin/` so helpers work without a global install.
`--max-bundle-bytes` overrides the pack budget (`max_bundle_bytes`, default
64 MiB) for the references bundle.
Exit `1` on conflicts or missing files.

### `status [--fail-on-stale]`

Prints declared sources, fetch dates, age, staleness, sizes, crate versions,
skills count, docs submodule presence, inbox size and the last metrics entry.
`--fail-on-stale` exits `1` when any source exceeds `stale_after_days`.

### `doctor`

Environment and structure checks (`git`, `cargo`, contract, references,
lockfile, freshness, docs submodules, inbox). Exit `1` only on failed checks;
warnings do not fail.

### `feedback <message> [--kind gap|outdated|idea|bug]`

Appends a timestamped JSONL entry to `inbox/feedback.jsonl`. Exit `1` on an
unknown kind or an empty message.

### `lint [--online]`

Checks every authored Markdown file: local link targets must exist, code
fences must be balanced, and Rust snippets must parse (checked with `rustfmt`,
wrapped in `fn main` unless they look like a full crate). Fetched references
are excluded (upstream content is not ours to fix). `--online` additionally
requests external `http(s)` links. Exit `1` on broken links, fence or snippet
errors.

### `version-drift --base <lock.json> [--fail-on-drift]`

Compares crate versions in the current lockfile against a baseline (for
example `git show HEAD:.ruststack/lock.json`). A change of compatibility line
(`0.7 → 0.8`, `1.x → 2.x`) is drift; patch bumps are not. `--fail-on-drift`
exits `1`, which the sync workflow turns into a GitHub issue.

### `new-skill <name> [--domain <domain>]`

Scaffolds `skills/<name>/SKILL.md`, appends the skill to the router's `related`
list and adds a routing case to `evals/golden.toml`. `name` is a slug (at least
one alphanumeric, no leading/trailing `-`, no `--`); `--domain` defaults to
`core` and must be a skill domain (not `meta`). Refuses duplicates and rolls
back on write errors. The generated description is an actionable TODO.

### `search <query> [--domain <d>] [--source <id>] [--limit N]`

Case-insensitive full-text search over `references/`, with optional domain and
source filters. Prints `path:line: text` hits (default limit 50, `0` = all).

### `route <query> [--limit N]`

Ranks domain skills for a task description using their trigger metadata and
prints the best candidates (default 2, matching the router's rule). It is the
deterministic version of the routing table: useful to verify a decision.

### `scan [--strict]`

Heuristically scans `references/` for prompt-injection markers with severity
levels (High/Medium). Text is lowercased and zero-width characters are
stripped before matching. Reviewed exceptions live in
`security/scan-waivers.toml` (exact path + pattern + reason) and are reported
separately. Advisory by default; `--strict` exits `1` only on unwaived
High-severity markers. It is a warning system, not a guarantee: human review
of sync PRs remains the control.

### `notice [--check]`

Generates `NOTICE.md` deterministically from `sources/sources.toml` and the
lockfile: every source with its upstream URL, declared license and fetch date.
`--check` compares without writing and exits `1` when stale (CI gate).

### `metrics`

Aggregates `.ruststack/metrics.jsonl` per command: runs, errors, total and
average milliseconds, p50 and p95. Pure local observability.

### `verify [--digest <hex>]`

Re-hashes the knowledge snapshot and compares it with `.ruststack/lock.json`
(manual edits, corruption, missing files). Exit `1` on any issue.

It also computes a canonical digest of the lockfile (SHA-256 over the entries
sorted by source id, covering id, fetch date, content hash, file and byte
counts and crate version) and prints it as `digest: <hex>`. With
`--digest <hex>` (or the `RUSTSTACK_LOCK_DIGEST` environment variable when the
flag is absent) the digest is compared with that external anchor,
case-insensitively: a mismatch adds a `lockfile` issue and exits `1`. The
anchor is what catches a coordinated edit of both the snapshot and the
lockfile, which per-file hashes alone cannot detect. The JSON report includes
`digest`, `expected_digest` and `digest_ok`.

### `eval`

Runs `evals/golden.toml`: skill file exists, expected trigger substrings are
in the frontmatter, and expected terms appear in the domain snapshot when one
exists. Exit `1` on failed cases.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success (warnings allowed) |
| `1` | Contract violation, failed source/case/check, conflicts, stale index |
| `2` | CLI usage error (clap) |

## JSON reports

Every command with `--json` emits a single JSON document: `ValidateReport`,
`FetchReport`, `IndexReport`, `InstallReport`, `StatusReport`, `DoctorReport`,
`EvalReport`, `LintReport`, `VersionDriftReport`, `SearchReport`,
`RouteReport`, `ScanReport`, `VerifyReport`, `NoticeReport`, `CommandStats`
or `{"recorded": "<path>"}`.
Field names are stable and covered by integration tests (`status --json` is
parsed in `tests/cli.rs`).
