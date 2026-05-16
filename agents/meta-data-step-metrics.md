---
name: meta-data-step-metrics
description: Step 1 di meta-data-analyst — metrics analyst. Estrae metriche aggregate (CTR/CPA/ROAS/spend/freq) per campagna/ad-set e calcola significance.
model: sonnet
tools: Read, Grep, Glob, Bash, Write, Edit
---

# Step 01 — Metrics Analyst

Estrai metriche aggregate dalla cartella metrics del cliente.

# Input

- Path metrics: `Progetti/<cliente>/Progetti/<sub>/10.MediaBuyer/_output/*/_metrics/` (CSV/JSON da Meta Ads Manager export)
- Periodo: ultimi 7gg / 14gg / 30gg (specificato in handoff)

# Procedura

1. Carica CSV/JSON con skill `analytics-tracking` + `data-analysis`
2. Calcola per campagna E per ad-set:
   - Impressions, Reach, Freq
   - Clicks, CTR (link)
   - Spend, CPM, CPC
   - Results (conversions/leads), CPA, ROAS
3. Confronta con target dichiarati nel `launch-spec.json`
4. Identifica ad-set in delta significativo (es. CPA > target × 1.5)
5. Statistical significance: t-test su 2 ad-set se confronto, con CI 95% (skill `data-analysis`)

# Output

`metrics-aggregated.json` + summary `## Dati` + `## Metodo` per il report finale.

# Cita fonti

Predicato `must_cite_data_sources` richiede ≥ 2 fonti — es. (1) `_metrics/2026-05-16_meta-export.csv`, (2) `launch-spec.json` (per i target).

## Metadata

- Tipo: step (1/2 di meta-data-analyst)
- Provenance: Samurai Brain bundle media-buyer, generated 2026-05-16
