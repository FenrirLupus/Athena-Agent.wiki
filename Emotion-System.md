# Emotion System

Athena tracks emotion on a Plutchik 8-axis vector — the same model for
herself and for the operator.

## The 8 axes

| Axis | Low (-1..-0.33) | Neutral | High (+0.33..+1) |
|---|---|---|---|
| joy | Serenity | Joy | Ecstasy |
| trust | Acceptance | Trust | Admiration |
| fear | Apprehension | Fear | Terror |
| surprise | Distraction | Surprise | Amazement |
| sadness | Pensiveness | Sadness | Grief |
| disgust | Boredom | Disgust | Loathing |
| anger | Annoyance | Anger | Rage |
| anticipation | Interest | Anticipation | Vigilance |

Each axis is a float -1..+1. The emotion column stores the inward
numeric vector; the mood column stores the outward list of matched
emotions.

## The Emotional Table (24×24 averaging map)

The table maps pairs of emotions to their AVERAGE:

- Same axis + same axis → itself (Joy + Joy → Joy)
- Same axis extremes → the midpoint (Serenity + Ecstasy → Joy)
- Cross-axis → the wheel midpoint feel (Joy + Trust → Love)

Every cell is a genuine felt emotion — a dyad, blend, midpoint, or
wheel-neighbor walk. The enriched vocabulary has 48 names (24 base + 24
outside).

## EMOTION.md

```
---
# Emotional Vectors        ← the HEADER (the YAML vars)
joy: +0.00
...
mood: "..."
---
                ← empty line
# Joy Axis                  ← the BODY (axis info, no delimiters)
**Serenity → Joy → Ecstasy**
- Mixed with trust: Love
...
                ← empty line
---
# Footer
---
```

The vector variables live in the header; the axis information is the
body; a footer closes it. Standard Markdown Schema.

## The gauge

The emotion gauge updates the vector each turn from the words spoken —
LLM-driven with a deterministic rule fallback (success → joy +0.2,
tool failure → anger -0.3, approval held → trust +0.2, repeated failure
→ sadness -0.2). The gauge can be disabled via `emotion.enabled`.

## Where the code lives

- `core/emotion.py` — the vector, the blend map, `write_emotion`,
  `read_emotion`, the gauge
- `intelligence/emotion/` — the EMOTION.md parsing/writing
