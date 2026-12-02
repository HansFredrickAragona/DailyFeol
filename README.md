# Daily Feol

> Status: scaffolding — docs and memory system, no application code yet.

Daily Feol is a personal project in early setup. This repository currently holds
the project memory and the rules that AI agents follow when working here.

## Structure

```text
.
├── AGENTS.md               # Rules and context for OpenCode agents
├── opencode.jsonc          # Project OpenCode config (schema, memory, permissions)
├── README.md               # This file
└── docs/
    ├── CORE.md             # Durable memory (auto-loaded every session)
    ├── INDEX.md            # Index of daily session logs
    ├── README.md           # Memory conventions and template
    └── memory/
        └── MM-D-YYYY.md    # One session log per day, e.g. 12-2-2026.md
```

## Memory system

The project remembers things across sessions using two separate kinds of memory:

- **`docs/CORE.md`** — short, stable knowledge: purpose, stack, decisions,
  preferences. Loaded into every OpenCode session via `instructions`.
- **`docs/memory/MM-D-YYYY.md`** — chronological session logs, one file per day,
  named by that day's date.
- **`docs/INDEX.md`** — one row per daily log so history stays navigable.

At the start of a session an agent reads `CORE.md`, `INDEX.md`, and the latest
log. At the end, it appends to today's log, updates the index, and promotes
stable facts to `CORE.md`.

See [`docs/README.md`](docs/README.md) for conventions and the entry template.

## Next steps

- [ ] Decide the product purpose and tech stack.
- [ ] Record the decision in `docs/CORE.md`.
- [ ] Add application code and document build/test commands in `AGENTS.md`.
