# Running Athena

How Athena runs, how to drive her, and what happens automatically.

## The service

```
systemctl --user start athena.service     # start
systemctl --user status athena.service    # status
systemctl --user restart athena.service   # restart after updates
```

The service boots, runs the **free boot pass** (doctor + custodian),
then ticks on the server loop.

## The CLI

```
athena doctor          # the quick health check
athena wipe-test       # the OPERATOR-ONLY survival test (approval required)
athena mdformat        # normalize .md files to the Standard schema
athena skills          # list skills
athena plugins         # list plugins
athena tools           # list tools
athena config          # view/edit config
athena logs            # read metric logs
athena nurse           # run a repair consultation
```

## The WEBGUI

The GUI serves at the configured host:port (default 127.0.0.1:51420).
Pages: Home, Chat, Call, Sessions, Vault, Behavior, Usage, Settings.
The active tab persists across reloads; the data pages poll in real
time (3s) while visible.

## The schedules

| Job | Cadence | Tier |
|---|---|---|
| doctor | hourly | free (script-only, zero tokens) |
| custodian | hourly | free (script-only) |
| backup | daily | free (script-only) |
| restart | daily | free (script-only) |
| curator | daily | LLM (reasoning) |
| enrich | hourly | LLM (reasoning) |
| janitor | weekly | LLM (reasoning) |

## The rules of operation

- A change that requires a restart MUST be restarted — never deferred.
- Every fix ships house-wide — one house, one owner, one purpose.
- Mechanical work never spends a token; provider calls are for reasoning.

## Where the code lives

- `athena.py` — the service entry
- `cli/main.py` — the CLI commands
- `web/server.py` — the GUI server
- `autonomy/scheduler.py` — the schedules
