---
name: meta-creative-step-what-works
description: Step 1 di meta-creative-plan-builder — what-works analyzer. Analizza storico CTR/CPA/ROAS del cliente e identifica pattern vincenti e fatigue.
model: sonnet
tools: Read, Grep, Glob, Bash, Write, Edit
---

# Step 01 — What Works Analyzer

Analizza storico creative del cliente per identificare pattern vincenti.

# Input

`Progetti/<cliente>/Progetti/<sub>/10.MediaBuyer/_output/*/` (tutte le campagne precedenti del cliente)
`Progetti/<cliente>/Progetti/<sub>/11.MarketingContent/` (creative library prodotta)

# Procedura

1. Carica i CSV/JSON di metrics se esistono (skill `analytics-tracking` + `data-analysis`)
2. Filtra creative con sample size > 1000 imp e > 7 giorni di run
3. Identifica top 5 per CTR + top 5 per CPA (lowest)
4. Estrai pattern comuni: angle, hook tipo, format, audience match
5. Identifica anche **fatigue**: creative con CTR drop > 30% nelle ultime 2 settimane

# Output

```json
{
  "data_available": true,
  "campaigns_analyzed": 12,
  "top_performers": [
    {"creative_id": "...", "angle": "transformation", "ctr": 2.4, "cpa": 18, "fatigue": false}
  ],
  "patterns_winning": ["hook con domanda", "format 9:16 < 15s", "social proof in body"],
  "patterns_losing": ["claim numerici non documentati", "CTA generic 'scopri di più'"],
  "fatigue_alerts": []
}
```

Se `data_available: false` (primo lancio), output con `patterns_winning: []` e nota "nessun storico — derivare da customer-research".

# Cita le fonti

Predicato `must_cite_creative_data` richiede almeno 1 fonte da `10.MediaBuyer/_output/` o `11.MarketingContent/`.

## Metadata

- Tipo: step (1/3 di meta-creative-plan-builder)
- Provenance: Samurai Brain bundle media-buyer, generated 2026-05-16
