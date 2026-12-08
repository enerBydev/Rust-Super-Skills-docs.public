# Rust-Super-Skills — Public Documentation

Official documentation for the **Rust-Super-Skills** knowledge pack: a living,
portable set of Agent Skills covering the Rust fullstack ecosystem (language,
async, web, Dioxus, data and tooling) for OpenCode, Claude Code, Codex, Gemini
CLI, Cursor and GitHub Copilot.

Main repository: <https://github.com/enerBydev/Rust-Super-Skills>

## Index

| Section | What you find |
|---|---|
| [Architecture](architecture/overview.md) | Layers, data flow, context-budget design |
| [File manifest](architecture/file-manifest.md) | Every file: purpose and how it is verified |
| [Decisions](architecture/decisions/) | ADRs with context and consequences |
| [Getting started](guides/getting-started.md) | From clone to installed skills |
| [Installation](guides/installation.md) | What is written for each agent CLI |
| [Knowledge sync](guides/knowledge-sync.md) | Sources, fetch modes, weekly PR pipeline |
| [Extending](guides/extending.md) | Add a skill, a source or an adapter |
| [CLI reference](reference/cli.md) | `ruststack` commands, flags, exit codes |
| [Sources](reference/sources.md) | Canonical upstream documentation |
| [Observability](observability.md) | Monitor, measure, trace, observe, test |
| [Roadmap](plan/roadmap.md) | Phases delivered and next steps |
| [Security](security.md) | Trust model for ingested documentation |

## Quickstart

```bash
git clone --recurse-submodules https://github.com/enerBydev/Rust-Super-Skills.git
cd Rust-Super-Skills
cargo build --workspace
cargo run -p ruststack -- validate
cargo run -p ruststack -- install --target all --dest /tmp/agents
```

## License

The pack is distributed under MIT OR Apache-2.0. Ingested knowledge keeps the
license of its upstream source; see `references/INDEX.md` and the lockfile for
provenance.
