# Architecture — The Two Loops

Athena runs on two loops, one brain.

## The Server Loop (forever)

The always-on service (`athena.service`). It ticks on a schedule and is
**free by default** — the tick is pure state checking, zero provider
calls. Every edge is a gate:

```
tick every N seconds ──► read shared state (vault, queues, sensors)
     ├─► GATE: message arrived?        ──► fire messaging turn (bounded)
     ├─► GATE: cron due?               ──► fire task turn (bounded)
     ├─► GATE: something changed?      ──► worth thinking about?
     ├─► GATE: thinking budget left?   ──► spend ONE provider call on thought
     ├─► GATE: health check due?       ──► run free script (no LLM)
     └─► else: sleep. Zero tokens.
```

The boot pass runs the **doctor** (health) + **custodian** (performance
scan) once at startup — both zero-provider. The scheduler re-runs the
free tiers hourly; only the reasoning jobs (curator, enrich, janitor)
use providers.

**The boot also builds the TIMELINE GRAPH first** (the 1:1 architecture
mirror — deleted-first-then-rebuilt), so the doctor's graph-integrity
check verifies a PRESENT graph and the wiring diagram is ready the
moment the operator opens it.

## The Messaging Loop (bounded turn)

User message → model call → tool calls → model call → final reply.
Hard caps keep it terminating:

- The model chooses to stop (no tool calls) — the normal exit.
- Hard iteration cap (`max_iterations`).
- User interrupt mid-turn breaks out immediately.

## Inputs → Outputs

**Inputs (gates):** messages · cron schedule · queue state · file changes
· provider health · thinking budget.

**Outputs:** replies · memory writes · vault entries · scheduled jobs ·
tool calls · emotion updates.

## The Doctrine

- **Learn by doing.** Athena doesn't claim to know how; she tries, verifies,
  and the proven path becomes a skill.
- **Free by default.** Mechanical work (diagnosis, scans, backup) never
  spends a token. Provider calls are reserved for reasoning.
- **The house runs itself.** Profiles register, the doctor watches, the
  nurse repairs, the janitor cleans — all on schedules.

## Where the code lives

- `athena.py` — the service entry + boot pass
- `core/server.py` — the server loop / gates
- `core/conversation_loop.py` — the bounded messaging loop
- `autonomy/scheduler.py` — the cron + service schedules
