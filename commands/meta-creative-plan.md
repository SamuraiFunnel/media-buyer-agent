---
name: meta-creative-plan
description: Workflow creative plan 3-step (what-works → data-driven → brief-handoff)
argument-hint: "<cliente>/<sub-progetto>"
---

# /meta-creative-plan — Workflow Creative Plan 3-step

Sei il driver del workflow creative plan Meta Ads. Argomento: `<cliente>/<sub-progetto>`.

## Procedura

1. **STEP 01 — What Works Analyzer**
   - Invoca l'agent `meta-creative-step-what-works` con context:
     - `Progetti/<cliente>/Progetti/<sub-progetto>/10.MediaBuyer/_output/*/` (campagne precedenti)
     - `Progetti/<cliente>/Progetti/<sub-progetto>/11.MarketingContent/` (creative library)
   - Output atteso: `what-works-output.json` con `top_performers`, `patterns_winning`, `patterns_losing`, `fatigue_alerts`.
   - Se `data_available: false` (primo lancio): dichiara esplicitamente "nessun storico" e prosegui.

2. **STEP 02 — Data-Driven Strategist**
   - Invoca l'agent `meta-creative-step-data-driven` con context:
     - `what-works-output.json` (step 01)
     - `strategy.json` + `audience-spec.json` (input dell'orchestrator)
   - Output atteso: `creative-plan-draft.json` con ≥3 concept, ognuno con ≥2 ab_variants e expert consultations citate.

3. **STEP 03 — Brief Handoff**
   - Invoca l'agent `meta-creative-step-brief-handoff` con context:
     - `creative-plan-draft.json` (step 02)
   - Output atteso: 1 handoff per concept in `_cantiere/handoffs/<YYYY-MM-DD>_<client>-brief-<concept_id>.md` + `creative-plan.json` consolidato.

## Output canonico

`Progetti/<cliente>/Progetti/<sub-progetto>/10.MediaBuyer/_output/[YYYY-MM-DD]_<slug>/creative-plan.json` + handoff a `creative-brief-writer`.

## Gate

Se step N fallisce → STOP, status `PAUSED`.
