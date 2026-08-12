# Developer

The operator-only side of Athena — the developer tools and tests that
the agents can never use. These are for the person building and
maintaining Athena, not for the house itself.

## What's here

| Topic | Page | Operator-only? |
|---|---|---|
| Survival testing | [Wipe Test](Wipe-Test) | ✅ only the operator approves it |
| Release proposals | [Release Proposals](Release-Proposals) | ✅ only the CEO decides |

## The rule

Everything under Developer is for the **operator**. The agents (Athena,
the nurse, the janitor) are explicitly barred from these tools — they
are development/survival instruments, not house functions.

## The testing section

The [Wipe Test](Wipe-Test) is the primary developer test: it proves
Athena can be wiped down to the 4 keep files and spring back fully
operational. It requires operator approval (`WIPE`) and never touches
the live tree — the wipe is simulated in a temp directory.

More tests and developer tools belong in this section as they are
built — each operator-only, each approval-gated where it touches
anything destructive.

## Generalized example

> You're about to ship a release. As the operator, you run the wipe
> test (approve it, it simulates the wipe in /tmp, reports 11/11), and
> you review any release proposals drafted by the agents. None of this
> is available to the agents themselves — it's your side of the house.

## Where the code lives

- `cli/main.py` — `athena wipe-test`, `athena release-propose`
- `doctor/systems/25_wipe_test.py` — the wipe test itself
- `templates/release-proposal.md` — the proposal template
