# Agent tooling: `.claude/`, `.codex/`, `.agents/skills/`

Create configuration only for agents the user confirmed. Verify plugin and marketplace names before writing them (`claude plugin` / `/plugin` in Claude Code, `codex plugin list` in Codex, or the marketplace repo). If you cannot verify a name, record it in `.context/tooling/ai-tooling.md` as a candidate instead of enabling it.

## Skills: `.agents/skills/` canonical, `.claude/skills/` symlinks

- Codex discovers skills in `.agents/skills/` (repo) and `~/.agents/skills/` (user).
- Claude Code reads `.claude/skills/`. Make each entry a relative symlink: `.claude/skills/<name> -> ../../.agents/skills/<name>`.
- Install with the [`skills`](https://skills.sh) CLI in project scope for both agents, so `skills-lock.json` pins source and hash:

```bash
<runner> skills@latest add <owner/repo> --skill <name> -a claude-code codex -y
<runner> skills@latest list
<runner> skills@latest update
<runner> skills@latest experimental_install   # restore from skills-lock.json
```

`<runner>` is `pnpm dlx`, `npx`, `bunx` or `yarn dlx`, matching the project (default `npx`). If the CLI copied instead of symlinking into `.claude/skills/`, replace copies with relative symlinks.

Skills in `.agents/skills/` or `.claude/skills/` that are not in `skills-lock.json` are managed elsewhere (by hand, or by tools that link into `.venv/` or `node_modules/`). Do not relink or delete them. They may show as broken until dependencies are installed.

Check that the symlinks resolve:

```bash
for l in .claude/skills/*; do [ -e "$l" ] || echo "broken: $l"; done
```

### Choosing skills

Suggest, never auto-install. For each suggestion give source repo, what it covers, and the evidence in the repo that makes it relevant.

- Always offer: `karpathy-guidelines` (`multica-ai/andrej-karpathy-skills`): behavioural guardrails for coding tasks.
- Stack-specific: search the registry (`<runner> skills@latest find <query>` or the `find-skills` skill) for the detected frameworks and libraries. Prefer skills published by the library's maintainers.
- Runtime verification: for apps with UI, a skill that drives the app (simulator/emulator, browser) so agents can verify changes.
- Do not add skills for libraries the project does not use. Keep a "Candidates not installed" list in `ai-tooling.md` instead.

## `.claude/settings.json`

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": ["Bash(<lint command>)", "Bash(<typecheck command>)"],
    "deny": ["Read(**/.env)", "Read(**/.env.local)", "Read(**/.env.*.local)"]
  }
}
```

- `allow`: read-only quality commands only (lint without fixing, format check, type-check). Read what each script actually runs: `"lint": "biome check --write"` or `eslint --fix` modifies files and must not be allowed. Tests that compile or start services stay out too. Runners like `uv run` or `bunx` can sync environments or lockfiles; prefer flags that prevent it (`uv run --no-sync`). Allow rules match the command as typed, so when a tool must run from a subfolder, write the rule for that exact command (for example `Bash(cd frontend && <check>)`). No install, build, deploy, push or migration commands.
- `deny`: env and secret files always, at any depth (add other env file names the repo uses, such as `**/.env.production`, but never block `.env.example`); `Edit(<generated path>/**)` only for folders that are **entirely** generated (native projects under CNG, codegen output). Mixed folders (hand-made SVGs next to generated PNGs) get a rule in AGENTS.md instead of a deny.
- `enabledPlugins` / `extraKnownMarketplaces`: only plugins the user wants and that match the stack. Third-party marketplaces go in `extraKnownMarketplaces` so teammates are prompted to add them.
- Make sure `.claude/settings.local.json` is git-ignored.
- In refresh mode merge arrays; never drop the user's entries.

## `.codex/config.toml`

Project config is loaded only after the user trusts the project in Codex. Create it only when there are plugins or MCP servers to enable:

```toml
[plugins."<plugin>@<marketplace>"]
enabled = true
```

- Codex does not read Claude's `deny` rules. Restate protected paths and env-file restrictions in AGENTS.md so both agents follow them.
- Personal installs and auth (`codex plugin add`, `codex plugin marketplace add`, `codex mcp login <server>`) are per user: document the commands in `ai-tooling.md`, never store credentials in the repo.
- Codex reads AGENTS.md natively; do not create a `CODEX.md`.

## `.context/tooling/ai-tooling.md`

Document, from `assets/templates/context/tooling/ai-tooling.md`:

- Files table (which agent reads what, shared vs personal).
- Claude Code plugins and what they provide.
- Codex plugins, plus one-time install and auth commands.
- Project skills with source repos, and how to manage them.
- Approved but not yet installed (with exact commands), candidates not installed, and review notes for skills that ask to run scripts or patch dependencies.
