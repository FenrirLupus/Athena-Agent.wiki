# Doctor

The Doctor is Athena's **diagnosis** agent — the free, read-only health
check. It never mutates state, never repairs, never runs inside the
live server's process in a way that can change it.

## What it does

The doctor checks the install from OUTSIDE — like a physician examining
a patient without opening them up. It runs hundreds of checks across the
system and reports: ok / warn / fail.

## The two modes

| Mode | When | What |
|---|---|---|
| `run_all(live=True)` | The service's boot + hourly pass | ~500 read-only checks against the real tree, in-process. Zero state mutation possible. |
| `run_isolated()` | The deep audit (CLI, nurse, scheduler) | The FULL suite in a fresh subprocess — any state it touches is its own, self-cleaning. |

The state-mutating tests (profiles, snapshots, tempdirs) are **skipped
in live mode** — a diagnostic running inside the live process must never
create state. They run only in the isolated subprocess.

## What it checks

- Integrity (the file baseline — nothing changed that shouldn't be)
- Profiles (layouts, the 6-file completeness, the schema)
- Providers (the chain, the catalog, the secrets)
- Safety & scope (the sanctum, the bounds)
- Services & schedules (the doctor + custodian hourly model)
- Context (compression, retrieval, the frontmatter contract)
- The built-ins (tools register, skills load, plugins self-register)

## Generalized example

> Run `athena doctor`. It checks the house from outside — db, provider,
> integrity — and prints ALL CLEAR or ISSUES FOUND with the specifics.
> The hourly scheduler runs the same checks automatically; the boot
> runs a free pass at startup. The doctor only reports — it never
> touches what it examines.

## The division

The doctor **diagnoses**. The nurse **repairs**. The janitor **cleans**.
The doctor verifies every repair before it's considered done.

## Where the code lives

- `doctor/run.py` — `run_all` / `run_isolated` / `STATE_MUTATING`
- `doctor/core/20_core.py` — the integrity/safety checks
- `cli/main.py` — `athena doctor`
- `athena.py` — the boot free pass
