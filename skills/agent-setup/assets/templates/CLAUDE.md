# CLAUDE.md

@AGENTS.md

## Claude Code setup

- Project settings: `.claude/settings.json` (permissions<, enabled plugins>). Personal overrides go in `.claude/settings.local.json` (never shared).
- Plugins enabled for this project:
  - `<plugin@marketplace>` — <what it provides>.
- Project skills: `.claude/skills/` → symlinks to `.agents/skills/` (see the table in `AGENTS.md`).
- <Deny rules and why, e.g. "`Edit` on `<generated>/**` is denied on purpose; change `<config>` and regenerate.">
- Before starting a task, load relevant context from `.context/` (see `.context/README.md`). Put plans, specs and evidence there instead of in the conversation or the source tree.
