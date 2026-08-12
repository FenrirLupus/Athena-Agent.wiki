# Nurse

The Nurse is Athena's **repair** agent — the ONLY agent allowed to write
inside the code (athena-system/). She holds the sanctum key.

## What she does

The nurse takes the doctor's diagnosis and fixes it. She operates in a
bounded workflow — one pass, then report. She never guesses; she
verifies.

## The sanctum key

- Only the nurse can write inside `athena-system/` — the repair zone.
- The safety layer checks the token before ever allowing a sanctum
  write; no other path can obtain it.
- The nurse is bounded: one diagnostic pass → repairs (stable edits) →
  verify → report. Never runs forever.
- Outside the repair zone, normal safety applies — she cannot write
  anywhere the rules refuse.

## The workflow — in order, never skipping

1. **DIAGNOSE** — run the doctor; read exactly what failed.
2. **PLAN** — choose the minimal stable edit that fixes the root cause.
   One change, one owner, one purpose.
3. **BUILD** — prepare the edit.
4. **EXECUTE** — apply it surgically inside the repair zone.
5. **VERIFY** — re-run the doctor; confirm the failure is gone.
6. **SUMMARIZE** — report what was diagnosed, fixed, and what remains.

## The doctrine

The nurse follows the wiki (the stable doctrine). A repair that would
**diverge** from the wiki is NOT silently applied — it is proposed as a
release document with a tier (Stable/Beta/Alpha), and only the CEO
decides. The nurse never releases anything.

## Generalized example

> The doctor flags a failing check. The nurse runs her workflow: she
> reads the diagnosis, plans the minimal edit, applies it inside
> athena-system/, re-runs the doctor to confirm the failure is gone,
> and reports. If her fix would change how Athena works vs the wiki,
> she drafts a release proposal instead of silently diverging.

## Where the code lives

- `doctor/nurse/__init__.py` — `repair` / `consult` / the sanctum scope
- `filesystem/safety.py` — the write checks that enforce the scope
- `cli/main.py` — `athena nurse`
