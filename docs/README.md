# Memory conventions

The project keeps two kinds of memory, deliberately separated:

- **Stable memory** in `CORE.md` — small, slow-changing, always in context.
- **Session logs** in `memory/` — chronological, one file per day, read on demand.

This folder is the source of truth for both. It is written for humans and
OpenCode agents.

## Files

| Path                  | Purpose                                              | Loaded automatically?  |
| --------------------- | ---------------------------------------------------- | ---------------------- |
| `CORE.md`             | Durable facts, decisions, preferences, conventions    | Yes (`opencode.jsonc`) |
| `INDEX.md`            | Index of every daily log, newest first                | No                     |
| `README.md`           | These conventions                                     | No                     |
| `memory/MM-D-YYYY.md` | Session log for one day                               | No                     |

## Session lifecycle

**At the start of a session** an agent reads:

1. `CORE.md` (auto-loaded by OpenCode).
2. The newest rows of `INDEX.md`.
3. The latest daily log — today's file if it exists, otherwise the previous one.

**At the end of a session** an agent:

1. Appends an entry to today's log in `memory/`.
2. Adds or updates that log's row in `INDEX.md`.
3. Promotes any stable fact, decision, or preference to `CORE.md`.

## What goes where

- **`CORE.md`** — anything that should still be true in three months: purpose,
  stack, key decisions and their reasoning, user preferences, naming rules.
  Keep it short. If it changes weekly, it is not core.
- **Daily log** — what happened in a session: tasks, discoveries, dead ends,
  open questions, links, commands that worked.
- **`INDEX.md`** — one row per daily log, so history is scannable.

Promote a fact from a daily log to `CORE.md` when it becomes stable. Leave the
original log entry in place.

## Daily log naming

`MM-D-YYYY.md` — month, day, year, no zero padding.

Examples:

- December 2, 2026 → `memory/12-2-2026.md`
- January 9, 2027 → `memory/1-9-2027.md`

One file per day. If the file already exists, append to it.

## Entry template

Append this to today's file (newest last):

```md
## HH:MM — Short title

**Goal:** What we set out to do.

**Done**
- Change or result.

**Decisions**
- Decision, with the reason.

**Open questions**
- Anything unresolved.
```

## Rules

1. Never delete or rewrite history. Correct mistakes with a new entry.
2. Keep entries factual and short. Link to files instead of pasting them.
3. Record decisions with *why*, not just *what*.
4. After creating a daily log, add it to `INDEX.md`.
5. Do not store secrets, tokens, or personal data here.

## INDEX.md row format

```md
| Date | File | Summary |
| --- | --- | --- |
| 2026-12-02 | [12-2-2026.md](memory/12-2-2026.md) | Initial scaffold: memory system, AGENTS.md, config. |
```
