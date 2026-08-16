# Systems

Athena's subsystems — each one a system with a purpose and a way of
functioning. This page maps them all in one place.

---

## Doctor — the diagnosis system

**Purpose:** check the health of the house from the outside.

**How it functions:** read-only diagnostics — hundreds of checks
(integrity, profiles, providers, safety, context, built-ins, and the
TIMELINE GRAPH itself) that report ok/warn/fail. Two modes: `live`
(the boot + hourly pass, in-process, zero mutation) and `isolated`
(the deep audit in a fresh subprocess). It never repairs; it reports.

**The graph-integrity check (08-15):** the doctor verifies the timeline
graph — its existence, freshness (no source file newer than the graph),
unique node ids, a sane node band, spot-checks that dead nodes are truly
unreferenced + alive nodes have real references, and an internal 1:1
probe (an imported-but-unused module must map module=alive,
function=dead). A mapper regression is caught before anyone trusts a
wrong map.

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
**The 08-15 upgrade:** dead-code candidates now come from the TIMELINE
MAPPER (the one source of truth with the 5 accuracy rules) instead of a
separate hand-rolled tracer — the scan reports only mapper-confirmed
dead code (0 false positives from registry pointers, framework
decorators, or dynamic lookups).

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

## The Parallel Queue — the execution system

**Purpose:** concurrent turns without races.

**How it functions:** per-profile lanes; each lane's requests execute
concurrently (dynamic workers up to cores÷2, spawned on demand, idle-exit
~60s) but PUBLISH in arrival order (a reorder buffer under one lock). The
operator's active profile is never delayed by another profile's calls.
Results complete oldest→newest.

---

## The Workflow system — the callable lanes

**Purpose:** the basis and baseline of every LLM call.

**How it functions:** 10 built-in single-.md workflows (auditor,
conversation, counselor, learning, programmer, researcher, roleplay,
strategist, teaching, writer) in `athena-system/workflows/builtin/` —
Header (YAML frontmatter: name/description/when/safety/requirements) ›
Body (doctrine gates) › Footer (checklist), exactly 4 `---` delimiters.
The START call selects a lane; the CONTINUE calls fulfill its sections +
requirements. **The 08-15 upgrade:** workflows are first-class callables —
`workflow:<name>` dispatches like `skill:<name>` (the model loads a
lane's full contract on demand), and all 10 lanes are advertised in the
function schema. If none of the built-ins match the operator's ask, she
offers to create a custom workflow (honored when asked directly, pushing
back only when it already exists).

---

## The Timeline Graph — the architecture mirror

**Purpose:** map the code 1:1 so the house can see itself.

**How it functions:** an AST mapper builds an operations graph (every
module, function, class, method, import, annotation, attribute read,
name load, callback, decorator, dynamic lookup, and config reference =
a node or an edge). **The 5 accuracy rules (08-15):** base-class
inheritance edges, dict-dispatch/registry references, framework
decorator registration, f-string dynamic lookups (prefix resolution),
and config/manifest symbol references. A function is ALIVE only when
something calls/refs/imports it — a `defines` edge from an alive module
is containment, not usage (imported ≠ used). The boot builds the graph
(deleted-first-then-rebuild); the doctor verifies it; the custodian
reports dead code from it. The graph is a candidate generator — every
finding is cross-referenced to the real code before any action.

---

## The Evidence Doctrine — the cross-reference rule

**Purpose:** graphs and logs are clues, never verdicts.

**How it functions:** the TIMELINE GRAPHS + METRIC LOGS show
possibilities (sick nodes, dead code, error bursts, guardrail blocks).
A finding is evidence to investigate, never a conclusion. ALWAYS
cross-reference: from the graph/log to the ACTUAL code and files they
reference — trace imports, check callers, confirm the failure
reproduces. Only a verified root cause is worth repairing; only a
confirmed orphan is worth cleaning. The code wins when it contradicts
the graph. (Carried by the Nurse + Janitor instructions.)

---

## The rule across all systems

Every system has ONE owner and ONE purpose. A change that requires a
restart MUST be restarted. Mechanical work never spends a token.
Every fix ships house-wide — never a one-off.
