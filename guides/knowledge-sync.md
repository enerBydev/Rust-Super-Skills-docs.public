# Knowledge Synchronization

The pack is *living*: canonical documentation is re-ingested, hashed and
reviewed on a schedule.

## Source registry

`sources/sources.toml` is the single source of truth. Every entry declares
`id`, `name`, `kind`, `domain`, `url`, `license`, `priority`, `tags`, `enabled`
and a `fetch` table.

```toml
[[source]]
id = "dioxus-docs"
name = "Dioxus documentation index"
kind = "docs"
domain = "ui"
url = "https://dioxuslabs.com/learn/0.7"
license = "MIT OR Apache-2.0"
priority = 1
tags = ["dioxus", "ui"]
enabled = true
fetch = { mode = "http", url = "https://dioxuslabs.com/learn/0.7/llms.txt", dest = "llms.txt" }
```

Domains: `core`, `async`, `web`, `ui`, `data`, `tooling`, `meta`.

## Fetch modes

| Mode | Fields | Behavior |
|---|---|---|
| `raw-git` | `repo`, `include` globs, optional `branch` | shallow clone/pull in `.cache/ruststack/git/<id>`, copy matching files |
| `http` | `url`, `dest` | download one document (llms.txt, RSS, JSON...) |
| `crates-api` | `krate` | query crates.io, store a canonical `crate.json` and the latest version in the lock |

`crates-api` keeps only `{id, max_stable_version, max_version}`, so volatile counters (`downloads`, `crates_cnt`) never dirty the lockfile or open spurious sync PRs.

Semantics:

- Files are written into a staging directory and atomically swapped, so a
  failed fetch never corrupts the previous snapshot.
- Content is hashed (SHA-256). Unchanged hashes keep the original `fetched_at`.
- `--dry-run` touches nothing; `--offline` reads only the cache;
  `--source <id>` filters; `--allow-partial` keeps exit code 0 when some
  sources fail.
- A source that matches zero files (wrong glob, moved docs) is reported as
  failed, not silently ignored.
- Files larger than `max_file_bytes` are skipped with a warning.

## Lockfile

`.ruststack/lock.json` is committed:

```json
{
  "version": 1,
  "sources": {
    "axum": {
      "fetched_at": "2026-12-08T07:06:39Z",
      "hash": "…",
      "files": 20,
      "bytes": 88075,
      "crate_version": null
    }
  }
}
```

It powers `status` (freshness), `index` (dates and versions) and provenance
audits (`git log -p .ruststack/lock.json`).

## Indexing

```bash
ruststack index          # write references/INDEX.md + llms.txt
ruststack index --check  # CI: exit 1 if stale
```

The output is deterministic (no timestamps), so a clean checkout always
reproduces it byte-for-byte.

## Automated refresh

`.github/workflows/sync.yml` runs every Monday at 06:00 UTC (or manually via
`workflow_dispatch`):

1. `fetch --allow-partial --report SYNC_LOG.md`
2. `index` and `notice`
3. `version-drift --base <HEAD lockfile>` (a compatibility-line change opens
   an issue for review)
4. if the tree changed: branch, commit, push, `gh pr create`

**Review policy:** the PR diff is untrusted content. A human checks that
changed documents are expected (upstream edits, new versions) before merge.
Nothing is auto-merged. `SYNC_LOG.md` records each sync's source outcomes.
`fetch --prune` is available but deliberately not wired into the automated
sync: pruning is a reviewed decision.

**CI gates on the pack:** `lint` (local links, code fences, Rust snippet
syntax), `scan --strict` (unwaived high-severity injection markers in the
snapshot), `verify` (snapshot hashes match the lockfile), `notice --check`,
`index --check` (manifests match) and `eval` (routing metadata).

## Freshness monitoring

```bash
ruststack status
ruststack status --fail-on-stale    # exit 1 when any source is older than stale_after_days
```

`stale_after_days` (default 60) lives in `[settings]`. `dioxus-docs` is
version-pinned: when `dioxus-crate` reports a new minor line, update the path
(comment in `sources.toml`).

## Licenses and provenance

Every source declares a license. Ingested text keeps its upstream license; the
pack's own content is MIT OR Apache-2.0. `references/INDEX.md` is the
human-readable provenance map.
