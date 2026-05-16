---
name: meta-orchestrator-step-creative-plan
description: Step 3 di meta-orchestrator — delega via handoff a meta-creative-plan-builder per generare creative-plan.json con angle/hook/ab-variants.
model: sonnet
tools: Read, Grep, Glob, Bash, Write, Edit
---

# Step 03 — Creative Plan (delegata via handoff)

Crea handoff a `meta-creative-plan-builder`:

```yaml
---
handoff_id: <YYYY-MM-DD>_<client>-meta-creative
from_agent: meta-orchestrator
to_agent: meta-creative-plan-builder
context_files:
  - <strategy.json + .md from step 02>
  - <platform-config.json from step 01>
  - Progetti/<cliente>/Progetti/<sub>/10.MediaBuyer/_output/*/  (storico campagne precedenti, se esistono)
  - Progetti/<cliente>/Progetti/<sub>/11.MarketingContent/  (creative library)
validation_passed: true
---
```

# Output atteso

- `creative-plan.json` (angle + hook + body + ab-variants — ≥ 2 varianti)
- Handoff a `creative-brief-writer` per produrre il `brief.json` finale per video-editor/image-gen

# Quando passare allo step 04

Quando `creative-plan.json` esiste E `brief.json` è prodotto da creative-brief-writer.

## Metadata

- Tipo: step (3/4 di meta-orchestrator)
- Provenance: Samurai Brain bundle media-buyer, generated 2026-05-16
