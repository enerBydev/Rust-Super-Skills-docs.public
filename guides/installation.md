# Installation

`ruststack install` materializes the pack into an agent layout. It is
idempotent, verifiable (`--check`) and refuses to overwrite differences unless
`--force` is passed.

```bash
ruststack install --target <all|opencode|claude|codex|gemini|cursor|copilot> \
  [--dest <root>] [--force] [--check] [--with-references] \
  [--max-bundle-bytes <bytes>]
```

- `--dest` defaults to the project root.
- Repeated targets are de-duplicated; `--target opencode,claude` is accepted.
- Exit code `1` when conflicts or missing files are reported (in `--check`) or
  when a conflict is not forced.

Independently of the target, every install writes the **portable tree**
`.rust-super-skills/skills/<skill>/SKILL.md`, which is what all adapters point
to. OpenCode and Claude Code additionally get their native skill directories
(`.opencode/skills/`, `.claude/skills/`). This is what makes a Codex-only or
Gemini-only install self-sufficient.

## What each target writes

| Target | Skill files | Adapter |
|---|---|---|
| `opencode` | `.opencode/skills/<skill>/SKILL.md` + portable tree | `AGENTS.md` + `.opencode/command/rust-sync.md` |
| `claude` | `.claude/skills/<skill>/SKILL.md` + portable tree | `CLAUDE.md` + `.claude/commands/rust-sync.md` |
| `codex` | portable tree | `AGENTS.md` |
| `gemini` | portable tree | `GEMINI.md` |
| `cursor` | portable tree | `.cursor/rules/rust-super-skills.mdc` |
| `copilot` | portable tree | `.github/copilot-instructions.md` |

`<skill>` includes the router (`rust-super-skills`) and every domain skill
(`rust-core`, `rust-async`, `rust-web`, `dioxus`, `rust-data`, `rust-tooling`).

Only CLIs with a native skill directory receive the skill tree; the rest get an
adapter that points the agent at the repository skills. OpenCode and Claude
Code also receive the `/rust-sync` command (`.opencode/command/` and
`.claude/commands/`), which refreshes the snapshot, regenerates the index and
reports status without merging anything.

## Knowledge references

By default the snapshot is not copied. Add `--with-references` to place it at
`<dest>/references/` (the same relative path the skills expect). This keeps
normal installs small while allowing fully self-contained bundles.

The copied snapshot is size-budgeted: `settings.max_bundle_bytes` in
`sources/sources.toml` caps it at **64 MiB** (`67108864` bytes) by default.
An install whose snapshot exceeds the budget fails *before writing anything*
and reports both the snapshot size and the budget; nothing is left behind in
the destination. Pass `--max-bundle-bytes <bytes>` to override the pack
setting for a single run (either direction: raise it for a larger bundle or
lower it to enforce a tighter one).

The human report shows the measured size as a `[bundle]` line, and the JSON
report carries it as `bundle_bytes` (absent unless `--with-references`).

Every install also writes `.rust-super-skills/manifest.json` with the pack
version, the selected targets, whether references were included and, with
`--with-cli`, `"cli": true`. `install --check` verifies it like any other
installed file.

`--with-cli` copies the running `ruststack` binary to
`.rust-super-skills/bin/ruststack` (plus the executable bit on Unix) so agents
can use `search`/`route` without a global installation.

## Global vs project-local

| CLI | Project-local (default `--dest .`) | Global (example) |
|---|---|---|
| OpenCode | `.opencode/skills/` | `~/.config/opencode/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex / Gemini / Cursor / Copilot | project root files | follow each tool's global config |

Use `--dest ~/.config/opencode` (or the equivalent) for a global install; the
relative layout is the same.

## Verification recipe

```bash
ruststack install --target all --dest /tmp/agents --force
ruststack install --target all --dest /tmp/agents --check   # exit 0
printf 'drift' >> /tmp/agents/AGENTS.md
ruststack install --target all --dest /tmp/agents --check   # exit 1, [conflict] AGENTS.md
```
