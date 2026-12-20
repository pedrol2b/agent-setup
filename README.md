# agent-setup

An agent skill for Claude Code and Codex that makes any repository agent-ready in one run, so you don't have to repeat the same setup prompt every new session.

It reads the project's real context (manifests, scripts, lint/test config, CI, docs, git history), asks only what it can't infer, proposes a plan, and then writes:

- `AGENTS.md`: canonical instructions for every agent
- `CLAUDE.md`: `@AGENTS.md` plus Claude Code specifics
- `.context/`: knowledge base (architecture, ADRs, runbooks, specs, status, tooling, sources, evidence)
- `.claude/settings.json`, `.codex/config.toml`
- `.agents/skills/` (pinned by `skills-lock.json`), with `.claude/skills/` symlinks

It has three modes: **greenfield** (empty repo, short interview), **init** (existing code, no setup) and **refresh** (it audits an existing setup for drift).

The rules it writes always come from the target repo, never from a fixed stack, so it works for mobile, web, backend, CLI, library and monorepo projects alike.

## Install

```bash
npx skills@latest add pedrol2b/agent-setup --skill agent-setup -g -a claude-code codex -y
```

Or link a local checkout:

```bash
ln -s "$PWD/skills/agent-setup" ~/.agents/skills/agent-setup        # Codex
ln -s ../../.agents/skills/agent-setup ~/.claude/skills/agent-setup  # Claude Code
```

## Use

In the target repo:

- Claude Code: `/agent-setup` (or "set up this repo for agents")
- Codex: `$agent-setup` (or ask the same in plain words)

## Layout

```
skills/agent-setup/
  SKILL.md                 workflow and rules
  references/              discovery, AGENTS.md, CLAUDE.md, .context/, tooling
  assets/templates/        AGENTS.md, CLAUDE.md and .context/ seed files
```

## License

[MIT](LICENSE)
