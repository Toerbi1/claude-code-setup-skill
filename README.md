# create-claude-md

**English** | [Deutsch](README.de.md)

A Claude Code skill that creates a project-specific `CLAUDE.md` through a short interview. The file stays within 100-120 lines and always contains the goal, the tech stack, a fixed documentation duty, a testing strategy, fixed Git commit rules and the fixed instruction to use the Ponytail plugin at level `ultra`. If Ponytail is missing, the skill sets it up.

The generated `CLAUDE.md` is written in German by default; English works too.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- The [Ponytail plugin](https://github.com/DietrichGebert/ponytail) is set up by the skill if needed.

## Installation

1. Clone the repo: `git clone https://github.com/Toerbi1/claude-code-setup-skill.git`
2. Copy the `create-claude-md/` folder into your global skills directory:
   - **Windows:** `%USERPROFILE%\.claude\skills\create-claude-md\`
   - **macOS/Linux:** `~/.claude/skills/create-claude-md/`
3. Start a new Claude Code session (skills are only loaded at startup).

```bash
# Example macOS/Linux
cp -r create-claude-md ~/.claude/skills/
```

```powershell
# Example Windows (PowerShell)
Copy-Item -Recurse create-claude-md "$env:USERPROFILE\.claude\skills\"
```

## Usage

In a Claude Code session, inside the target project:

```
/create-claude-md
```

A natural-language request such as *"generate a CLAUDE.md for this repo"* works as well; the skill is picked up automatically.

### Flow

1. **Existing CLAUDE.md?** If the project already has a `CLAUDE.md`, Claude shows it and asks: **Overwrite** (rewrite from scratch), **Merge** (keep existing content, only fill gaps) or **Abort** (stop, nothing is changed).
2. **Tech stack detection.** Claude scans the project root and the first level of subfolders (e.g. `frontend/`, `backend/`, `infra/`) and assigns findings to layers, naming frameworks with their major version:
   - **Frontend:** `package.json`, `tsconfig.json` (e.g. React, TypeScript, Vite)
   - **Backend:** `pom.xml`, `build.gradle`, `application.yml` (e.g. Java, Spring Boot)
   - **Data & Messaging:** dependencies and `docker-compose*.yml` (e.g. PostgreSQL, MongoDB, Kafka)
   - **Infrastructure & IaC:** `*.tf`, `Dockerfile`, K8s/Helm manifests, `.github/` for CI/CD (e.g. Terraform, AKS, GitHub Actions)

   Other ecosystems (Python, Rust, Go, .NET, PHP, Ruby) are detected as a fallback. Build, test and lint commands come from the manifests or from `.github/`. Anything detected unambiguously is not asked again.
3. **Short interview.** You answer up to three questions:
   - Goal/purpose of the project (always asked, can't be detected)
   - Tech stack (only for layers that are missing or unclear after step 2)
   - Conventions/constraints (optional, skip with "skip")
4. **Finished CLAUDE.md.** Claude writes the file to the project root.
5. **Ensure Ponytail.** Extend the project settings and install Ponytail locally if needed (see below). Claude then reports line count, included sections and Ponytail status.

### Result

The generated `CLAUDE.md` always contains the sections `Goal`, `Tech Stack`, `Dokumentation`, `Testing`, `Git` and `Ponytail` (mandatory), optionally `Commands`, `Conventions` and `Structure`, and never exceeds 120 lines.

### Documentation duty

The `Dokumentation` section (`Documentation` in English) is a fixed text block. It requires Claude to maintain `docs/` in the same step after every code change:

- **ADRs** in `docs/adr/` for architecture decisions and large new dependencies (small dependencies are not documented)
- **Feature descriptions** in `docs/features/`
- **Patterns** in `docs/patterns/`
- **APIs:** specs (OpenAPI/Swagger, GraphQL, AsyncAPI for Kafka) are always generated from the code; `docs/api/` only references them

The code itself stays largely free of comments; a comment only explains a non-obvious why.

### Testing

The `Testing` section is a fixed text block and takes precedence over Ponytail's minimal rule (which asks for a single check per non-trivial piece of logic and no test frameworks):

- **Unit tests** for business logic, without infrastructure
- **Integration tests** against real dependencies (database, Kafka etc.) via Testcontainers instead of mocks
- Tests are written with the code, in the same commit; bug fixes start with a test that reproduces the bug
- No tests for trivial code; a task is only done when all tests pass

Detected test frameworks (e.g. JUnit 5, Testcontainers, Vitest) go into `Tech Stack`, test commands into `Commands`.

### Git commits

The `Git` section is a fixed text block as well. Claude commits on its own after every completed logical unit instead of putting all changes of a session into one catch-all commit:

- one commit per change (feature, fix, refactoring, dependency update)
- matching tests and docs in `docs/` in the same commit as the code
- messages follow Conventional Commits (`feat(backend): …`, `fix: …`, …)
- push only when explicitly asked

On **Merge**, the fixed blocks replace existing sections about documentation, testing or Git; custom rules from those sections move to `Conventions`.

### Ponytail setup

The skill makes sure the [Ponytail plugin](https://github.com/DietrichGebert/ponytail) is available:

- **Project:** the marketplace (`extraKnownMarketplaces`) and `enabledPlugins` are added to `.claude/settings.json`. Claude Code then offers the install to everyone who opens the repo. Existing settings are kept.
- **Level `ultra` as default:** `"env": { "PONYTAIL_DEFAULT_MODE": "ultra" }` is added to the same file. Without it every new session starts on `full`, because the line in the CLAUDE.md is only a request to Claude, not a setting.
- **Local:** if Ponytail is missing on your machine, Claude installs it via `claude plugin install` after asking. It becomes active in the next session.

## License

[MIT](LICENSE)
