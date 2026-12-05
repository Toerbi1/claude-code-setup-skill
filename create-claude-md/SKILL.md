---
name: create-claude-md
description: >
  Creates or updates a project's CLAUDE.md (max 120 lines) via a short
  interview, auto-detecting the tech stack per layer. Always writes goal,
  tech stack and fixed sections for documentation in ./docs, testing,
  separated Conventional Commits and Ponytail ultra; makes sure the
  Ponytail plugin is installed. Never overwrites an existing CLAUDE.md
  silently (overwrite/merge/abort). Use when the user asks to create,
  generate, write, (re)initialize, or update a CLAUDE.md or Claude Code
  project instructions, e.g. "erstell mir eine CLAUDE.md für dieses
  Projekt", "generate a CLAUDE.md for this repo", "write project
  instructions for Claude", "leg mir eine CLAUDE.md an". Do NOT use for
  general README writing, code documentation, or docs that aren't
  CLAUDE.md.
---

# Create CLAUDE.md

Generate a short, accurate, project-specific `CLAUDE.md` through a minimal interview. Never pad it with boilerplate the project doesn't need — every line must earn its place within the 100-120 line cap.

## Step 1 — Check for an existing CLAUDE.md

Look for `CLAUDE.md` in the target project root **before asking anything else**.

- Not present: skip to Step 2.
- Present: read it.
  - ≤ 60 lines: show it in full.
  - Longer: show its section headers plus the first line of each section.
  - Ask the user (AskUserQuestion) to choose exactly one:
    - **Overwrite** — discard it, run the full interview from scratch.
    - **Merge** — keep whatever content is still accurate (especially custom sections), interview only for what's missing or stale, merge the result.
    - **Abort** — stop immediately, write nothing.
  - On Abort, stop here.

## Step 2 — Auto-detect the tech stack (read-only, before asking)

Check the project root **and its first-level subfolders** (projects often split into e.g. `frontend/`, `backend/`, `infra/`, `services/*`). Classify every finding into one of these layers and name the concrete frameworks with their major version, not just the language:

| Layer | Look for | Name e.g. |
|---|---|---|
| Frontend | `package.json` with `react`, `vite`, `next`; `tsconfig.json`; lockfile for the package manager; `scripts` for commands | React 19, TypeScript, Vite, npm/pnpm |
| Backend | `pom.xml`, `build.gradle(.kts)`, `mvnw`/`gradlew`; Spring Boot parent/plugin and starters; `application.yml`/`.properties` | Java 21, Spring Boot 3.x, Maven/Gradle, Spring Web, Spring Data JPA |
| Data & Messaging | dependencies (`spring-kafka`, `postgresql`, `spring-boot-starter-data-mongodb`, Flyway/Liquibase), services in `docker-compose*.yml`, connection settings in `application.yml` | Kafka, PostgreSQL 16, MongoDB, Flyway |
| Infrastructure & IaC | `*.tf` (providers, esp. `azurerm`), `Dockerfile`, `docker-compose*.yml`, K8s manifests, `Chart.yaml` (Helm), `kustomization.yaml`, `.github/` (`workflows/*.yml`, `actions/`) for CI/CD | Terraform + azurerm, Docker, Kubernetes/AKS, Helm, GitHub Actions |

Other ecosystems (fallback only): Python `pyproject.toml`/`requirements.txt`, Rust `Cargo.toml`, Go `go.mod`, .NET `*.csproj`/`*.sln`, PHP `composer.json`, Ruby `Gemfile`. Python and Rust also belong to a layer (e.g. a Python ML service is Backend).

If build/test/lint commands aren't in the manifests, check the `.github/` folder (`workflows/*.yml`, composite actions in `actions/`) for the actual invocations. Collect commands per layer (e.g. `./mvnw verify` for the backend, `npm run build` in `frontend/`, `terraform plan` in `infra/`).

Also detect the test frameworks per layer from the same manifests (e.g. JUnit 5, Mockito, Testcontainers, `spring-boot-starter-test` in the backend; Vitest/Jest, Testing Library in the frontend) and the commands for unit and integration tests separately where they differ (e.g. `./mvnw test` vs. `./mvnw verify`). Test frameworks go into `## Tech Stack`, test commands into `## Commands`.

If each present layer has a clear stack with usable commands, **do not ask about it**, use it directly. Layers that don't exist in the project are simply left out.

## Step 3 — Ask Q1: Goal (always, mandatory)

> In 1-2 sentences: what is this project's goal/purpose, and who is it for?

This can't be inferred from files — always ask it.

## Step 4 — Ask Q2: Tech stack (only if Step 2 was empty or ambiguous)

> I couldn't confidently detect the stack for: <list the unclear layers>. Which frameworks (with version), build tool and build/test/lint commands does each of them use?

Only ask about the layers that are missing or ambiguous.

Skip this question entirely if Step 2 already yielded a clear stack.

## Step 5 — Ask Q3: Conventions (always offered, explicitly skippable)

> Any must-follow conventions, constraints, or things to avoid that I should capture? (Say "skip" if none.)

## Step 6 — Draft the CLAUDE.md

```markdown
# <Project Name>

## Goal
<2-4 lines: what it does, who it's for>

## Tech Stack
<one bullet per present layer, frameworks with major version; omit layers that don't exist, see example below>

## Commands
<code block: build / test / lint / run per layer, each with the folder it runs in; only known/detected commands>

## Conventions
<0-15 lines — omit this section entirely if Q3 was skipped>

## Structure
<0-10 lines — only include if the layout is non-obvious (monorepo, unusual src location); omit otherwise>

## Dokumentation
<frozen block, see below>

## Testing
<frozen block, see below>

## Git
<frozen block, see below>

## Ponytail
<frozen line — see below>
```

Example `## Tech Stack` for a typical full-stack project:

```markdown
- **Frontend** (`frontend/`): React 19, TypeScript, Vite, npm
- **Backend** (`backend/`): Java 21, Spring Boot 3.4, Maven, Spring Web, Spring Data JPA
- **Data & Messaging:** PostgreSQL 16 (Flyway), MongoDB, Kafka (spring-kafka)
- **Infrastructure & IaC** (`infra/`): Terraform (azurerm), Docker, Kubernetes on AKS, Helm
```

Ponytail line — copy verbatim, matching the language the rest of the file is written in, never reworded:
- German (default): `Verwende immer das Ponytail-Plugin auf Stufe ultra (\`/ponytail ultra\`).`
- English: `Always use the Ponytail plugin at its strictest level (\`/ponytail ultra\`).`

Documentation block: copy verbatim, matching the language the rest of the file is written in, never reworded. In the German version the heading is `## Dokumentation`, in the English version `## Documentation`.

German (default):

```markdown
Nach jeder Aufgabe, bei der Code entsteht oder sich ändert, pflegst du im selben Arbeitsschritt, nicht erst auf Nachfrage, die Dokumentation unter `docs/`:
- **Entscheidungen:** Architekturentscheidungen und große neue Dependencies als ADR unter `docs/adr/` (Kontext, Entscheidung, verworfene Alternativen, Konsequenzen). Kleine Dependencies brauchen keine Doku.
- **Features:** jedes neue oder geänderte Feature unter `docs/features/`: Zweck, Ablauf, beteiligte Komponenten.
- **Patterns:** verwendete Design- und Architekturpatterns unter `docs/patterns/`: wo, warum, verworfene Alternative.
- **APIs:** Specs werden immer aus dem Code generiert (OpenAPI/Swagger für REST, GraphQL-Schema, AsyncAPI für Kafka-Topics und Events, andere Schnittstellen entsprechend). `docs/api/` enthält nur Verweise darauf, wo und wie die generierte Spec abrufbar ist, nie eine handgepflegte Kopie.

Der Code bleibt weitgehend kommentarfrei: sprechende Namen statt Kommentare, keine Javadoc-/TSDoc-Pflicht. Ein Kommentar steht nur dort, wo ein nicht offensichtliches Warum sonst verloren ginge. Bestehende Dokumente aktualisieren statt neue daneben anzulegen. Diese Datei nur anpassen, wenn sich Struktur, Befehle oder Konventionen ändern. Die Dokumentationspflicht gilt auch im Ponytail-Modus. Eine Aufgabe ist erst abgeschlossen, wenn `docs/` zum Code passt.
```

English:

```markdown
After every task that creates or changes code, update the documentation in `docs/` in the same step, without being asked:
- **Decisions:** architecture decisions and large new dependencies as an ADR in `docs/adr/` (context, decision, rejected alternatives, consequences). Small dependencies need no documentation.
- **Features:** every new or changed feature in `docs/features/`: purpose, flow, components involved.
- **Patterns:** design and architecture patterns in use in `docs/patterns/`: where, why, rejected alternative.
- **APIs:** specs are always generated from the code (OpenAPI/Swagger for REST, GraphQL schema, AsyncAPI for Kafka topics and events, other interfaces likewise). `docs/api/` only holds references to where and how the generated spec can be obtained, never a hand-maintained copy.

Code stays largely free of comments: descriptive names instead of comments, no Javadoc/TSDoc requirement. A comment only goes where a non-obvious why would otherwise be lost. Update existing documents instead of adding new ones next to them. Only update this file when structure, commands or conventions change. The documentation duty also applies in Ponytail mode. A task is only done when `docs/` matches the code.
```

Testing block: copy verbatim, matching the language the rest of the file is written in, never reworded. The heading is `## Testing` in both languages.

German (default):

```markdown
Tests entstehen mit dem Code, im selben Commit wie die Änderung:
- **Unit-Tests** für Geschäftslogik: schnell, ohne Infrastruktur.
- **Integrationstests** gegen echte Abhängigkeiten (Datenbank, Kafka usw.) per Testcontainers statt Mocks.
- **Bugfixes** beginnen mit einem Test, der den Fehler reproduziert.
- Kein Test für Trivialcode (Getter, Mapping ohne Logik, reine Konfiguration).

Diese Teststrategie geht der Minimalregel von Ponytail vor. Eine Aufgabe ist erst abgeschlossen, wenn alle Tests grün sind.
```

English:

```markdown
Tests are written with the code, in the same commit as the change:
- **Unit tests** for business logic: fast, no infrastructure.
- **Integration tests** against real dependencies (database, Kafka etc.) via Testcontainers instead of mocks.
- **Bug fixes** start with a test that reproduces the bug.
- No tests for trivial code (getters, mapping without logic, pure configuration).

This testing strategy takes precedence over Ponytail's minimal-check rule. A task is only done when all tests pass.
```

Git block: copy verbatim, matching the language the rest of the file is written in, never reworded. The heading is `## Git` in both languages.

German (default):

```markdown
Committe selbstständig nach jeder abgeschlossenen logischen Einheit, nie alle Änderungen einer Session in einem Sammel-Commit:
- Ein Commit enthält genau eine Änderung (Feature, Fix, Refactoring, Dependency-Update). Unabhängige Änderungen gezielt getrennt stagen und einzeln committen.
- Zugehörige Tests und Dokumentation in `docs/` gehören in denselben Commit wie der Code.
- Commit-Messages nach Conventional Commits: `<type>(<scope>): <beschreibung>`, z. B. `feat(backend): …`, `fix: …`, `refactor: …`, `docs: …`, `chore: …`.
- Gepusht wird nur auf ausdrückliche Anfrage.
```

English:

```markdown
Commit on your own after every completed logical unit, never all changes of a session in one catch-all commit:
- A commit contains exactly one change (feature, fix, refactoring, dependency update). Stage unrelated changes separately and commit them one by one.
- Matching tests and documentation in `docs/` go into the same commit as the code.
- Commit messages follow Conventional Commits: `<type>(<scope>): <description>`, e.g. `feat(backend): …`, `fix: …`, `refactor: …`, `docs: …`, `chore: …`.
- Only push when explicitly asked.
```

`## Goal`, `## Tech Stack`, `## Dokumentation`, `## Testing`, `## Git` and `## Ponytail` are mandatory and always present, regardless of project type.

On **Merge**: if the existing file already contains a documentation, testing or Git/commit section, replace it with the matching frozen block instead of adding a second one. Custom rules from the old section that the frozen block does not cover move to `## Conventions`.

## Step 7 — Enforce the 100-120 line cap

Count the total lines of the draft (including title, blank lines, headers). If ≤ 120, done. If over, trim in this exact order, re-counting after each step, stopping as soon as ≤ 120:

1. Delete `## Structure` entirely.
2. Delete `## Conventions` entirely.
3. Cut `## Commands` to build/test/run only (drop lint if still tight).
4. Flatten `## Tech Stack` to one bullet per layer, no sub-bullets or explanations; drop minor libraries but keep the frameworks.
5. Cut `## Goal` to 2 lines max.

Never delete or shorten `## Dokumentation`, `## Testing`, `## Git` or `## Ponytail`. Never drop `## Goal` or `## Tech Stack` below one substantive line each. Those six sections are the floor.

## Step 8 — Write CLAUDE.md

Write `CLAUDE.md` to the project root.

## Step 9 — Make sure Ponytail is installed

The CLAUDE.md relies on the Ponytail plugin, so make it available on two levels:

**Project (for everyone who opens the repo):** make sure `.claude/settings.json` in the project root contains the marketplace, the enabled plugin and the default mode. Create the file if it's missing; if it exists, add only the missing keys and keep everything else untouched (inside an existing `env` object, add only `PONYTAIL_DEFAULT_MODE`). Never write to `.claude/settings.local.json`.

```json
{
  "extraKnownMarketplaces": {
    "ponytail": {
      "source": { "source": "git", "url": "https://github.com/DietrichGebert/ponytail.git" }
    }
  },
  "enabledPlugins": { "ponytail@ponytail": true },
  "env": { "PONYTAIL_DEFAULT_MODE": "ultra" }
}
```

The `env` entry makes every new session in this project start on `ultra`: Ponytail's startup hook reads `PONYTAIL_DEFAULT_MODE`, and without it sessions start on `full`. The Ponytail line in the CLAUDE.md alone is only a request to Claude, not a setting. If `env` already sets `PONYTAIL_DEFAULT_MODE` to a different value, ask (AskUserQuestion) before changing it.

**Local (this machine):** run `claude plugin list`. If `ponytail@ponytail` is listed and enabled, do nothing. If it's installed but disabled, ask (AskUserQuestion) and run `claude plugin enable ponytail@ponytail`. If it's missing, ask (AskUserQuestion) whether to install it, then run:

```bash
claude plugin marketplace add https://github.com/DietrichGebert/ponytail.git
claude plugin install ponytail@ponytail
```

If the user declines, or the commands fail, continue and mention it in the report. The project settings still offer the install on the next session start.

## Step 10 — Report

Tell the user the final line count, which sections were included, whether `.claude/settings.json` was created or extended, the local Ponytail status (already present / installed / declined), and — if this was a Merge — a one-line note of what was kept from the old file vs. replaced. Mention that a newly installed plugin and the `ultra` default mode only take effect in a new Claude Code session.
