# AGENTS.md

Instructions for AI coding agents working on **<project-name>**. This file is the canonical, tool-agnostic source of truth; `CLAUDE.md` imports it and adds Claude Code specifics.

## Project

- <What it is, for whom, in one or two lines.>
- Targets: <platforms / deployment targets>. <Hard non-goals, e.g. "There is **no web target** — do not add …".>
- Stack: <framework version · language version · key libraries with versions> (from `<manifest>`).
- Runtime and tooling: <runtime pin> (`<pin file>`) and **<package manager + version>** (`<lockfile>`). Never use <other package managers>, and never commit another lockfile.
- Config entry points: <`app.config.ts`, `next.config.ts`, `pyproject.toml`…>.

## <Framework> changes fast — do not trust your training data

<Keep only for fast-moving frameworks.> Before writing code that touches <framework> APIs:

1. Read the installed version of `<package>` in `<manifest>`.
2. Fetch the matching versioned docs: `<docs URL pattern with version>`.
3. For anything else, fetch `<vendor llms.txt URL>` and follow its links; never answer from memory.

## Commands

```bash
<install command>               # <note>
<dev command>                   # <note>
<lint command>                  # <note>
<format check command>          # <note>
<typecheck command>             # <note>
<test command>                  # <note>
# full quality gate:            <gate on one line>
```

<Install or environment gotchas found in docs/config.>

## Generated and protected paths

- `<path>/` is **generated** (<by what>). Never edit it by hand — change `<source config>` and run `<regenerate command>`.
- Do not read `.env` files at any depth (`.env`, `.env.local`, `.env.*.local`…); use `.env.example` for variable names.

## Code layout

- `<dir>/` — <role>.
- `<dir>/` — <role>.
- Dependency direction (<lint: rule, if enforced>): `<a → b → c>`.
- Import aliases (`<config file>`): `<alias>` → `<path>`.
- Tests live in `<location/pattern>`.
- Details: `.context/architecture/overview.md`.

## Conventions

<Only rules that are enforced or that the user stated. One bullet each: what to do, what never to do, the concrete API/path, and the ADR link.>

- <Rule> (lint: `<rule-id>`). Details: `.context/decisions/<NNNN-title>.md`.

## Project context (`.context/`)

`.context/` holds project knowledge for agents and humans: architecture notes, ADRs, specs, runbooks, evidence, status. Read `.context/README.md` for the layout.

- Before a non-trivial task, check `.context/specs/`, `.context/decisions/` and `.context/status/current.md` for relevant context.
- Record significant technical decisions as ADRs in `.context/decisions/`.
- After a task, update `.context/status/current.md`.
- Save verification artifacts (screenshots, logs, traces) under `.context/evidence/<yyyy-mm-dd>-<topic>/`, never in the source tree.

## Agent skills

Project skills live in `.agents/skills/` (installed with the [`skills`](https://skills.sh) CLI, pinned in `skills-lock.json`). Codex discovers them there; `.claude/skills/` symlinks to them for Claude Code. Use them when the task matches:

| Skill | Source | Use for |
| --- | --- | --- |
| `<name>` | <owner/repo> | <when to use> |

Restore or update them with `<runner> skills@latest experimental_install` / `<runner> skills@latest update`. See `.context/tooling/ai-tooling.md`.

## Definition of done

1. The code follows **Conventions** above, and the quality gate passes: `<gate>`.
2. <Extra checks when dependencies or config change.>
3. <Runtime verification for UI/behaviour changes, with evidence in `.context/evidence/` when relevant.>
4. Commits follow <convention>: `<format>`.
