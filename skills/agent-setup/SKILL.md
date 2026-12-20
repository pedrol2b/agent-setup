---
name: agent-setup
description: Use when preparing a repository for AI coding agents (Claude Code, Codex, or both) or refreshing an existing setup. Reads the project's real context, then proposes and writes AGENTS.md, CLAUDE.md, a .context/ knowledge base (architecture, ADRs, runbooks, status, tooling), .claude/settings.json, .codex/config.toml and .agents/skills. Works for any stack (mobile, web, backend, CLI, library, monorepo) and for empty greenfield repos.
---

# Agent setup

Set up a repository so any coding agent starts every session with the same project knowledge, instead of the user re-explaining it each time.

The output is a small, factual, agent-agnostic layer:

| Path | Role |
| --- | --- |
| `AGENTS.md` | Canonical instructions for every agent. Codex reads it natively. |
| `CLAUDE.md` | `@AGENTS.md` plus only Claude Code specifics. Never duplicates AGENTS.md. |
| `.context/` | Project knowledge base: architecture, decisions (ADRs), runbooks, specs, status, tooling, sources, evidence. |
| `.agents/skills/` | Canonical project skills (Codex discovers them here). |
| `.claude/skills/` | Relative symlinks into `.agents/skills/` for Claude Code. |
| `.claude/settings.json` | Shared Claude Code permissions and plugins. |
| `.codex/config.toml` | Shared Codex plugin/MCP enablement (only when there is something to enable). |

## Non-negotiable rules

1. **Facts come from the repo or the user, never from guesses.** Every stack version, command, path and rule you write must trace to a file you read or an answer the user gave. Anything you cannot confirm goes into `.context/status/current.md` under "Open questions", not into the docs as fact.
2. **Non-destructive.** Never overwrite an existing `AGENTS.md`, `CLAUDE.md`, `.context/` file, settings or config. Read it, then merge: keep the user's content, add what is missing, flag what is stale. Show the diff in the plan.
3. **Plan, confirm, then write.** Nothing is written before the user approves the plan (step 4).
4. **No secrets.** Do not read `.env` files at any depth (`.env`, `.env.local`, `.env.*.local`, `.env.production`…), credential files, keychains or production data. Take variable names from `.env.example` or, when there is none, from the code that reads them (settings classes, `env.d.ts`). If a `.env` file is tracked by git, do not open it: flag it in the plan and in Open questions.
5. **One source of truth.** When something is enforced by code or config (lint rules, `package.json` engines, CI), reference the file instead of restating details that will drift. Mark lint-enforced rules with `(lint: <rule>)`.
6. **Small over complete.** Do not create empty prose. Create a folder only when it gets its first file (use `.gitkeep` for the standard `.context/` folders that stay empty).

## Workflow

Track these steps as a checklist (TodoWrite in Claude Code, a plan in Codex).

### 1. Detect mode

Inspect the target root (the current working directory unless the user named another).

- **greenfield**: little or no source code. You will rely on a short interview (step 3).
- **init**: real code, no agent setup yet.
- **refresh**: `AGENTS.md`, `CLAUDE.md` or `.context/` already exist. (Skill folders alone do not make it refresh: treat that as init and keep the existing skills.) Audit them against the code: stale versions, renamed commands, dead paths, missing sections, docs still marked "planned", "placeholder" or "TODO" for things that now exist. Update and report drift; do not rebuild from scratch.

In refresh mode **the repo's existing format wins over the templates**: keep the user's headings, section style, ADR template and numbering, and add missing content in that format. Templates are for files that do not exist yet. Never overwrite an existing `0000-template.md` or ADR.

If the target is a monorepo, plan one root `AGENTS.md` plus nested `AGENTS.md` files only for packages whose rules really differ (both Codex and Claude Code pick up nested files).

### 2. Discover the project context

Follow `references/discovery.md`. In short, read:

- Manifests and lockfiles (stack, versions, package manager, runtime pins).
- Scripts and task runners (`package.json` scripts, Makefile, justfile, Taskfile, `mise.toml`) to derive the real commands and the quality gate.
- Lint, format, type-check, test config, git hooks (lefthook, husky, pre-commit) and CI workflows: these define the "Definition of done".
- README, CONTRIBUTING, existing docs, ADRs, `docs/`.
- Source layout (top two or three levels), entry points, generated folders, import aliases, enforced dependency boundaries.
- `git log --oneline -30` and the commit message style.
- Existing `.context/` or `docs/` knowledge: list ADRs (titles and status only), specs and runbooks; read in full only those that touch stack, commands, layout or conventions. Note which docs contradict the code.
- Existing agent files: `AGENTS.md`, `CLAUDE.md`, `.cursor/rules`, `.github/copilot-instructions.md`, `.windsurfrules`, `GEMINI.md`. Fold their useful content into AGENTS.md (with the user's approval) instead of losing it.

Keep a private fact sheet: `fact -> source file`. You will need it to justify every line.

### 3. Fill gaps with the user

Ask only what the repo cannot tell you, at most one batch of 3 to 5 questions (AskUserQuestion in Claude Code; a single message in Codex). Typical gaps:

- What the product is, for whom, and its platforms or deployment targets.
- Hard non-goals (for example "no web target", "no server-side rendering").
- Which agents they use: Claude Code, Codex or both (decides which config files to create).
- Rules they always repeat to agents (code style, review habits, language for UI copy).
- Whether to add the behavioural guidelines skill (`karpathy-guidelines`) and other suggested skills.

In greenfield mode also ask for the intended stack and the first features, and seed `.context/specs/` and `.context/status/current.md` from the answers.

### 4. Propose the plan

Present one compact plan before writing anything:

- Mode, detected stack, agents targeted.
- Each file to **create**, **update** (with a short diff summary) or **leave alone**.
- Skills to install, with source repo and why (see `references/tooling.md`).
- Retroactive ADRs you propose, each tied to the evidence (a config, a dependency, an explicit README statement).
- Stale docs you will rewrite (refresh mode): quote the stale line and the fact that replaces it. Prose that is not clearly contradicted by the code is flagged in "Open questions", not rewritten. When a whole doc is outdated (still titled "planned"), fix the contradicted lines and flag the doc as a whole.
- Conflicts between sources (for example AGENTS.md says Swift 6.3, CONTRIBUTING says Swift 6, the manifest says tools 6.0): ask, or record as an open question; never pick silently.
- Open questions that will be recorded instead of guessed.

Wait for approval. Apply edits the user requests to the plan.

### 5. Install skills (only those approved)

Use the `skills` CLI with project scope so the canonical copy lands in `.agents/skills/` and `skills-lock.json` pins it. Run it through the project's package manager (`pnpm dlx`, `npx`, `bunx`; `npx` when there is no JS toolchain). Then make sure `.claude/skills/<name>` are relative symlinks to `../../.agents/skills/<name>` for the skills you installed.

Skills already present but not in `skills-lock.json` belong to the user or another tool (for example links into `.venv/` created by a Python library tool). Leave them exactly as they are, and document them and the command that restores them in `ai-tooling.md`. Details and commands: `references/tooling.md`.

If the CLI or network is unavailable, do not hand-write third-party skills from memory. List approved skills in `.context/tooling/ai-tooling.md` under "Approved, not yet installed" with the exact command.

If no skill ends up installed, do not create `.agents/skills/`, `.claude/skills/` or `skills-lock.json`, and in AGENTS.md put one line pointing to `.context/tooling/ai-tooling.md` where the skills section would be (or in the closest existing section, such as "Read first", when the file has its own structure).

### 6. Write the files

Use the templates in `assets/templates/` and the section guides:

- `AGENTS.md`: `references/agents-md.md`, template `assets/templates/AGENTS.md`.
- `CLAUDE.md`: `references/claude-md.md`, template `assets/templates/CLAUDE.md`.
- `.context/`: `references/context-folder.md`, templates in `assets/templates/context/`.
- `.claude/`, `.codex/`, `.agents/skills/`: `references/tooling.md`.

Fill every `<placeholder>` (naming patterns inside tables, such as `<topic>.md` or `NNNN-<kebab-title>.md`, are documentation and stay as they are). Delete any template section, table row or sentence that does not apply (for example `.agents/skills/`, `skills-lock.json` or `.codex/config.toml` rows when those do not exist) rather than leaving it generic. Write the skills table from what step 5 actually installed; list skills managed by other tools in the same table with their manager in the Source column. When a fact such as the commit convention is unknown, write "not yet confirmed, see `.context/status/current.md`" instead of a guess. Date every file that can go stale with today's ISO date.

Always record the setup itself as an ADR (`0001-agent-instructions-and-context.md`, or the next free number in refresh mode) and describe the AI tooling in `.context/tooling/ai-tooling.md`.

### 7. Verify and hand off

- Every path, command and file referenced in `AGENTS.md` exists, except files that are created on demand or by a build and explicitly described that way (`.claude/settings.local.json`, git-ignored build output). Run only read-only checks (lint without fix, type-check) if the user agrees; ask before anything that compiles, writes files, deploys or migrates.
- `CLAUDE.md` contains `@AGENTS.md` and does not repeat its content.
- JSON and TOML files parse (`python3 -c 'import json,sys;json.load(open(sys.argv[1]))' .claude/settings.json`; `python3 -c 'import tomllib,sys;tomllib.load(open(sys.argv[1],"rb"))' .codex/config.toml`).
- Symlinks you created in `.claude/skills/` resolve (report pre-existing broken links separately; they are not yours to fix).
- `.gitignore` covers `.claude/settings.local.json` and any `.context/evidence/` artifacts the user does not want committed.
- No secrets in any written file.

Finish with a short report: files created or updated, skills installed, open questions recorded, and one-time manual steps (trust the project in Codex, install plugins, authenticate MCP servers). Do not commit unless the user asks; if they do, use their commit convention (for example `chore: add agent instructions and project context`).

## Refresh mode checklist

When the setup already exists, compare it with the code and report each item as ok, updated or needs input:

- Stack versions and runtime pins match the manifests.
- Commands in AGENTS.md exist in the scripts or task runner.
- Paths and aliases still exist.
- `.context/status/current.md` is not older than recent commits suggest; offer to update it.
- ADR numbering has no gaps or duplicates; superseded ADRs point at their successors.
- `skills-lock.json` and the skills it lists agree; their `.claude/skills/` symlinks resolve. Skills not in the lock are left alone.
- Claude and Codex plugin lists in `.context/tooling/ai-tooling.md` match `.claude/settings.json` and `.codex/config.toml`.

## Common mistakes

| Mistake | Instead |
| --- | --- |
| Carrying stack-specific rules from another project or from memory into this repo | Take the structure from the templates; derive the rules from the target repo |
| Writing "uses React 18" from memory | Read the manifest; write the exact version and cite the file |
| Duplicating AGENTS.md content in CLAUDE.md | `@AGENTS.md` plus Claude-only specifics |
| Generic filler ("write clean code", "follow best practices") | Concrete, checkable rules, preferably lint-enforced |
| Creating `.codex/config.toml` or plugins nobody uses | Create configs only for agents and plugins the user confirmed |
| Overwriting the user's AGENTS.md | Merge and show the diff in the plan |
| Inventing ADRs | Only retroactive ADRs backed by evidence, confirmed by the user |
| Restructuring an existing AGENTS.md or ADR set to match the templates | Keep the repo's format; add missing content in it |
| Broad deny rules like `Edit(assets/**)` because some files in it are generated | Deny only paths that are entirely generated; describe mixed folders in AGENTS.md |
| Editing third-party agent folders (`.superpowers/`, `.cursor/`, `.vscode/`) | Leave them alone; mention them in `ai-tooling.md` only if tracked in git |
