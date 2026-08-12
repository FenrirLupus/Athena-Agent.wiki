# Doctor, Nurse, Janitor

Athena's house agents — a clean division of labor.

## The Doctor — diagnosis (free, read-only)

The doctor is a **read-only diagnostic** — it checks the install from
OUTSIDE, never mutates state, never runs inside the live server's
process.

**Two modes:**

| Mode | When | What |
|---|---|---|
| `run_all(live=True)` | The service's boot + hourly pass | ~500 read-only checks against the real tree, in-process. Zero state mutation possible. |
| `run_isolated()` | The deep audit (CLI, nurse, scheduler) | The FULL suite in a fresh subprocess — any state it touches is its own, self-cleaning. |

The state-mutating tests (profiles, snapshots, tempdirs) are **skipped
in live mode** — a diagnostic running inside the live process must never
create state. They run only in the isolated subprocess.

## The Nurse — repair (the only coder)

The nurse holds the **sanctum key**: the ONLY agent allowed to write
inside `athena-system/`. Her workflow:

1. **DIAGNOSE** — run the doctor; read exactly what failed
2. **PLAN** — the minimal stable edit
3. **BUILD** — prepare the edit
4. **EXECUTE** — apply it surgically in the repair zone
5. **VERIFY** — re-run the doctor; confirm the failure is gone
6. **SUMMARIZE** — what was diagnosed, fixed, what remains

She never guesses — she verifies. One change, one owner, one purpose.

## The Janitor — hygiene & optimization

The janitor runs the free **custodian scan** (performance) and handles
cleanup. Its free tier runs hourly like the doctor's — zero provider
calls. The reasoning-heavy hygiene passes use providers sparingly.

## The division

```
doctor diagnoses  →  nurse repairs  →  doctor verifies  →  janitor cleans
```

The doctor never mutates. The nurse only repairs what the doctor found.
The janitor keeps the house tidy.

## Generalized Example

> A check fails in the doctor's report. The nurse (bounded, in her
> sanctum scope) applies the fix, the doctor re-runs and confirms it's
> gone. The operator sees: what failed, what was fixed, what remains.

## Where the code lives

- `doctor/run.py` — `run_all` / `run_isolated` / `STATE_MUTATING`
- `doctor/nurse/__init__.py` — `repair` / `consult` / the sanctum scope
- `core/custodian.py` — the free scan tier
- `autonomy/scheduler.py` — the schedules (doctor + custodian hourly)
