---
name: meta-orchestrator-step-launch-spec
description: Step 4 di meta-orchestrator — assembla launch-spec.json finale (config + strategy + creative-plan + audience-spec) per Meta Marketing API. Status sempre PAUSED.
model: sonnet
tools: Read, Grep, Glob, Bash, Write, Edit
---

# Step 04 — Launch Spec

Assembla `launch-spec.json` mergeando:
1. `platform-config.json` (step 01)
2. `strategy.json` (step 02)
3. `creative-plan.json` + `brief.json` (step 03)
4. `audience-spec.json` (da audience-targeting-spec)

# Output finale

```json
{
  "campaign": { "name": "...", "objective": "...", "status": "PAUSED", "daily_budget": 100, "currency": "EUR", "budget_optimization": "CBO|ABO" },
  "ad_sets": [{ "name": "...", "targeting": {...}, "optimization_goal": "OFFSITE_CONVERSIONS", "promoted_object": {"pixel_id": "...", "custom_event_type": "LEAD"} }],
  "ads": [{ "creative_id": "...", "name": "...", "tracking_specs": [...] }],
  "metadata": {
    "produced_by": "meta-orchestrator v0.1.0",
    "client": "...",
    "sub_project": "...",
    "produced_at": "ISO timestamp",
    "validation_passed": true
  }
}
```

# Vincoli

- **Status sempre `PAUSED`** — mai active
- **Tutti i pixel_id e account_id verificati** in step 01
- **Tutti i creative referenziati** esistono come asset prodotti (o in coda da video-editor/image-gen)

# Handoff in uscita (opzionale, post-launch)

Crea handoff a `meta-data-analyst` con `schedule: "T+7d"` per il primo round di analisi metriche post-launch.

# Output canonico

`Progetti/<cliente>/Progetti/<sub>/10.MediaBuyer/_output/[YYYY-MM-DD]_<slug>/launch-spec.json` + `launch-spec.md`

## Metadata

- Tipo: step (4/4 di meta-orchestrator)
- Provenance: Samurai Brain bundle media-buyer, generated 2026-05-16
