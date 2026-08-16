# Tools, Skills & Plugins

Athena's capability model — three kinds of extension, each with its own
structure and purpose.

## Tools — hands-off buttons (have CODE)

A tool is a dumb operation: a name, a schema, a function. Judgment about
WHEN to use it lives in the skill / the loop — never in the tool itself.

```
tools/<name>/
├── TOOL.md          ← the tool's INDEX (instructions + expectations)
├── references/      ← the tool's library of knowledge (examples, spec)
└── scripts/         ← the CODE — one tool per script
```

A folder can **bundle** related tools: `calendar/scripts/calendar.py` +
`calendar_add.py` — one folder, multiple tools, one TOOL.md index.

**The built-in generalized tools** live inside `athena-system/tools/`
(clock, calendar, schedule) — they survive wipes and register at boot.

## Skills — the brain (NO code)

A skill is the agent's knowledge of WHEN and HOW to use a tool.

```
skills/<name>/
├── SKILL.md          ← the skill body (frontmatter + instructions)
└── references/       ← the skill's library (examples, deeper spec)
```

Skills have NO code — their depth is the references. The doctor, nurse,
clock, calendar, schedule skills are built-in.

## Plugins — the COMMUNITY modding layer

A plugin is a self-registering package:

```
plugins/<name>/
├── plugin.yaml       ← the manifest (name, tools, skills)
├── references/       ← the plugin's knowledge library
├── scripts/          ← shared helper code
├── tools/            ← bundled tools (each <name>/tool.py with register())
└── skills/           ← bundled skills
```

The plugin registers ITSELF: its tools into the tool registry, its
skills into the skill index.

**PLUGINS ARE NOT NATIVE (the CEO's 08-12 directive).** Athena ships
with NO bundled plugins — the shared plugins home is EMPTY by default.
Plugins are the **community modding layer**: a way to modify Athena
natively through community-based modding. The community installs their
own; Athena does not ship any. The doctor enforces this — an empty
plugins home is the correct default state.

## How they relate

```
Plugin ──► bundles ──► Tools (code) + Skills (judgment) + references
Tool   ──► executes ──► a hands-off operation
Skill  ──► decides  ──► when/how to use the tool
Workflow ─► guides  ──► the whole call (the 10 callable lanes)
```

## The 08-15 workflow callables

The 10 built-in workflows are **first-class callables** — advertised in
the same function schema as tools and skills. The model invokes
`workflow:<name>` to load a lane's full contract (frontmatter + doctrine
+ requirements) and apply it as its working guide. This closes the gap
where a workflow lane was prompt-only and the model guessed
`skill:programmer` (a workflow) and failed. Now: `workflow:conversation`,
`workflow:roleplay`, `workflow:programmer`, … all dispatch like skills.

**The creation rule:** if none of the built-ins match what the operator
asks, she OFFERS to create a custom workflow. When the operator asks to
create a workflow/skill/tool directly, she HONORS it (only pushing back
when it already exists).


Tools + skills are NATIVE (Athena ships her own). Plugins are the
community extension layer — installed by the operator, never bundled.

## The agent's view

The prompt's index shows the available tools (with their TOOL.md
descriptions) and skills (name + description). The agent understands
each tool is hands-off — the code handles the call — no chasing via
terminal.

## Where the code lives

- `filesystem/tools.py` — the tool registry (`register`, `Tool`)
- `intelligence/skills.py` — the skill loader + index
- `intelligence/plugins.py` — plugin discovery + self-registration
- `core/builtin_tools.py` — the built-in tools loader
