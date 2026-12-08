# ADR 0003 — The pipeline tool is written in Rust

- **Status:** accepted
- **Date:** 2026-12-08

## Context

The pipeline (fetch, hash, index, install, validate, status, eval) could be
shell scripts, Python or Rust. The project targets the Rust ecosystem and must
be distributable to Rust developers.

## Decision

Implement `ruststack` as a Rust workspace member (`tools/ruststack`) using
Tokio-free blocking I/O (`ureq`), `clap`, `serde`/`toml`, `tracing` and
`walkdir`.

## Rationale

- **Dogfooding:** the pack ships Rust guidance; its tool must be Rust.
- **Single static binary:** no runtime to install on contributors' machines.
- **Testability:** injected HTTP transport, typed config, unit + integration
  tests in `cargo test`.
- **Cross-platform:** no bash dependency on Windows.

## Consequences

- Longer first build than a shell script (mitigated by `rust-cache` in CI).
- Contributors need a Rust toolchain (documented in the README).
- The tool doubles as an executable example of the conventions the skills
  teach (thiserror/anyhow split, tracing, `-D warnings` clippy, table-driven
  tests).
