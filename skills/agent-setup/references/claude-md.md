# Writing CLAUDE.md

Only create CLAUDE.md when the user uses Claude Code. It must import AGENTS.md and add only what is specific to Claude Code, so the two files never drift.

Start from `assets/templates/CLAUDE.md`.

## Contents

1. `@AGENTS.md` on its own line, right after the title.
2. **Claude Code setup**:
   - `.claude/settings.json` is shared; personal overrides go in `.claude/settings.local.json` (git-ignored).
   - Enabled plugins and what each one provides (only plugins actually listed in `enabledPlugins`).
   - `.claude/skills/` are symlinks to `.agents/skills/`.
   - Deny rules and why (for example `Edit(ios/**)` because native folders are generated).
   - Load relevant `.context/` before a task; put plans, specs and evidence there rather than in the conversation.
3. **Behavioural guidelines** (optional, user's choice): either rely on the installed `karpathy-guidelines` skill (preferred: no duplication), or inline its text with a source link if the user wants it always in context.

## Do not

- Copy sections from AGENTS.md.
- Put tool-agnostic project rules here; they belong in AGENTS.md so Codex sees them too.
- Reference plugins, hooks or MCP servers that are not configured.
