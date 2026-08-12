# Athena — Wiki Index

Welcome to the Athena-Agent wiki — the living reference for how Athena
works, mapped 1:1 to her functions with generalized examples.

## Quick Orientation

Athena is a self-hosted, autonomous AI agent. She runs 24/7 as a service,
keeps her own memory and emotion, diagnoses and repairs her own systems,
and can survive being wiped down to 4 files. She is MIT-licensed and built
from scratch on the Hermes architecture as a running oracle.

```
.athena/                    ← the house
├── athena-system/          ← the CODE (her brain — the only keep-file dir)
├── config.yaml             ← the global seed config (system profiles share it)
├── authentication.json     ← the provider catalog/credentials
└── .secret                 ← API keys
```

Those 4 files are the **only** things Athena needs. Everything else —
profiles, memory, skills, tools, sessions, vault — she builds herself.

---

## The Tree

### 0 · Overview
- [Systems](Systems) — every subsystem in one place: purpose + how it functions

### 1 · Architecture
- [Architecture](Architecture) — the two loops (server forever + messaging bounded), the gates, the thinking budget
- [Safety & Scope](Safety-and-Scope) — the sanctum, the bounds rule, approvals

### 2 · Profiles
- [Profiles](Profiles) — system (dot-prefixed) vs named agents, registration, the layout
- [The 6-File Identity](Six-File-Identity) — ASSISTANT/USER/MEMORY/EMOTION per side

### 3 · Memory & Vault
- [Memory & Vault](Memory-Vault) — the two-sided note store (List schema), the SQLite archive, knowledge

### 4 · Emotion
- [Emotion System](Emotion-System) — the Plutchik 8-axis vector, the 24×24 table, EMOTION.md

### 5 · Maintenance
- [Maintenance](Maintenance) — the category: how Athena keeps herself healthy
  - [Doctor](Doctor) — diagnosis (free, read-only)
  - [Nurse](Nurse) — repair (the sanctum key)
  - [Custodian](Custodian) — performance scan (free)
  - [Janitor](Janitor) — hygiene & cleanup

### 6 · The Schema
- [Standard Markdown Schema](Standard-Markdown-Schema) — the 4-delimiter sandwich + the List schema
- [Tools, Skills & Plugins](Tools-Skills-Plugins) — TOOL.md / SKILL.md / plugin.yaml

### 7 · Developer (operator-only)
- [Developer](Developer) — the operator-only side: developer tools + the testing section
  - [Wipe Test](Wipe-Test) — the survival test (operator approval required)
  - [Release Proposals](Release-Proposals) — how changes get proposed (tiers, CEO-only)

### 8 · Operation
- [Running Athena](Running-Athena) — service, CLI, WEBGUI, schedules
- [Backup & Restore](Backup-and-Restore) — full / quick zips
- [Release](Release) — the road to 1.0.0

---

## How to Read This Wiki

Each page follows the same shape: **What it is** → **How it works** →
**Generalized example** → **Where the code lives**. The examples are
intentionally generic — swap in your own context and the pattern holds.
