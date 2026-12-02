# AGENTS.md — Daily Feol

## Project

- **Name:** Daily Feol
- **Status:** Scaffolding stage — docs and memory system only, no application code yet.
- **Purpose:** (TBD — fill in when decided.)

## Memory layout

| Path                          | Role                                                        |
| ----------------------------- | ----------------------------------------------------------- |
| `docs/CORE.md`                | Durable memory: facts, decisions, preferences. Auto-loaded. |
| `docs/INDEX.md`               | Index of every daily session log, newest first.             |
| `docs/README.md`              | Memory conventions and entry template.                      |
| `docs/memory/MM-D-YYYY.md`    | Session log for one day, e.g. `12-2-2026.md`.               |

- Memory (stable) and session logs (chronological) are **separate files**.
- Every daily log lives in `docs/memory/` and is named by that day's date.
- `docs/CORE.md` is injected into every session through `opencode.jsonc`.

## Session lifecycle (required)

### Start of a session

1. Read `docs/CORE.md` — it is auto-loaded, but confirm it is current.
2. Read the newest rows of `docs/INDEX.md` to see what happened recently.
3. Read the most recent daily log (today's if it exists, otherwise the last one).
4. Only then start work.

### End of a session

1. Append an entry to today's log, `docs/memory/MM-D-YYYY.md`. Create the file
   if today has none yet.
2. Add or update that file's row in `docs/INDEX.md`.
3. Promote stable facts, decisions, and preferences to `docs/CORE.md`.
4. Never delete or rewrite past daily entries. Correct them with a new entry.

## Daily log format

- Path: `docs/memory/MM-D-YYYY.md` (month, day, year — no zero padding).
- One file per day. Entries appended newest-last.
- Entry heading: `## HH:MM — Short title`.
- Record what changed, why, and what is still open.

## Working rules

- Ask before destructive or irreversible actions: deleting files, `git push --force`, `git reset --hard`, dropping data, installing global tooling.
- Keep changes small and consistent with the files already in the repo.
- Do not invent facts about the project. Anything unknown goes under **Open questions** in `docs/CORE.md`.
- Do not use `docs/CORE.md` for temporary session noise — that belongs in the daily log.
- Language: English for all docs and memory.

## Commands

No build, test, or lint commands exist yet. Add them here once code is introduced.
