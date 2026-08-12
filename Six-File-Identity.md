# The 6-File Identity

Every profile carries the same six system files — the complete identity
of the agent on both sides of the conversation:

| File | Side | What it holds |
|---|---|---|
| `ASSISTANT.md` | assistant/ | The agent's identity (who she is) |
| `MEMORY.md` | assistant/ | Her own notes |
| `EMOTION.md` | assistant/ | Her emotion vector |
| `USER.md` | user/ | The operator's identity |
| `MEMORY.md` | user/ | What is known about the operator |
| `EMOTION.md` | user/ | The operator's emotion vector |

The rule: **every profile ALWAYS has all 6 files.** `ensure_profile_files`
creates the missing ones with defaults — identity files are born full-shape
(all fields null, ready to fill in).

## ASSISTANT.md — the agent identity

Follows the Standard Markdown Schema (see [the schema page](Standard-Markdown-Schema)):

```
---
name_first: null
name_last: null
...
role: "Agent"
---
                ← empty line
# Who I Am      ← the BODY (no delimiters)
# What I Do
# Boundaries
                ← empty line
---
# Footer
---
```

## MEMORY.md — the List schema

MEMORY.md is the ONE file with a different shape: the **List Markdown
Schema** — a pure list of entries, each `---` delimited:

```
---
# Entry title
- a bullet fact
---
# Another entry
- another fact
```

It is exempt from the Standard sandwich — it is designed to ONLY be a
list of entries. The memory reader splits on `---`.

## EMOTION.md — vector in the header, axes in the body

```
---
# Emotional Vectors        ← the HEADER (the YAML vars)
joy: +0.00
...
mood: "..."
---
                ← empty line
# Joy Axis                  ← the BODY (axis info, no delimiters)
**Serenity → Joy → Ecstasy**
- Mixed with trust: Love
...
                ← empty line
---
# Footer
---
```

## Where the code lives

- `intelligence/profiles.py` — `ensure_profile_files` (the 6-file guarantee)
- `core/emotion.py` — `write_emotion` (the EMOTION.md generator)
