# AI tooling

Last updated: <yyyy-mm-dd>.

## Files

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | Canonical agent instructions (any agent: Claude Code, Codex, Cursor…) |
| `CLAUDE.md` | Claude Code entry point: imports `AGENTS.md`, adds Claude specifics |
| `.claude/settings.json` | Project plugins, marketplaces, permissions (shared) |
| `.claude/settings.local.json` | Personal overrides (never shared) |
| `.codex/config.toml` | Codex project plugin enablement (loaded for trusted projects) |
| `~/.codex/config.toml` | Personal Codex configuration and plugin installs (never shared) |
| `.agents/skills/` | Project skills (canonical copies) |
| `.claude/skills/` | Symlinks to `.agents/skills/` for Claude Code |
| `skills-lock.json` | Pinned skill sources + hashes |
| `.context/` | Project knowledge base |

## Claude Code plugins (`.claude/settings.json`)

| Plugin | Marketplace | Provides |
| --- | --- | --- |
| `<plugin>` | `<marketplace>` | <what> |

## Codex plugins (`.codex/config.toml`)

Codex reads `AGENTS.md` directly and discovers the shared skills in `.agents/skills/`; it does not need a `CODEX.md` or a second skills copy.

| Plugin | Provides |
| --- | --- |
| `<plugin@marketplace>` | <what> |

After cloning, install the plugins once for your Codex account:

```bash
codex plugin add <plugin@marketplace>
```

Trust the project when Codex prompts so it loads `.codex/config.toml`. Codex does not import the `deny` entries from `.claude/settings.json`; `AGENTS.md` carries the same restrictions for both agents.

## Project skills (`skills-lock.json`)

| Skill | Source repo |
| --- | --- |
| `<name>` | `<owner/repo>` |

```bash
<runner> skills@latest list
<runner> skills@latest add <owner/repo> --skill <name> -a claude-code codex -y
<runner> skills@latest update
<runner> skills@latest experimental_install   # restore from skills-lock.json
```

### Approved, not yet installed

- `<name>` (`<owner/repo>`): `<runner> skills@latest add <owner/repo> --skill <name> -a claude-code codex -y`

### Candidates not installed (add when the need is real)

- <skill> (<owner/repo>) — <when it would help>.

## Review notes

- <Skills or plugins that run scripts, patch dependencies or need credentials, and what was decided.>
