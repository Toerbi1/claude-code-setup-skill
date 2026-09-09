# create-claude-md

Ein Claude Code Skill, der per kurzem Interview eine projektspezifische `CLAUDE.md` erstellt – maximal 100-120 Zeilen lang, immer mit Ziel, Tech-Stack und der festen Anweisung, das Ponytail-Plugin auf Stufe `ultra` zu nutzen.

## Installation

1. Ordner `create-claude-md/` in das globale Skills-Verzeichnis kopieren:
   - **Windows:** `%USERPROFILE%\.claude\skills\create-claude-md\`
   - **macOS/Linux:** `~/.claude/skills/create-claude-md/`
2. Neue Claude Code Session starten (Skills werden nur beim Start geladen).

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
2. **Tech-Stack-Erkennung.** Claude scannt automatisch `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml` etc. – erkannte Fakten werden nicht extra abgefragt.
3. **Kurzes Interview.** Du beantwortest bis zu drei Fragen:
   - Ziel/Zweck des Projekts (immer gefragt, kann nicht automatisch erkannt werden)
   - Tech-Stack (nur falls Schritt 2 nichts Eindeutiges gefunden hat)
   - Konventionen/Constraints (optional, mit "skip" überspringbar)
4. **Fertige CLAUDE.md.** Claude schreibt die Datei ins Projekt-Root und meldet Zeilenzahl sowie enthaltene Abschnitte.

### Ergebnis

Die generierte `CLAUDE.md` enthält immer die Abschnitte `Goal`, `Tech Stack` und `Ponytail` (Pflicht), optional `Commands`, `Conventions` und `Structure` – und bleibt garantiert bei maximal 120 Zeilen.
