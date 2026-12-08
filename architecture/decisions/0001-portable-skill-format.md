# ADR 0001 — One portable skill format, thin adapters per CLI

- **Status:** accepted
- **Date:** 2026-12-08

## Context

Agent CLIs disagree on how they consume instructions: OpenCode and Claude Code
read `SKILL.md` skills, Codex and OpenCode read `AGENTS.md`, Gemini CLI reads
`GEMINI.md`, Cursor uses `.cursor/rules/*.mdc`, Copilot uses
`.github/copilot-instructions.md`. Maintaining one copy per platform would
guarantee drift.

## Decision

Use **Markdown with YAML frontmatter** (`SKILL.md`) as the single source of
truth, following the Agent Skills convention (name + description + body,
progressive disclosure via sibling files). Generate platform files from small
templates in `adapters/` with `ruststack install --target <cli>`.

## Consequences

- Content is authored once and reviewed once.
- Adding a CLI is a small adapter + one enum variant, not a content migration.
- The lowest common denominator is plain text; platform-specific features
  (hooks, plugins, MCP) live outside the skill and are optional.
- Frontmatter is parsed by a deliberately small parser (scalars, lists,
  booleans, ints) to avoid a YAML engine in the trust boundary.
