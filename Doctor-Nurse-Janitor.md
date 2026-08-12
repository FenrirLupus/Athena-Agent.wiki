# Doctor, Nurse & Janitor

> **Moved.** The house agents now live under [Maintenance](Maintenance)
> as individual pages:
>
> - [Doctor](Doctor) — diagnosis (free, read-only)
> - [Nurse](Nurse) — repair (the sanctum key)
> - [Custodian](Custodian) — performance scan (free)
> - [Janitor](Janitor) — hygiene & cleanup

## The division in one line

```
doctor diagnoses  →  nurse repairs  →  doctor verifies  →  custodian scans  →  janitor cleans
```

- The **doctor** never mutates — it checks from outside.
- The **nurse** only repairs what the doctor diagnosed — in her sanctum
  scope (athena-system/), nothing else.
- The **custodian** scans for performance issues — free, script-only.
- The **janitor** applies hygiene from the custodian's findings and
  reports dead-code candidates for the doctor/nurse to decide.

See [Maintenance](Maintenance) for the full category.
