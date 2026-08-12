# Custodian

The Custodian is Athena's **performance scan** agent — the free tier
that finds optimization candidates without spending a token.

## What it does

The custodian scans the system for performance and hygiene
opportunities: artifacts, dead-code candidates, stale files, anything
that could be tidied or optimized. It runs **script-only** — zero
provider calls — and reports its findings for the janitor to act on.

## How it works

```
custodian scan (free, hourly)  →  findings (artifacts + dead-code candidates)
                                      │
                                      ▼
                              janitor plans + applies the optimization
```

## The free tier

The custodian is one of the **free diagnostic tiers** (like the doctor):
it runs at boot and hourly, and never spends a token. Only the reasoning
jobs (curator, enrich, janitor's LLM pass) use providers.

## Generalized example

> Every hour, the custodian sweeps for artifacts and dead-code
> candidates. It reports: 0 artifacts, N dead-code candidates. The
> janitor takes those findings and plans the cleanup — removing only
> what's clearly disposable, reporting (never removing) code candidates
> for the doctor/nurse to decide.

## Where the code lives

- `core/custodian.py` — the scan
- `autonomy/scheduler.py` — the hourly schedule
- `core/system_profiles.py` — the janitor profile (the custodian's home
  lives in the janitor's profile, mirroring the doctor's home in the
  nurse's)
