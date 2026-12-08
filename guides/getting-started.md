# Getting Started

## Prerequisites

| Requirement | Why | Check |
|---|---|---|
| Rust stable | build `ruststack` | `rustc --version` |
| git | clone + `raw-git` ingestion | `git --version` |
| Network | first fetch | `curl -sI https://github.com` |

`rust-toolchain.toml` pins the stable channel with `rustfmt` and `clippy`.

## 1. Clone

```bash
git clone --recurse-submodules https://github.com/enerBydev/Rust-Super-Skills.git
cd Rust-Super-Skills
# already cloned without submodules?
git submodule update --init --recursive
```

`docs/internal` is private: without access, skip it:

```bash
git submodule update --init docs/public
```

## 2. Build and validate

```bash
cargo build --workspace
cargo run -p ruststack -- validate
```

Expected: `validate: 22 sources, 6 skills, 0 errors, 0 warnings`.

## 3. Fetch knowledge (optional but recommended)

```bash
# everything declared in sources/sources.toml
cargo run -p ruststack -- fetch --allow-partial

# or a focused subset
cargo run -p ruststack -- fetch --source dioxus-docs --source axum --source rust-book

# regenerate agent-facing manifests
cargo run -p ruststack -- index
```

Fetched content lands in `references/<domain>/<source-id>/` and is recorded in
`.ruststack/lock.json`.

## 4. Install into your agent

```bash
# one CLI
cargo run -p ruststack -- install --target opencode

# all supported layouts into a sandbox
cargo run -p ruststack -- install --target all --dest /tmp/agents

# verify an installation
cargo run -p ruststack -- install --target claude --check
```

See [Installation](installation.md) for the exact files written per target.

## 5. Know the state of the pack

```bash
cargo run -p ruststack -- status      # freshness table
cargo run -p ruststack -- doctor      # environment + structure
cargo run -p ruststack -- eval        # golden routing checks
```

## Daily loop

```bash
scripts/quality-gate.sh   # fmt + clippy + tests + validate + index + eval + doctor
```

If a knowledge gap appears while using the pack:

```bash
cargo run -p ruststack -- feedback "axum middleware example is outdated" --kind outdated
```

Feedback is appended to `inbox/feedback.jsonl` for curation.
