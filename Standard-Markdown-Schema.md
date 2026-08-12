# Standard Markdown Schema

The Athena .md contract — two schemas, one formatter.

## The Standard Markdown Schema

Every system .md file (except MEMORY.md) follows the **4-delimiter
sandwich**:

```
---
HEADER          ← YAML / variables / comments / instructions
---
                ← empty line (required)
BODY            ← the content, NO delimiters inside
                ← empty line (required)
---
FOOTER          ← YAML / variables / comments / instructions
---
```

**The hard rule: exactly 4 `---` delimiters per file.** 2 wrap the
Header, 2 wrap the Footer. The body is OPAQUE — the formatter never
parses or restructures it. It only ensures the sandwich.

## The List Markdown Schema

MEMORY.md only — a pure list of entries. `---` delimiters are content
separators (each entry is a block). It is exempt from the Standard
sandwich and never reformatted.

## What the formatter does

`core/md_format.py` normalizes any .md to the sandwich:
1. If the file is already the sandwich (4 delims, opener on line 1,
   closer on the last line), it preserves the existing header/footer.
2. Otherwise it strips the old framing (the legacy per-section `---`
   style) and rebuilds: header on top, body in the middle, footer on
   the bottom.
3. Idempotent — formatting a clean file changes nothing.

## Why this design

An AI is literal. When told to "edit this file," it does the minimal
edit — it does NOT match a schema unless the schema is enforced. The
formatter IS the enforcement: whatever an AI or human writes, the
sandwich is guaranteed. The body stays whatever it was; only the frame
is controlled.

## The doctor enforces it

The doctor's frontmatter check asserts every system .md has exactly 4
delimiters (opener on line 1). MEMORY.md is exempt. The nurse's repair
path (`fix()`) reformats any drift back to the sandwich.

## Generalized Example

> You write a note file however you like — with headings, code fences,
> anything. Run `athena mdformat` and the file is wrapped in the
> sandwich: your content is the body, untouched, with a clean Header
> and Footer frame. Four delimiters, always.

## Where the code lives

- `core/md_format.py` — `format_md` / `format_file` / `format_tree`
- `doctor/context/20_context.py` — the frontmatter check + `fix()`
