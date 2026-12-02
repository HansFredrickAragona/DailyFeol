# AGENTS.md — Daily Feol

## Project

- **Name:** Daily Feol
- **Status:** Scaffolding stage — docs and memory system only, no application code yet.
- **Purpose:** (TBD — fill in when decided.)

## Read first

- `docs/memory/CORE.md` — durable facts, decisions, and preferences. Loaded automatically.
- `docs/memory/INDEX.md` — index of the daily memory logs.
- `docs/memory/README.md` — memory conventions and templates.

## Memory protocol (required)

1. At the start of a session, read `docs/memory/CORE.md` and the newest rows of `docs/memory/INDEX.md`.
2. Before finishing a session, record what matters:
   - **Durable facts, decisions, preferences** → update `docs/memory/CORE.md`.
   - **Session work, context, one-off details** → append to today's daily log.
3. When a new daily log is created, add a row to `docs/memory/INDEX.md`.
4. Never delete or rewrite past daily entries. Correct them with a new entry.

### Daily logs

- Path: `docs/memory/MM-D-YYYY.md` (example: `12-2-2026.md` = December 2, 2026).
- One file per day, entries appended newest-last.
- Entry heading format: `## HH:MM — Short title`.
- Keep entries factual: what changed, why, and what is still open.

## Working rules

- Ask before destructive or irreversible actions: deleting files, `git push --force`, `git reset --hard`, dropping data, installing global tooling.
- Keep changes small and consistent with the files already in the repo.
- Do not invent facts about the project. Anything unknown goes under **Open questions** in `CORE.md`.
- Do not edit `CORE.md` to store temporary session noise — that belongs in the daily log.
- Language: English for all docs and memory.

## Commands

No build, test, or lint commands exist yet. Add them here once code is introduced.
