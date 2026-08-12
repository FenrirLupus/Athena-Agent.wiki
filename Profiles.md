# Profiles

Athena is multi-agent by design. Every agent is a **profile** with its
own identity, memory, emotion, and workspace.

## System Profiles (dot-prefixed)

These are Athena's house agents — created at boot, locked, and
architecture-critical:

| Profile | Role |
|---|---|
| `.default` | Athena herself — the operator's agent |
| `.nurse` | The repair agent — the ONLY one who can edit the code |
| `.janitor` | The hygiene agent — cleanup + optimization |

They are LOCKED: the settings UI shows them read-only, and the API
refuses modify/delete. They share the global config (`config.yaml`) —
the system profiles are tied together globally.

## Named Profiles (no prefix)

The operator's own agents — e.g. `kali-belladonna`. Each has its OWN
`config.yaml` (its provider selection, its identity, its settings) and
requires setup through the CLI, the WEBGUI, or manually. A named profile
is born with the **full schema** — every setting present, all null by
default — so the operator fills in what they want.

## Registration

Every profile must **register properly and exist as a properly-set-up
agent**. The boot's `ensure_all()`:

1. Seeds the built-in skills/tools/plugins into the shared homes
2. Rebuilds the default profile's layout + 6 files
3. Creates `.nurse` / `.janitor` with full layouts + 6 files
4. Materializes `profiles/.default/config.yaml` from the root seed

A wiped tree springs back: profiles register, layouts rebuild, identity
files are born full-shape.

## The Layout

```
profiles/<name>/
├── assistant/     ← ASSISTANT.md, MEMORY.md, EMOTION.md
├── user/          ← USER.md, MEMORY.md, EMOTION.md
├── agent/         ← kanban boards
├── runtime/       ← learning store, calendar, schedule
├── workspace/     ← the agent's own space
├── sandboxes/     ← isolated execution areas
├── sessions/      ← per-session message DBs
├── logs/          ← metric logs
└── events/        ← event store
```

## Generalized Example

> You want a new agent for a specific task. Create a named profile —
> it is born with the full schema (null defaults), you set its identity
> and provider via the CLI or WEBGUI, and it starts with its own
> workspace, memory, and emotion vector. The system profiles never
> change; your named agent is yours.

## Where the code lives

- `intelligence/profiles.py` — the Profile model + the 6-file completeness
- `core/system_profiles.py` — the system agents + the boot seed
- `core/config.py` — the config schema, root seed, profile_config_path
