# Release Proposals

*Part of the [Developer](Developer) section — the operator-only side of
Athena.*

How changes get proposed — the doctrine that keeps the wiki the
known-good while the local build evolves.

## The rule

The **wiki is the stable doctrine** — the reference for how Athena
operates. Athena, the nurse, and the janitor consult it when issues
arise.

When a local optimization would **diverge** from the wiki (a modified
version of the stable build), the change is NOT silently applied. It is
**proposed as a document** with a release tier, and only the CEO
decides.

## The tiers

| Tier | Meaning |
|---|---|
| **Stable** | Ready to upload as-is. ONLY the CEO can approve this tier. |
| **Beta** | Feature-complete, works end-to-end, needs operator review. |
| **Alpha** | Experimental — for testing only. |

## How to propose

```
athena release-propose <title> [--tier stable|beta|alpha]
```

The command drafts a proposal document to
`operations/release-proposals/`:

```
---
title: Release Proposal — <title>
tier: Beta
status: PROPOSED
date: ...
proposed_by: Athena
---

# Release Proposal

## 1. What changed
## 2. Why it diverges from the wiki
## 3. Why it helps, not hinders
## 4. Release tier
## 5. The operator's decision   (APPROVE / REJECT / DEFER)
```

The change is **NOT applied until the CEO approves**. The proposal is
a document for his decision, nothing more.

## Who may release

**Only the CEO.** No agent — Athena, the nurse, or the janitor — may
release or upload a version. Agents propose; the CEO decides.

## The loop

```
wiki (stable doctrine)
   │
   ▼
local optimization (drift detected)
   │
   ▼
release proposal (document + tier)
   │
   ▼
CEO decides: APPROVE → apply · REJECT → keep wiki · DEFER → revisit
```

## Where the code lives

- `cli/main.py` — `cmd_release_propose`
- `templates/release-proposal.md` — the proposal template
- `core/config.py` — `WIKI_URL` (the doctrine reference)
