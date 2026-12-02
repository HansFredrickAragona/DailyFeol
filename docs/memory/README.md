# Memory conventions

This folder is the project's long-term memory. It is written for both humans
and OpenCode agents.

## Files

| File            | Purpose                                                       | Loaded automatically? |
| --------------- | ------------------------------------------------------------- | --------------------- |
| `CORE.md`       | Durable facts, decisions, preferences, conventions            | Yes (`opencode.jsonc`) |
| `INDEX.md`      | Index of every daily log, newest first                        | No                    |
| `MM-D-YYYY.md`  | Chronological log for one day                                 | No                    |
| `README.md`     | These conventions                                             | No                    |

## What goes where

- **CORE.md** — anything that should still be true in three months: purpose,
  stack, key decisions and their reasoning, user preferences, naming rules.
  Keep it short. If it changes weekly, it is not core.
- **Daily log** — what happened in a session: tasks, discoveries, dead ends,
  open questions, links, commands that worked.
- **INDEX.md** — one row per daily log, so history is scannable.

Promote a fact from a daily log to `CORE.md` when it becomes stable. Leave the
original log entry in place.

## Daily log naming

`MM-D-YYYY.md` — month, day, year, no zero padding.

Examples:

- December 2, 2026 → `12-2-2026.md`
- January 9, 2027 → `1-9-2027.md`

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
| 2026-12-02 | [12-2-2026.md](12-2-2026.md) | Initial scaffold: memory system, AGENTS.md, config. |
```
