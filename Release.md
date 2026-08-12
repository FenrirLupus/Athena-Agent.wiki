# Release — Athena 1.0.0

The road to the first stable release: a zip package + the athena-system
folder committed to the repo as v1.0.0.

## The release model

| Version | Meaning |
|---|---|
| 1.0.0 | STABLE — uploadable as-is |
| 0.1.0 | BETA — feature-complete, works end-to-end (current) |
| 0.0.1 | ALPHA — core barely works |

`VERSION` in `core/config.py` is the single source of truth.

## What 1.0.0 ships

- **athena-system/** committed to the repo — the complete codebase
- **A zip package** of Athena — the 4 keep files as a distributable
- The wiki as the reference (this tree)

## The stability bar

Before 1.0.0, the house must be:

- Doctor green in both modes (live + isolated)
- Wipe-test 10/10 (survival proven)
- Zero L4s after restart
- Every system .md conforming to the Standard schema
- All built-ins registered and executing

## How the release is made

1. Bug-fixing + stability pass (the current phase)
2. Re-verify: doctor, wipe test, service, regression
3. Package the zip (athena-system + config.yaml + authentication.json
   template + .secret placeholder)
4. Commit athena-system to the repo, tag v1.0.0
5. Attach the zip to the release

## The operator's checklist

- [ ] Doctor green (both modes)
- [ ] Wipe-test approved + 10/10
- [ ] Service restarted, zero L4s
- [ ] No temp files, no leaks
- [ ] Wiki reflects the real system
