# Maintenance

How Athena keeps herself healthy. The maintenance category covers the
house agents — who diagnoses, who repairs, who scans, who cleans — and
the division of labor between them.

## The maintenance agents

| Agent | Role | Tier |
|---|---|---|
| [Doctor](Doctor) | Diagnosis — the free, read-only health check | free (zero provider) |
| [Nurse](Nurse) | Repair — the only agent allowed to edit the code | repair pass |
| [Custodian](Custodian) | Performance scan — the free optimization tier | free (zero provider) |
| [Janitor](Janitor) | Hygiene — cleanup + optimization | free scan + reasoning pass |

## The division of labor

```
doctor diagnoses  →  nurse repairs  →  doctor verifies  →  custodian scans  →  janitor cleans
```

- The **doctor** never mutates — it checks from outside.
- The **nurse** only repairs what the doctor diagnosed — in her sanctum
  scope (athena-system/), nothing else.
- The **custodian** scans for performance issues — free, script-only.
- The **janitor** applies hygiene from the custodian's findings and
  reports dead-code candidates for the doctor/nurse to decide.

## Generalized example

> A check fails in the doctor's report. The nurse (bounded, in her
> sanctum scope) applies the fix, the doctor re-runs and confirms it's
> gone. Meanwhile the custodian scans performance and the janitor
> clears disposable artifacts. The operator sees: what failed, what
> was fixed, what was optimized, what remains.

## Where the code lives

- `doctor/run.py` — `run_all` / `run_isolated` / `STATE_MUTATING`
- `doctor/nurse/__init__.py` — `repair` / `consult` / the sanctum scope
- `core/custodian.py` — the free scan tier
- `autonomy/scheduler.py` — the schedules (doctor + custodian hourly)
