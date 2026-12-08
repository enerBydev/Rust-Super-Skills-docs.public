# Installation

`ruststack install` materializes the pack into an agent layout. It is
idempotent, verifiable (`--check`) and refuses to overwrite differences unless
`--force` is passed.

```bash
ruststack install --target <all|opencode|claude|codex|gemini|cursor|copilot> \
  [--dest <root>] [--force] [--check] [--with-references]
```

- `--dest` defaults to the project root.
- Repeated targets are de-duplicated; `--target opencode,claude` is accepted.
- Exit code `1` when conflicts or missing files are reported (in `--check`) or
  when a conflict is not forced.

## What each target writes

| Target | Skill files | Adapter |
|---|---|---|
| `opencode` | `.opencode/skills/<skill>/SKILL.md` | `AGENTS.md` + `.opencode/command/rust-sync.md` |
| `claude` | `.claude/skills/<skill>/SKILL.md` | `CLAUDE.md` + `.claude/commands/rust-sync.md` |
| `codex` | — | `AGENTS.md` |
| `gemini` | — | `GEMINI.md` |
| `cursor` | — | `.cursor/rules/rust-super-skills.mdc` |
| `copilot` | — | `.github/copilot-instructions.md` |

`<skill>` includes the router (`rust-super-skills`) and every domain skill
(`rust-core`, `rust-async`, `rust-web`, `dioxus`, `rust-data`, `rust-tooling`).

Only CLIs with a native skill directory receive the skill tree; the rest get an
adapter that points the agent at the repository skills. OpenCode and Claude
Code also receive the `/rust-sync` command (`.opencode/command/` and
`.claude/commands/`), which refreshes the snapshot, regenerates the index and
reports status without merging anything.

## Knowledge references

By default the snapshot is not copied. Add `--with-references` to place it at
`<dest>/rust-super-skills-references/` (the adapter tells agents it exists).
This keeps normal installs small while allowing fully self-contained bundles.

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
