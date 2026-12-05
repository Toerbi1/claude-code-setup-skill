# create-claude-md

[English](README.md) | **Deutsch**

Ein Claude Code Skill, der per kurzem Interview eine projektspezifische `CLAUDE.md` erstellt – maximal 100-120 Zeilen lang, immer mit Ziel, Tech-Stack, einer festen Dokumentationspflicht, einer Teststrategie, festen Git-Commit-Regeln und der festen Anweisung, das Ponytail-Plugin auf Stufe `ultra` zu nutzen. Fehlt Ponytail, richtet der Skill es mit ein.

## Voraussetzungen

- [Claude Code](https://claude.com/claude-code)
- Das [Ponytail-Plugin](https://github.com/DietrichGebert/ponytail) richtet der Skill bei Bedarf selbst ein.

## Installation

1. Repo klonen: `git clone https://github.com/Toerbi1/claude-code-setup-skill.git`
2. Ordner `create-claude-md/` in das globale Skills-Verzeichnis kopieren:
   - **Windows:** `%USERPROFILE%\.claude\skills\create-claude-md\`
   - **macOS/Linux:** `~/.claude/skills/create-claude-md/`
3. Neue Claude Code Session starten (Skills werden nur beim Start geladen).

```bash
# Beispiel macOS/Linux
cp -r create-claude-md ~/.claude/skills/
```

```powershell
# Beispiel Windows (PowerShell)
Copy-Item -Recurse create-claude-md "$env:USERPROFILE\.claude\skills\"
```

## Benutzung

In einer Claude Code Session, im Zielprojekt-Verzeichnis:

```
/create-claude-md
```

Alternativ reicht auch eine natürlichsprachliche Anfrage wie *"erstell mir eine CLAUDE.md für dieses Projekt"* – der Skill wird automatisch erkannt.

### Ablauf

1. **Bestehende CLAUDE.md?** Falls im Projekt schon eine `CLAUDE.md` existiert, zeigt Claude sie an und fragt: **Overwrite** (neu schreiben), **Merge** (bestehenden Inhalt behalten, nur Lücken ergänzen) oder **Abort** (abbrechen, nichts wird verändert).
2. **Tech-Stack-Erkennung.** Claude scannt das Projekt-Root und die erste Unterordner-Ebene (z. B. `frontend/`, `backend/`, `infra/`) und ordnet die Funde Schichten zu, Frameworks jeweils mit Major-Version:
   - **Frontend:** `package.json`, `tsconfig.json` (z. B. React, TypeScript, Vite)
   - **Backend:** `pom.xml`, `build.gradle`, `application.yml` (z. B. Java, Spring Boot)
   - **Data & Messaging:** Abhängigkeiten und `docker-compose*.yml` (z. B. PostgreSQL, MongoDB, Kafka)
   - **Infrastructure & IaC:** `*.tf`, `Dockerfile`, K8s-/Helm-Manifeste, `.github/` für CI/CD (z. B. Terraform, AKS, GitHub Actions)

   Andere Ökosysteme (Python, Rust, Go, .NET, PHP, Ruby) werden als Fallback erkannt. Build-, Test- und Lint-Befehle kommen aus den Manifesten oder aus `.github/`. Was eindeutig erkannt wurde, fragt Claude nicht extra ab.
3. **Kurzes Interview.** Du beantwortest bis zu drei Fragen:
   - Ziel/Zweck des Projekts (immer gefragt, kann nicht automatisch erkannt werden)
   - Tech-Stack (nur für Schichten, die in Schritt 2 fehlen oder unklar sind)
   - Konventionen/Constraints (optional, mit "skip" überspringbar)
4. **Fertige CLAUDE.md.** Claude schreibt die Datei ins Projekt-Root.
5. **Ponytail sicherstellen.** Projekt-Settings ergänzen und Ponytail bei Bedarf lokal installieren (siehe unten). Danach meldet Claude Zeilenzahl, enthaltene Abschnitte und den Ponytail-Status.

### Ergebnis

Die generierte `CLAUDE.md` enthält immer die Abschnitte `Goal`, `Tech Stack`, `Dokumentation`, `Testing`, `Git` und `Ponytail` (Pflicht), optional `Commands`, `Conventions` und `Structure` – und bleibt garantiert bei maximal 120 Zeilen.

### Dokumentationspflicht

Der Abschnitt `Dokumentation` ist ein fester Textblock (Deutsch oder Englisch). Er verpflichtet Claude, nach jeder Code-Änderung im selben Schritt `docs/` zu pflegen:

- **ADRs** unter `docs/adr/` für Architekturentscheidungen und große neue Dependencies (kleine Dependencies werden nicht dokumentiert)
- **Feature-Beschreibungen** unter `docs/features/`
- **Patterns** unter `docs/patterns/`
- **APIs:** Specs (OpenAPI/Swagger, GraphQL, AsyncAPI für Kafka) werden immer aus dem Code generiert, `docs/api/` verweist nur darauf

Der Code selbst bleibt weitgehend kommentarfrei, Kommentare gibt es nur für ein nicht offensichtliches Warum.

### Testing

Der Abschnitt `Testing` ist ein fester Textblock und geht der Minimalregel von Ponytail vor (dort nur ein einzelner Check pro nicht-trivialer Logik, keine Test-Frameworks):

- **Unit-Tests** für Geschäftslogik, ohne Infrastruktur
- **Integrationstests** gegen echte Abhängigkeiten (Datenbank, Kafka usw.) per Testcontainers statt Mocks
- Tests entstehen mit dem Code, im selben Commit; Bugfixes beginnen mit einem Test, der den Fehler reproduziert
- kein Test für Trivialcode; eine Aufgabe ist erst fertig, wenn alle Tests grün sind

Die erkannten Test-Frameworks (z. B. JUnit 5, Testcontainers, Vitest) landen im `Tech Stack`, die Testbefehle in `Commands`.

### Git-Commits

Der Abschnitt `Git` ist ebenfalls ein fester Textblock. Claude committet selbstständig nach jeder abgeschlossenen logischen Einheit statt alle Änderungen einer Session in einem Sammel-Commit:

- ein Commit pro Änderung (Feature, Fix, Refactoring, Dependency-Update)
- zugehörige Tests und Doku in `docs/` im selben Commit wie der Code
- Messages nach Conventional Commits (`feat(backend): …`, `fix: …`, …)
- Push nur auf ausdrückliche Anfrage

Bei **Merge** ersetzen die festen Blöcke vorhandene Abschnitte zu Dokumentation, Testing bzw. Git, eigene Regeln daraus wandern nach `Conventions`.

### Ponytail-Installation

Der Skill sorgt dafür, dass das [Ponytail-Plugin](https://github.com/DietrichGebert/ponytail) verfügbar ist:

- **Projekt:** In `.claude/settings.json` werden Marketplace (`extraKnownMarketplaces`) und `enabledPlugins` ergänzt. Claude Code bietet die Installation dann jedem an, der das Repo öffnet. Bestehende Einstellungen bleiben erhalten.
- **Stufe `ultra` als Standard:** In dieselbe Datei kommt `"env": { "PONYTAIL_DEFAULT_MODE": "ultra" }`. Ohne den Eintrag startet jede neue Session auf `full`, denn die Zeile in der CLAUDE.md ist nur eine Bitte an Claude und keine Einstellung.
- **Lokal:** Fehlt Ponytail auf dem eigenen Rechner, installiert Claude es nach Rückfrage per `claude plugin install`. Aktiv ist es ab der nächsten Session.

## Lizenz

[MIT](LICENSE)
