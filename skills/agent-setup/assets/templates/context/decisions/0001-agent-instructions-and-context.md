# 0001. Agent instructions and project context

- Status: accepted
- Date: <yyyy-mm-dd>
- Deciders: <names/roles>

## Context

Most work on <project-name> is done with AI coding agents (<Claude Code, Codex>). Without shared, versioned project knowledge, every session starts by re-explaining the stack, commands and rules, and agents fall back on outdated training data.

## Decision

- `AGENTS.md` is the canonical, tool-agnostic instruction file. <`CLAUDE.md` imports it with `@AGENTS.md` and adds only Claude Code specifics.>
- `.context/` holds project knowledge: architecture, ADRs, runbooks, specs, status, tooling, sources and evidence (`.context/README.md`).
- Project skills live in `.agents/skills/`, pinned in `skills-lock.json`<, and `.claude/skills/` symlinks to them>.
- Shared agent configuration: <`.claude/settings.json`>, <`.codex/config.toml`>. Personal overrides stay out of the repo.

## Consequences

- Agents read `.context/` before non-trivial tasks and update `status/current.md` after them; significant decisions get an ADR.
- Rules enforced by config are referenced, not copied, so docs drift less.
- Changing the stack or commands requires updating `AGENTS.md` in the same change.

## Alternatives considered

- Separate instruction files per agent — duplicated content drifts.
- Knowledge only in chat history — lost between sessions and invisible to teammates.
