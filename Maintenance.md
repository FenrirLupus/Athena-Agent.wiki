# Maintenance

How Athena keeps herself healthy. The maintenance category covers the
house agents — who diagnoses, who repairs, who scans, who cleans.

**The full detail of each system lives in the [Systems](Systems) page
— the generalized overview of every subsystem.** This page is the
category summary.

## The maintenance agents

| System | Role | Tier | Detail |
|---|---|---|---|
| Doctor | Diagnosis — the free, read-only health check | free (zero provider) | [Systems · Doctor](Systems#doctor--the-diagnosis-system) |
| Nurse | Repair — the only agent allowed to edit the code | repair pass | [Systems · Nurse](Systems#nurse--the-repair-system) |
| Custodian | Performance scan — the free optimization tier | free (zero provider) | [Systems · Custodian](Systems#custodian--the-performance-scan-system) |
| Janitor | Hygiene — cleanup + optimization | free scan + reasoning pass | [Systems · Janitor](Systems#janitor--the-hygiene-system) |

## The division of labor

```
doctor diagnoses  →  nurse repairs  →  doctor verifies  →  custodian scans  →  janitor cleans
```

- The **doctor** never mutates — it checks from outside (including the
  TIMELINE GRAPH's integrity — existence, freshness, 1:1 probe).
- The **nurse** only repairs what the doctor diagnosed — in her sanctum
  scope (athena-system/), nothing else.
- The **custodian** scans for performance issues — free, script-only;
  dead-code candidates come from the TIMELINE MAPPER (the one source of
  truth), so only confirmed orphans are reported.
- The **janitor** applies hygiene from the custodian's findings and
  reports dead-code candidates for the doctor/nurse to decide.
- **The Evidence Doctrine:** graphs + logs are clues, never verdicts —
  every finding is cross-referenced to the actual code before action.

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
