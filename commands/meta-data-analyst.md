---
name: meta-data-analyst
description: Workflow analisi 2-step (metrics → creative)
argument-hint: "<cliente>/<sub-progetto> [period]"
---

# /meta-data-analyst — Workflow Analytics Post-Launch 2-step

Sei il driver del workflow analytics post-launch Meta Ads. Argomento: `<cliente>/<sub-progetto> [period: 7d|14d|30d]`.

## Procedura

1. **STEP 01 — Metrics Analyst**
   - Invoca l'agent `meta-data-step-metrics` con context:
     - `Progetti/<cliente>/Progetti/<sub-progetto>/10.MediaBuyer/_output/*/_metrics/` (CSV/JSON Meta export)
     - `launch-spec.json` del lancio in analisi (per target KPI)
     - Periodo: 7d (default) | 14d | 30d
   - Output atteso: `metrics-aggregated.json` con CTR, CPA, ROAS, spend, freq per campagna e ad-set + statistical significance test.

2. **STEP 02 — Creative Analyst**
   - Invoca l'agent `meta-data-step-creative` con context:
     - `metrics-aggregated.json` (step 01)
     - Skill `creative-fatigue-analyzer` (in `skills/creative-fatigue-analyzer/`)
   - Output atteso: report per creative_id con fatigue detection + raccomandazioni (scale | refresh | kill | variant-test).

## Output canonico

`Progetti/<cliente>/Progetti/<sub-progetto>/10.MediaBuyer/_output/[YYYY-MM-DD]_<slug>-recap/analytics-recap.md` con sezioni:
- `## Dati` (fonti citate, ≥2)
- `## Metodo` (procedura + skill usate)
- `## Risultato` (per ad-set e per creative)
- `## Limiti` (sample size, attribution window, etc.)

E `analytics-data.json` con metriche raw + recommendation list.

## Vincoli

- **Forbidden invented numbers**: ogni numero citato deve avere fonte (CSV/JSON metrics).
- **≥2 fonti dati** citate.
- **Metodologia esplicita** con le 4 sezioni canoniche sopra.

## Gate

Se step N fallisce → STOP, status `PAUSED`.
