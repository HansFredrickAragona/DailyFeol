# CORE memory

Durable project knowledge. This file is loaded into every OpenCode session, so
keep it short and stable. Session details belong in the daily logs.

## Project

- **Name:** Daily Feol
- **Purpose:** (TBD)
- **Stack:** (TBD — docs scaffold only for now)
- **Status:** Scaffolding — no application code yet.

## Decisions

| Date       | Decision                                                        | Why                                                          |
| ---------- | --------------------------------------------------------------- | ------------------------------------------------------------ |
| 2026-12-02 | Memory = dated daily logs + `CORE.md` + `INDEX.md`              | Keeps history complete while surfacing stable facts quickly. |
| 2026-12-02 | Agent rules in a single root `AGENTS.md` + project `opencode.jsonc` | One obvious place for rules; config stays minimal.        |
| 2026-12-02 | Conservative OpenCode permissions                               | Destructive shell commands should always need a human.       |
| 2026-12-02 | Docs language: English                                          | Consistency across memory and documentation.                 |
| 2026-12-02 | Stable memory in `docs/CORE.md`; daily logs in `docs/memory/`   | Keeps always-loaded context small; logs stay chronological.  |

## Preferences

- Update `CORE.md` only for durable facts; use daily logs for everything else.
- Ask before destructive or irreversible actions.
- At the start of every session, read `docs/INDEX.md` and the latest daily log.
- At the end of every session, append to today's log in `docs/memory/` and update `docs/INDEX.md`.
- Reference files by path (for example `docs/CORE.md`) instead of quoting them.

## Conventions

- Daily logs live in `docs/memory/` and are named `MM-D-YYYY.md` (month, day, year — no zero padding).
- Daily entries use `## HH:MM — Title`, appended newest-last.
- `docs/INDEX.md` is updated whenever a daily log is created or extended.

## Open questions

- What is Daily Feol's actual purpose and target platform?
- Which tech stack will be used?
- Will this be a public or private repository?
