# The Wipe Test

*Part of the [Developer](Developer) section — the operator-only side of
Athena.*

The **operator-only developer survival test** — proof that Athena can be
wiped down to 4 files and spring back fully operational.

## The 4 keep files

```
athena-system/       ← the CODE (her brain — the system files live inside)
config.yaml          ← the global seed config
authentication.json  ← the provider catalog/credentials
.secret              ← API keys
```

The test deletes EVERYTHING else (profiles, skills, plugins, tools,
logs, sessions, vault, operations) and verifies Athena reconstructs:

1. The root config.yaml seeds the default profile
2. System profiles register (dot-prefixed)
3. No phantom non-system agents
4. Every profile rebuilds full layout
5. All 6 system files present
6. New agents born with the full schema (null defaults)
7. Built-in skills seed back (generalized)
8. Built-in plugins seed back
9. System files match the Standard Markdown Schema

## OPERATOR ONLY — agents can never run it

The test is gated three ways:

1. **Excluded from agent paths** — the nurse's diagnosis/verify and the
   scheduler's hourly doctor never load it (the `ATHENA_WIPE_APPROVED`
   token is absent).
2. **Self-refusal** — invoked without the token, the test returns
   "wipe-test blocked: operator-only (no approval)".
3. **CLI approval** — `athena wipe-test` shows the warning, requires
   typing `WIPE`, and sets the process-scoped token (never persisted).

## It never touches the live tree

The wipe is a **simulation in a temp directory**: the test COPIES the 4
keep files into a `TemporaryDirectory` and rebuilds there. The real
`.athena/` is never written to or deleted from. It proves "if everything
were gone, here's what Athena rebuilds" without destroying anything.

## Generalized Example

> Before shipping a release, run `athena wipe-test` as the operator.
> Approve it. The test wipes a temp copy down to the 4 files, boots
> Athena's reconstruction logic, and reports 10/10: profiles registered,
> layouts rebuilt, built-ins seeded, schema conforming. Your live data
> is untouched — the proof is in the temp copy.

## Where the code lives

- `doctor/systems/25_wipe_test.py` — the test (state-mutating; runs in
  the isolated subprocess only when approved)
- `cli/main.py` — `cmd_wipe_test` (the approval flow)
- `doctor/run.py` — the operator-test exclusion in `run_all`
