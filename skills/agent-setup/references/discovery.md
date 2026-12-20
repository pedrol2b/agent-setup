# Discovery

Goal: build a fact sheet (`fact -> source`) that is enough to write AGENTS.md and seed `.context/` without guessing. Read, do not execute, unless the user agrees to run a cheap check.

## Order

1. `ls -la` of the root, then a 2 to 3 level tree that skips dependency and build folders (`node_modules`, `.git`, `dist`, `build`, `.next`, `target`, `Pods`, `.venv`, `vendor`, `DerivedData`).
2. Manifests and pins (table below).
3. Scripts and task runners.
4. Quality tooling: lint, format, type-check, tests, coverage thresholds, git hooks, CI.
5. Docs: README, CONTRIBUTING, `docs/`, existing ADRs, CHANGELOG.
6. Existing agent instructions (any tool).
7. Source layout: entry points, routing, feature folders, shared code, generated code, aliases, boundaries.
8. `git log --oneline -30`, current branch, remotes (for the repo slug only). If `git rev-parse --is-shallow-repository` is `true`, history is not evidence of conventions: use commitlint config or release notes, or ask.

## Manifests by ecosystem

| Ecosystem | Read | Extract |
| --- | --- | --- |
| JS / TS | `package.json`, lockfile name, `packageManager`, `engines`, `.nvmrc`, `.node-version`, `pnpm-workspace.yaml`, `turbo.json`, `nx.json`, `tsconfig*.json` | framework + versions, package manager (from lockfile), Node pin, workspaces, path aliases, strictness |
| Expo / React Native | `app.json` / `app.config.*`, `eas.json`, `ios/`, `android/` (generated or committed?) | SDK, CNG vs committed native, identifiers, platforms |
| Python | `pyproject.toml`, `uv.lock`, `poetry.lock`, `requirements*.txt`, `.python-version`, `tox.ini`, `noxfile.py` | tool (uv, poetry, pip), Python pin, framework |
| Go | `go.mod`, `go.work` | Go version, module path |
| Rust | `Cargo.toml`, `rust-toolchain.toml`, workspace members | edition, toolchain |
| Swift / Apple | `Package.swift`, `*.xcodeproj`, `*.xcworkspace`, `Podfile`, `Tuist`, `.swift-version` | tools version, platforms, deployment targets |
| JVM / Android | `build.gradle(.kts)`, `settings.gradle(.kts)`, `gradle/libs.versions.toml`, `pom.xml` | JDK, Kotlin, AGP, modules |
| Dart / Flutter | `pubspec.yaml`, `.fvmrc` | SDK constraints, Flutter version |
| Ruby | `Gemfile`, `.ruby-version` | Rails version |
| PHP | `composer.json` | framework |
| .NET | `*.csproj`, `global.json`, `Directory.Build.props` | target frameworks |
| Infra | `Dockerfile`, `compose*.yml`, `*.tf`, `k8s/`, `serverless.yml`, `vercel.json`, `fly.toml` | runtime and deploy target |

## Quality gate signals

- Lint: `eslint.config.*`, `.eslintrc*`, `biome.json`, `ruff.toml` / `[tool.ruff]`, `.golangci.yml`, `clippy` in CI, `.swiftlint.yml`, `detekt.yml`, `analysis_options.yaml`.
- Format: Prettier, Biome, Black/ruff format, `gofmt`, `rustfmt.toml`, `swift-format`, `ktlint`.
- Types: `tsc --noEmit`, mypy, pyright.
- Tests: Jest, Vitest, Playwright, pytest, `go test`, `cargo test`, XCTest / Swift Testing, Gradle test. Coverage thresholds in config.
- Hooks: `lefthook.yml`, `.husky/`, `.pre-commit-config.yaml`. What runs on pre-commit vs pre-push is the de facto Definition of done.
- CI: `.github/workflows/*`, `.gitlab-ci.yml`, `bitrise.yml`, `eas.json` workflows. Prefer the CI command list as the quality gate when it differs from local scripts, and note the difference.

## Conventions worth capturing

Only when evidenced:

- Lint rules that encode architecture or style (`no-restricted-imports`, `import/no-restricted-paths`, `import/no-default-export`, `func-style`, `no-console`). Each becomes an AGENTS.md rule tagged `(lint: <rule>)`.
- Generated or vendored paths that must not be edited by hand (native folders under CNG, codegen output, `*.generated.*`, migrations history).
- Environment variables: names from `.env.example` and their typing file (`env.d.ts`), never values.
- Commit style from `git log` (Conventional Commits or not) and commitlint config.
- Language of UI copy, i18n setup, locale defaults.

## Reading signals you must not misread

- A lockfile decides the package manager, not the README.
- `engines`, `.nvmrc`, `packageManager`, toolchain files decide runtime versions.
- A dependency in `devDependencies` used only in config is tooling, not product stack.
- An empty or template README is not evidence of a product description: ask.
- In a monorepo, root scripts may only orchestrate; read each package's scripts too.
