# Systems

Athena's subsystems — each one a system with a purpose and a way of
functioning. This page maps them all in one place.

---

## Doctor — the diagnosis system

**Purpose:** check the health of the house from the outside.

**How it functions:** read-only diagnostics — hundreds of checks
(integrity, profiles, providers, safety, context, built-ins) that
report ok/warn/fail. Two modes: `live` (the boot + hourly pass,
in-process, zero mutation) and `isolated` (the deep audit in a fresh
subprocess). It never repairs; it reports.

*(the diagnosis system — see [Maintenance](Maintenance))*

---

## Nurse — the repair system

**Purpose:** fix what the doctor diagnosed — the only agent allowed to
write inside the code.

**How it functions:** holds the sanctum key. Bounded workflow:
diagnose → plan → build → execute → verify → summarize. Repairs only
inside athena-system/; a repair that would diverge from the wiki is
proposed as a release document, never silently applied.

*(the repair system — see [Maintenance](Maintenance))*

---

## Custodian — the performance scan system

**Purpose:** find optimization candidates without spending a token.

**How it functions:** a free, script-only scan (boot + hourly) that
reports artifacts and dead-code candidates for the janitor to act on.

*(the performance scan — see [Maintenance](Maintenance))*

---

## Janitor — the hygiene system

**Purpose:** keep the house tidy.

**How it functions:** dry-run by default; removes only clearly
disposable artifacts; reports code candidates (never removes code).
Works from the custodian's findings; records every sweep.

*(the hygiene system — see [Maintenance](Maintenance))*

---

## Vault — the archive system

**Purpose:** remember everything Athena has seen.

**How it functions:** a SQLite archive (`vault.db`) with rotating
backups and one file per session. The cell is the coordinate, the row
is the meaning — queries filter/sort by a cell but always return full
rows.

→ [Memory & Vault](Memory-Vault)

---

## Memory — the notes system

**Purpose:** the notes Athena thinks with, two-sided.

**How it functions:** per-profile, per-side MEMORY.md (assistant = her
notes, user = facts about the operator), in the List schema. Keep it
lean — simplify when full, never drop what matters.

→ [Memory & Vault](Memory-Vault)

---

## Emotion — the feeling system

**Purpose:** track the emotional state of both sides.

**How it functions:** a Plutchik 8-axis vector (-1..+1) with the 24×24
averaging table. The gauge updates the vector each turn from the words
spoken; EMOTION.md holds the vector in the header and the axis info in
the body.

→ [Emotion System](Emotion-System)

---

## Profiles — the identity system

**Purpose:** register every agent and give it a proper setup.

**How it functions:** system profiles (dot-prefixed, locked, sharing
the global config) + named profiles (own config, full schema born
null). Every profile always has the 6-file identity.

→ [Profiles](Profiles) · [The 6-File Identity](Six-File-Identity)

---

## Safety & Scope — the boundary system

**Purpose:** keep Athena inside her house.

**How it functions:** the resolve/check layer — writes refused outside
.athena/ and inside the sanctum (athena-system/), except the nurse in
her repair scope. The bounds rule: in-house work silent, out-of-bounds
asks.

→ [Safety & Scope](Safety-and-Scope)

---

## The Markdown Format — the schema system

**Purpose:** every .md follows a contract.

**How it functions:** the Standard Markdown Schema (4-delimiter
sandwich: Header/Body/Footer) for system files; the List schema for
MEMORY.md. The formatter ensures the sandwich; the doctor enforces it.

→ [Standard Markdown Schema](Standard-Markdown-Schema)

---

## Tools, Skills & Plugins — the capability system

**Purpose:** extend Athena with hands-off operations, judgment, and
bundles.

**How it functions:** tools (TOOL.md + references + scripts, one tool
per script), skills (SKILL.md + references, no code), plugins
(plugin.yaml + all four). Built-ins live inside athena-system/ and
survive wipes.

→ [Tools, Skills & Plugins](Tools-Skills-Plugins)

---

## Scheduler — the timing system

**Purpose:** run the house on schedule.

**How it functions:** cron + service schedules — the free tiers
(doctor, custodian, backup, restart) run script-only with zero tokens;
the reasoning jobs (curator, enrich, janitor) use providers.

→ [Running Athena](Running-Athena)

---

## Backup — the safety system

**Purpose:** never lose the house.

**How it functions:** full + quick zips of the data (never the code),
daily script-only schedule, rotating vault backups.

→ [Backup & Restore](Backup-and-Restore)

---

## The rule across all systems

Every system has ONE owner and ONE purpose. A change that requires a
restart MUST be restarted. Mechanical work never spends a token.
Every fix ships house-wide — never a one-off.
