# Extending the Pack

Three extension points: **skills**, **sources** and **agent targets**.

## Add a skill

1. Create `skills/<name>/SKILL.md`:

```markdown
---
name: <name>
description: When to use this skill (one sentence, task-oriented).
version: 0.1.0
domain: core          # core | async | web | ui | data | tooling
triggers: [keyword, phrase]
requires: [rust-core]
related: [rust-async]
sources: [rust-book]
---

# <Name>

## Mental model
...
## Golden path
...
## Common pitfalls
| Symptom | Cause | Fix |
```

2. Add it to the router `SKILL.md` (`related`).
3. Add a case to `evals/golden.toml`.
4. Verify:

```bash
cargo run -p ruststack -- validate
cargo run -p ruststack -- eval
cargo run -p ruststack -- install --target all --dest /tmp/agents --force
```

Contract enforced by `validate`: frontmatter parses, `name` equals the
directory, `description` is non-empty, `triggers` is non-empty, `requires` /
`related` point to existing skills, `sources` exist in `sources.toml`.

## Add a knowledge source

1. Append an entry to `sources/sources.toml` (see
   [Knowledge Synchronization](knowledge-sync.md) for the schema).
2. Prefer canonical Markdown over rendered HTML (official repo, `llms.txt`,
   RSS, crates.io API).
3. Declare the license and a valid domain.
4. Fetch and inspect:

```bash
cargo run -p ruststack -- validate
cargo run -p ruststack -- fetch --source <id>
cargo run -p ruststack -- index
```

A zero-match source is a failure: fix the `include` globs or the URL.

## Add an agent target

Code change in `tools/ruststack`:

1. `install.rs`: add a `Target` variant, its name in `parse`, include it in
   `all()`, map its files in `adapter_files` and (if it supports skills) in
   `skills_root`.
2. `adapters/`: add the template file.
3. `validate.rs`: add the template to `REQUIRED_ADAPTERS`.
4. `docs/public/guides/installation.md`: document the layout.
5. Test: unit test in `install.rs` + integration run:

```bash
cargo run -p ruststack -- install --target <new> --dest /tmp/agents --check
```

## Add a golden evaluation

```toml
[[case]]
id = "unique-id"
prompt = "the task an agent would receive"
skill = "dioxus"
expect_triggers = ["dioxus", "server function"]
expect_reference_terms = ["dioxus"]   # optional: skipped without a snapshot
```

Then `ruststack eval`. Cases fail when the routed skill is missing, a trigger
is absent or a reference term is missing from an existing snapshot.

## Before opening a PR

```bash
scripts/quality-gate.sh
```

Rust code fences in authored Markdown are syntax-checked by `lint`; keep them
parseable or mark pseudo-code as ```text.
