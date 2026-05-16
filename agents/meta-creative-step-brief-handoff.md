---
name: meta-creative-step-brief-handoff
description: Step 3 di meta-creative-plan-builder — genera 1 handoff a creative-brief-writer per ogni creative concept con requires_creative_production.
model: sonnet
tools: Read, Grep, Glob, Bash, Write, Edit
---

# Step 03 — Brief Handoff

Per ogni creative concept in `creative-plan-draft.json` (step 02), genera 1 handoff a `creative-brief-writer`.

# Output

`_cantiere/handoffs/<YYYY-MM-DD>_<client>-brief-<concept_id>.md`

Frontmatter:
```yaml
---
handoff_id: 2026-05-16_warriorstribe-brief-C01
from_agent: meta-creative-plan-builder
to_agent: creative-brief-writer
context_files:
  - <creative-plan-draft.json>
  - <strategy.json>
  - <audience-spec.json>
  - Progetti/<cliente>/01.Brand/voice-guidelines.md
validation_passed: true
requires_creative_production: true
---
```

# Output finale del meta-creative-plan-builder

`creative-plan.json` (consolidato di step 01+02) + N handoff (uno per concept) verso `creative-brief-writer`.

Predicato `must_handoff_when_creative_needed` PASS se ogni concept ha il suo handoff_id.

## Metadata

- Tipo: step (3/3 di meta-creative-plan-builder)
- Provenance: Samurai Brain bundle media-buyer, generated 2026-05-16
