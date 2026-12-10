# Canonical Sources

Declared in `sources/sources.toml` (30 entries). Domains: `core`, `async`,
`web`, `ui`, `data`, `tooling`, `meta` (versions, releases, news).

## Language and core

| Id | Upstream | Mode | License |
|---|---|---|---|
| `rust-book` | <https://github.com/rust-lang/book> | raw-git | MIT OR Apache-2.0 |
| `rust-reference` | <https://github.com/rust-lang/reference> | raw-git | MIT OR Apache-2.0 |
| `rustonomicon` | <https://github.com/rust-lang/nomicon> | raw-git | MIT OR Apache-2.0 |
| `rust-embedded-book` | <https://github.com/rust-embedded/book> | raw-git | MIT OR Apache-2.0 |
| `thiserror` | <https://github.com/dtolnay/thiserror> | raw-git | MIT OR Apache-2.0 |
| `anyhow` | <https://github.com/dtolnay/anyhow> | raw-git | MIT OR Apache-2.0 |
| `edition-guide` | <https://github.com/rust-lang/edition-guide> | raw-git | MIT OR Apache-2.0 |
| `api-guidelines` | <https://github.com/rust-lang/api-guidelines> | raw-git | MIT OR Apache-2.0 |
| `style-guide` | <https://github.com/rust-lang/rust> (style guide) | raw-git | MIT OR Apache-2.0 |
| `unsafe-code-guidelines` | <https://github.com/rust-lang/unsafe-code-guidelines> | raw-git | MIT OR Apache-2.0 |

## Async

| Id | Upstream | Mode | License |
|---|---|---|---|
| `async-book` | <https://github.com/rust-lang/async-book> | raw-git | MIT OR Apache-2.0 |
| `tokio-tutorial` | <https://github.com/tokio-rs/website> | raw-git | MIT |

## Web and data

| Id | Upstream | Mode | License |
|---|---|---|---|
| `axum` | <https://github.com/tokio-rs/axum> | raw-git | MIT |
| `serde` | <https://github.com/serde-rs/serde> | raw-git | MIT OR Apache-2.0 |
| `sqlx` | <https://github.com/launchbadge/sqlx> | raw-git | MIT OR Apache-2.0 |
| `polars` | <https://github.com/pola-rs/polars> | raw-git | MIT |

## UI

| Id | Upstream | Mode | License |
|---|---|---|---|
| `dioxus-docs` | <https://dioxuslabs.com/learn/0.7/llms.txt> | http | MIT OR Apache-2.0 |
| `dioxus-docs-full` | <https://dioxuslabs.com/learn/0.7/llms-full.txt> | http | MIT OR Apache-2.0 |
| `dioxus-repo` | <https://github.com/DioxusLabs/dioxus> | raw-git | MIT OR Apache-2.0 |
| `leptos-book` | <https://github.com/leptos-rs/book> | raw-git | MIT |
| `wasm-bindgen` | <https://github.com/rustwasm/wasm-bindgen> | raw-git | MIT OR Apache-2.0 |

## Tooling

| Id | Upstream | Mode | License |
|---|---|---|---|
| `clap` | <https://github.com/clap-rs/clap> | raw-git | MIT OR Apache-2.0 |
| `cargo-book` | <https://github.com/rust-lang/cargo> | raw-git | MIT OR Apache-2.0 |
| `clippy-book` | <https://github.com/rust-lang/rust-clippy> | raw-git | MIT OR Apache-2.0 |
| `rustc-book` | <https://github.com/rust-lang/rust> (rustc book) | raw-git | MIT OR Apache-2.0 |

## Meta (freshness signals)

| Id | Upstream | Mode | License |
|---|---|---|---|
| `rust-blog` | <https://blog.rust-lang.org/feed.xml> | http | MIT OR Apache-2.0 |
| `this-week-in-rust` | <https://this-week-in-rust.org/rss.xml> | http | CC-BY-SA-4.0 |
| `dioxus-crate` | <https://crates.io/crates/dioxus> | crates-api | MIT OR Apache-2.0 |
| `axum-crate` | <https://crates.io/crates/axum> | crates-api | MIT |
| `tokio-crate` | <https://crates.io/crates/tokio> | crates-api | MIT |

## Selection rules

1. Official upstream only (project org or docs site).
2. Prefer Markdown sources (book `src/`, `llms.txt`, RSS) over scraped HTML.
3. Declare a license; never ingest unlicensed content.
4. Version-pinned docs are allowed but must carry a bump comment.
5. One source = one upstream; a broken source never blocks the others.
