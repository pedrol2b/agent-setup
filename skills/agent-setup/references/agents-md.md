# Writing AGENTS.md

AGENTS.md is the canonical, tool-agnostic instruction file. Codex, Cursor and others read it directly; Claude Code reads it through `@AGENTS.md` in CLAUDE.md. Write it for an agent that is competent but knows nothing about this project.

Start from `assets/templates/AGENTS.md`. Keep sections that apply, in this order, and delete the rest.

## Sections

1. **Header line**: project name and that this file is canonical; CLAUDE.md imports it.
2. **Project**: what it is, for whom, platforms or deployment targets, exact stack with versions (from manifests), runtime and package manager pins ("never use npm/yarn" when a lockfile proves pnpm), config entry points, hard non-goals.
3. **Version-sensitive dependencies** (optional): when a core framework changes fast (Expo, Next.js, SwiftUI, Android Gradle Plugin, LangChain…), tell the agent to read the installed version and fetch the matching versioned docs instead of trusting training data. Include the docs URL pattern and an `llms.txt` URL if the vendor publishes one.
4. **Commands**: a fenced block with the real commands from scripts/task runner, one comment each, plus the full quality gate on one line. Add install-time gotchas found in docs or config (for example blocked build scripts).
5. **Generated and protected paths**: folders never edited by hand, and how to change them instead (config + regenerate).
6. **Code layout**: what lives where, entry points, aliases, enforced dependency direction, where tests live. Link deeper docs in `.context/architecture/`.
7. **Conventions / Code style**: only rules that are enforced, stated by the user, or decided in an accepted ADR (link it). Tag enforced ones `(lint: <rule>)`. Give the concrete "do X, never Y" with the import path or API name. Point each non-obvious choice to its ADR.
8. **Project context (`.context/`)**: the standard block from the template (read before, update after, ADRs, evidence location).
9. **Agent skills**: table of project skills (name, source, use for) and how to restore/update them.
10. **Definition of done**: numbered, checkable: quality gate command, extra checks when deps/config change, runtime verification for UI changes, commit convention.

## Style

- Imperative, short bullets. Bold the one word that matters ("**no web target**").
- Concrete over general: "use `fetchJson` from `src/http/client.ts`" beats "use the shared HTTP client".
- Every path is repo-relative and exists. Every command exists.
- No secrets, hostnames of private infra, customer names, or personal data.
- Do not restate long config (full lint rule sets, tsconfig): link the file.
- Target length: 80 to 200 lines. Move depth into `.context/` and link it.

## Merging into an existing AGENTS.md

- Keep the user's wording and order. Add missing sections at the natural position.
- Replace only facts proven stale (old version, removed script), and list each replacement in the plan.
- Keep the file's structure: if it uses "Read first / Commands / Rules" bullets instead of the template's sections, add the missing information there rather than introducing the template's headings.
- If the user's file conflicts with the code or with other docs (CONTRIBUTING, README) (rule says Jest, repo uses Vitest), ask instead of choosing.
- Move Claude-only content out of AGENTS.md into CLAUDE.md, and tool-agnostic content out of CLAUDE.md into AGENTS.md, with approval.
