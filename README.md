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
    └── memory/
        ├── CORE.md         # Durable facts, decisions, preferences (auto-loaded)
        ├── INDEX.md        # Index of daily logs
        ├── README.md       # Memory conventions and template
        └── MM-D-YYYY.md    # One file per day, e.g. 12-2-2026.md
```

## Memory system

The project remembers things across sessions in `docs/memory/`:

- **`CORE.md`** — short, stable knowledge: purpose, stack, decisions, preferences.
  Loaded into every OpenCode session via `instructions`.
- **`INDEX.md`** — one row per daily log so history stays navigable.
- **`MM-D-YYYY.md`** — chronological session notes, newest-last.

See [`docs/memory/README.md`](docs/memory/README.md) for conventions and the
entry template.

## Next steps

- [ ] Decide the product purpose and tech stack.
- [ ] Record the decision in `docs/memory/CORE.md`.
- [ ] Add application code and document build/test commands in `AGENTS.md`.
