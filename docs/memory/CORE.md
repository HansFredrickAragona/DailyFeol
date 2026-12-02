# CORE memory

Durable project knowledge. This file is loaded into every OpenCode session, so
keep it short and stable. Session details belong in the daily logs.

## Project

- **Name:** Daily Feol
- **Purpose:** (TBD)
- **Stack:** (TBD — docs/memory scaffold only for now)
- **Status:** Scaffolding — no application code yet.

## Decisions

| Date       | Decision                                                        | Why                                                          |
| ---------- | --------------------------------------------------------------- | ------------------------------------------------------------ |
| 2026-12-02 | Memory = dated daily logs + `CORE.md` + `INDEX.md`              | Keeps history complete while surfacing stable facts quickly. |
| 2026-12-02 | Agent rules in a single root `AGENTS.md` + project `opencode.jsonc` | One obvious place for rules; config stays minimal.        |
| 2026-12-02 | Conservative OpenCode permissions                               | Destructive shell commands should always need a human.       |
| 2026-12-02 | Docs language: English                                          | Consistency across memory and documentation.                 |

## Preferences

- Update `CORE.md` only for durable facts; use daily logs for everything else.
- Ask before destructive or irreversible actions.
- Reference files by path (for example `docs/memory/CORE.md`) instead of quoting them.

## Conventions

- Memory file names: `MM-D-YYYY.md` (month, day, year — no zero padding).
- Daily entries use `## HH:MM — Title`, appended newest-last.
- `INDEX.md` is updated whenever a daily log is created.

## Open questions

- What is Daily Feol's actual purpose and target platform?
- Which tech stack will be used?
- Will this be a public or private repository?
