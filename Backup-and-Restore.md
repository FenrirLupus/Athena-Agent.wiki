# Backup & Restore

Athena's data safety — the zip model.

## Full backup

A zip of `.athena/` — config, authentication, profiles, sessions,
skills, plugins, documentation. **EXCLUDES** the `athena-system/`
codebase — that's code, not data.

## Quick backup

Only the critical state files — `config.yaml`, `authentication.json`,
`sessions/`, and the profile identity files. Small and fast.

```
athena backup          # full backup
athena backup -q       # quick backup
athena import <zip>    # restore from a backup
```

## The backup schedule

The scheduler runs a **daily backup** — free (script-only, zero
provider calls). Rotating vault backups protect the archive itself.

## The wipe-test's role

The wipe test (operator-only) proves Athena rebuilds from the 4 keep
files. Backups are the operator's own safety net on top: run the wipe
test against a copy, keep your real data backed up, ship releases
confidently.

## Where the code lives

- `data/backup.py` — full/quick backup + import
- `autonomy/scheduler.py` — the daily backup schedule
