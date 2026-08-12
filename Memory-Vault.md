# Memory & Vault

Athena's two-layer record: the notes she thinks with (memory) and the
archive she remembers from (vault).

## Memory — the notes (List schema)

Memory is a per-profile, per-side note store:

- `assistant/MEMORY.md` — HER notes ("I was told...")
- `user/MEMORY.md` — what is known about the operator

MEMORY.md is the **List Markdown Schema** — a pure list of entries,
each `---` delimited:

```
---
# Entry title
- a bullet fact
---
# Another entry
- another fact
```

The memory rule: keep it lean. When full, simplify — consolidate, trim,
merge — never drop what matters.

## The Vault — the archive (cells & rows)

The vault is a SQLite archive of everything Athena has seen:

- `sessions/vault/vault.db` — the chronological archive
- rotating backups — `vault-backup-###.db`
- one file per session — `sessions/session-{UUID}.db`

**The cell is the coordinate, the row is the meaning.** A query filters
and sorts BY a cell, but ALWAYS returns full rows.

## Knowledge — learn by doing

Athena learns by doing:

- **Repeated success** → becomes a skill
- **Repeated friction** → becomes a fix
- **Unused knowledge** → becomes archive

The curator evaluates skills and plugins from factual evidence and
builds NEW skills from proven paths.

## Where the code lives

- `core/db.py` — the SQLite layer
- `intelligence/memory.py` — the memory store
- `intelligence/curator.py` — the learning/curation pass
- `intelligence/skills.py` — the skill index
