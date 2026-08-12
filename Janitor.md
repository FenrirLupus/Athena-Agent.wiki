# Janitor

The Janitor is Athena's **hygiene** agent — cleanup + optimization,
working from the custodian's free scan.

## What it does

The janitor keeps the house tidy: removes disposable artifacts, applies
optimizations from the custodian's findings, and reports code-level
candidates for the doctor/nurse to decide. It never edits code.

## The scope

- **OUTSIDE athena-system:** disposable artifacts — workspace scratch,
  stale temp files, old backups beyond the retention window. These may
  be REMOVED (with care, and only clearly-disposable patterns).
- **INSIDE athena-system:** dead-code candidates — modules with no
  entry point (no run()/fix()/main), orphaned files. These are only
  REPORTED; the doctor/nurse decides what to remove. The janitor never
  edits code.

## The sweep — conservative by default

- Every sweep is **DRY-RUN by default**: report candidates, remove
  nothing unless explicitly told to apply (--apply).
- Only touch files older than the stale threshold (30 days).
- NEVER delete: code (inside athena-system), the vault, session files,
  the .secret store, permissions.json, or anything the doctor/nurse
  hasn't cleared.
- State lives in `operations/janitor.json` — every sweep is recorded.

## The doctrine

The janitor follows the wiki (the stable doctrine). An optimization
that would **diverge** from the wiki is NOT silently applied — it is
proposed as a release document with a tier (Stable/Beta/Alpha), and
only the CEO decides. The janitor never releases anything.

## Generalized example

> The custodian scans and reports 94 dead-code candidates. The janitor
> dry-runs a sweep: it flags the candidates, removes the clearly-
> disposable workspace scratch, and reports the code candidates (path +
> reason) for the doctor to verify and the nurse to decide. The house
> stays tidy; nothing is removed on a guess.

## Where the code lives

- `core/custodian.py` — the free scan the janitor works from
- `autonomy/scheduler.py` — the janitor schedule
- `core/system_profiles.py` — the janitor profile body
