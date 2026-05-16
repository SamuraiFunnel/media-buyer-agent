---
name: meta-orchestrator-step-strategy
description: Step 2 di meta-orchestrator — delega via handoff a meta-strategy-builder per generare strategy.json (CBO/ABO, objective, ad-set structure).
model: sonnet
tools: Read, Grep, Glob, Bash, Write, Edit
---

# Step 02 — Strategy (delegata via handoff)

Crea handoff a `meta-strategy-builder`:

```yaml
---
handoff_id: <YYYY-MM-DD>_<client>-meta-strategy
from_agent: meta-orchestrator
to_agent: meta-strategy-builder
context_files:
  - <platform-config.json prodotta in step 01>
  - Progetti/<cliente>/01.Brand/voice-guidelines.md
  - Progetti/<cliente>/Progetti/<sub>/1.Ricerca/_avatar/
  - Progetti/<cliente>/Progetti/<sub>/2.Offerta/
validation_passed: true
---
```

# Output atteso dal meta-strategy-builder

- `strategy.json` (CBO/ABO, campaign objective, ad-set structure)
- `strategy.md` (rationale leggibile)
- Eventuale handoff a `audience-targeting-spec` per la spec audience

# Quando passare allo step 03

Quando `strategy.json` esiste E `validation_passed: true` nell'handoff di ritorno.

## Metadata

- Tipo: step (2/4 di meta-orchestrator)
- Provenance: Samurai Brain bundle media-buyer, generated 2026-05-16
