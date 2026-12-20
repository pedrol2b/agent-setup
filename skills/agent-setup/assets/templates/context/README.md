# .context

Project knowledge base for **<project-name>**, written for AI coding agents and humans alike. Agents are told (via `AGENTS.md` / `CLAUDE.md`) to read from and write to this folder. It is **not** source code — nothing here ships.

## Layout

| Folder | What goes in it | Naming |
| --- | --- | --- |
| `architecture/` | How the system is built: module map, navigation or request flow, data flow, state, integrations, diagrams. Describes the _current_ system. | `<topic>.md` |
| `decisions/` | Architecture Decision Records (ADRs): one decision per file, never rewritten — supersede with a new ADR. Start from `0000-template.md`. | `NNNN-<kebab-title>.md` |
| `evidence/` | Verification artifacts for changes: screenshots, logs, traces, benchmark output. | `<yyyy-mm-dd>-<topic>/` |
| `runbooks/` | Step-by-step operational procedures: local setup, builds, releases, troubleshooting. | `<task>.md` |
| `sources/` | External reference material: API docs/contracts (OpenAPI), vendor docs excerpts, design exports, links. Note the origin and date. | `<source>-<topic>.md` |
| `specs/` | Feature specs, PRDs and acceptance criteria. | `<feature>.md` or `<feature>/` |
| `status/` | Where things stand: current status, roadmap, open questions, handoff notes between sessions. | `current.md`, `<yyyy-mm-dd>-<topic>.md` |
| `tooling/` | Dev tooling docs: AI agents setup (skills, plugins, MCP), linters, CI, editor config. | `<tool>.md` |

## Conventions

- **Markdown first**, short and factual. Link to code with repo-relative paths (`<example/path>:12`).
- **Date everything** that can go stale (ISO dates, `<yyyy-mm-dd>`).
- **One source of truth**: if something is enforced by code or config (`<manifest>`, `<config>`, lint rules), reference it instead of copying it.
- **No secrets**: no tokens, credentials, customer data or production logs with PII.
- Agents: before a non-trivial task, read the relevant `specs/`, `decisions/` and `status/current.md`; after it, update `status/current.md` and add an ADR if a significant decision was made.
