# The `.context/` knowledge base

Project knowledge for agents and humans. It is not source code and nothing in it ships. Agents read it before non-trivial work and update it after.

## Layout

| Folder | What goes in it | Naming |
| --- | --- | --- |
| `architecture/` | How the system is built now: module map, navigation or request flow, data flow, state, integrations, diagrams. | `<topic>.md` |
| `decisions/` | ADRs, one decision per file, never rewritten; supersede with a new ADR. Start from `0000-template.md`. | `NNNN-<kebab-title>.md` |
| `evidence/` | Verification artifacts (screenshots, logs, traces, benchmark output) for changes. | `<yyyy-mm-dd>-<topic>/` |
| `runbooks/` | Step-by-step procedures: local setup, builds, releases, troubleshooting. | `<task>.md` |
| `sources/` | External reference material: API contracts (OpenAPI), vendor doc excerpts, design exports, links. Note origin and date. | `<source>-<topic>.md` |
| `specs/` | Feature specs, PRDs, acceptance criteria. | `<feature>.md` or `<feature>/` |
| `status/` | Current status, roadmap, open questions, session handoff notes. | `current.md`, `<yyyy-mm-dd>-<topic>.md` |
| `tooling/` | Dev tooling: AI agent setup (skills, plugins, MCP), linters, CI, editor config, testing setup. | `<tool>.md` |

The README template is `assets/templates/context/README.md`.

## What to seed

In refresh mode, create only what is missing and follow the existing files' conventions (ADR title style, status field format, numbering, file names like `local-setup.md` vs `local-development.md`). Never replace an existing `0000-template.md`.

Always:

- `README.md` (layout and conventions, project name filled in).
- `decisions/0000-template.md` (only if absent).
- `decisions/0001-agent-instructions-and-context.md`: the setup itself (next free number in refresh mode).
- `status/current.md`: what exists today, what is placeholder, open questions you could not answer.
- `tooling/ai-tooling.md`: agent files, plugins, skills, one-time install steps.
- `.gitkeep` in folders that stay empty (`evidence/`, `sources/`, `specs/` when unused).

When the repo has enough code:

- `architecture/overview.md`: layout tree with one-line roles, dependency direction, root composition or request lifecycle, data flow. Only what you verified.
- `runbooks/local-development.md`: prerequisites with pinned versions, first run, when to rebuild or migrate, checks, hooks, cleaning, troubleshooting found in docs or issues.
- `tooling/testing.md` when the test setup has gotchas (mocks, environments, flaky areas).

Retroactive ADRs (optional, user-approved): one per clearly evidenced, non-obvious choice (for example "server state in TanStack Query, not the global store" when lint enforces it). Status `accepted`, and in Context state that it was recorded retroactively from the code on the given date and which files prove it.

Greenfield:

- `specs/<first-feature>.md` from the interview.
- `status/current.md` with the roadmap the user described and open decisions.
- Proposed ADRs (status `proposed`) for stack choices the user is still making.

## Conventions (copy into README)

- Markdown first, short and factual. Link code with repo-relative paths (`src/app/_layout.tsx:12`).
- Date everything that can go stale (ISO dates).
- One source of truth: reference config that enforces something instead of copying it.
- No secrets: no tokens, credentials, customer data or production logs with PII.
- Agents: before a non-trivial task read relevant `specs/`, `decisions/` and `status/current.md`; after it update `status/current.md` and add an ADR for significant decisions.
