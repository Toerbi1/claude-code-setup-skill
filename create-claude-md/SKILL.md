---
name: create-claude-md
description: >
  Creates or updates a project's CLAUDE.md file. Runs a short, targeted
  interview (project goal, and only whatever tech-stack facts can't be
  auto-detected from files like package.json, pyproject.toml, go.mod,
  Cargo.toml), then writes a CLAUDE.md capped at 100-120 lines that always
  documents the goal, the tech stack, and includes the fixed Ponytail-ultra
  instruction line. If a CLAUDE.md already exists, shows it and asks whether
  to overwrite, merge, or abort — never overwrites silently. Use when the
  user asks to create, generate, write, (re)initialize, or update a
  CLAUDE.md file or Claude Code project instructions — e.g. "erstell mir
  eine CLAUDE.md für dieses Projekt", "generate a CLAUDE.md for this repo",
  "write project instructions for Claude", "set up Claude Code instructions
  here", "leg mir eine CLAUDE.md an", "document this repo for Claude Code".
  Do NOT use for general README writing, general code documentation, or
  editing unrelated docs that aren't CLAUDE.md.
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

Check whichever of these exist in the project root:

| Ecosystem | Files |
|---|---|
| JS/TS | `package.json` (+ lockfile for package manager, `scripts` for commands) |
| Python | `pyproject.toml`, `requirements.txt`, `Pipfile` |
| Go | `go.mod` |
| Rust | `Cargo.toml` |
| PHP | `composer.json` |
| Ruby | `Gemfile` |
| .NET | `*.csproj` / `*.sln` |

If build/test/lint commands aren't in the manifest, check `.github/workflows/*.yml` for the actual invocations.

If one clear stack with usable commands is found, **do not ask about it** — use it directly.

## Step 3 — Ask Q1: Goal (always, mandatory)

> In 1-2 sentences: what is this project's goal/purpose, and who is it for?

This can't be inferred from files — always ask it.

## Step 4 — Ask Q2: Tech stack (only if Step 2 was empty or ambiguous)

> I couldn't confidently detect the stack. What's the primary language/framework, package manager, and the commands to build/test/lint this project?

Skip this question entirely if Step 2 already yielded a clear stack.

## Step 5 — Ask Q3: Conventions (always offered, explicitly skippable)

> Any must-follow conventions, constraints, or things to avoid that I should capture? (Say "skip" if none.)

## Step 6 — Draft the CLAUDE.md

```markdown
# <Project Name>

## Goal
<2-4 lines: what it does, who it's for>

## Tech Stack
<4-8 lines: language, framework, package manager, key deps as bullets>

## Commands
<code block: build / test / lint / run — only known/detected commands>

## Conventions
<0-15 lines — omit this section entirely if Q3 was skipped>

## Structure
<0-10 lines — only include if the layout is non-obvious (monorepo, unusual src location); omit otherwise>

## Ponytail
<frozen line — see below>
```

Ponytail line — copy verbatim, matching the language the rest of the file is written in, never reworded:
- German (default): `Verwende immer das Ponytail-Plugin auf Stufe ultra (\`/ponytail ultra\`).`
- English: `Always use the Ponytail plugin at its strictest level (\`/ponytail ultra\`).`

`## Goal`, `## Tech Stack`, and `## Ponytail` are mandatory and always present, regardless of project type.

## Step 7 — Enforce the 100-120 line cap

Count the total lines of the draft (including title, blank lines, headers). If ≤ 120, done. If over, trim in this exact order, re-counting after each step, stopping as soon as ≤ 120:

1. Delete `## Structure` entirely.
2. Delete `## Conventions` entirely.
3. Cut `## Commands` to build/test/run only (drop lint if still tight).
4. Flatten `## Tech Stack` to one bullet per fact, no sub-bullets or explanations.
5. Cut `## Goal` to 2 lines max.

Never delete or shorten `## Ponytail`. Never drop `## Goal` or `## Tech Stack` below one substantive line each — those three sections are the floor.

## Step 8 — Write and report

Write `CLAUDE.md` to the project root. Tell the user the final line count, which sections were included, and — if this was a Merge — a one-line note of what was kept from the old file vs. replaced.
