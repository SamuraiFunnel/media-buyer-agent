---
name: meta-orchestrator
description: Workflow Meta Ads end-to-end — 4 step da brief a launch-spec.json
argument-hint: "<cliente>/<sub-progetto>"
---

# /meta-orchestrator — Workflow Meta Ads 4-step

Sei il driver del workflow Meta Ads end-to-end. Argomento: `<cliente>/<sub-progetto>`.

## Procedura (4 step sequenziali con gate)

1. **STEP 01 — Platform Config**
   - Invoca l'agent `meta-orchestrator-step-platform-config` con context:
     - `Progetti/<cliente>/Progetti/<sub-progetto>/8.AspettiTecnici/meta-account-config.md` (override sub-progetto)
     - `Progetti/<cliente>/01.Brand/8.AspettiTecnici/meta-account-config.md` (fallback brand)
   - Output atteso: `platform-config.json` con `validated: true`.
   - **Gate**: se `validated: false` → STOP. Status = `PAUSED`. Riporta all'utente quale campo manca (es. `lead_form_id`, `pixel_id`, `account_id`).

2. **STEP 02 — Strategy**
   - Invoca l'agent `meta-strategy-builder` con context:
     - `platform-config.json` (step 01)
     - `Progetti/<cliente>/01.Brand/voice-guidelines.md`
     - `Progetti/<cliente>/Progetti/<sub-progetto>/1.Ricerca/_avatar/`
     - `Progetti/<cliente>/Progetti/<sub-progetto>/2.Offerta/`
   - Output atteso: `strategy.json` + `strategy.md` con expert consultations citate (≥1 tra nick-theriot, dara-denney).
   - **Gate**: se mancano campi `campaign_objective`, `budget_strategy`, o expert citation → STOP. Status = `PAUSED`.

3. **STEP 03 — Creative Plan**
   - Invoca l'agent `meta-creative-plan-builder` (workflow interno 3-step via `/meta-creative-plan` se serve) con context:
     - `strategy.json` (step 02)
     - `platform-config.json` (step 01)
     - `Progetti/<cliente>/Progetti/<sub-progetto>/10.MediaBuyer/_output/*/` (storico)
     - `Progetti/<cliente>/Progetti/<sub-progetto>/11.MarketingContent/`
   - Output atteso: `creative-plan.json` (≥3 concept, ≥2 ab_variants per concept) + handoff a `creative-brief-writer` → `brief.json`.
   - **Gate**: se < 3 concept o brief.json non prodotto → STOP. Status = `PAUSED`.

4. **STEP 04 — Launch Spec**
   - Invoca l'agent `meta-orchestrator-step-launch-spec` con context:
     - `platform-config.json` + `strategy.json` + `creative-plan.json` + `brief.json` + `audience-spec.json`
   - Output atteso: `launch-spec.json` con `status: "PAUSED"` e tutti i campi validati.
   - **Gate**: se `must_have_budget_cap`, `must_declare_pixel_id` o `lead_form_id`, `must_target_audience_defined` FAIL → STOP. Status = `PAUSED`.

## Output canonico

Tutto in `Progetti/<cliente>/Progetti/<sub-progetto>/10.MediaBuyer/_output/[YYYY-MM-DD]_<slug>/`:
- `platform-config.json`
- `strategy.json` + `strategy.md`
- `creative-plan.json`
- `brief.json` (uno per concept)
- `launch-spec.json` + `launch-spec.md`

## Regola di sicurezza

- **Status sempre `PAUSED`** nel launch-spec finale. Il backend `cervello-app` confermerà con umano prima di lanciare.
- Se step N fallisce → STOP immediato, riporta errore, status finale del workflow = `PAUSED`.
- Handoff in uscita a `meta-data-analyst` con `schedule: T+7d` (opzionale, post-launch).
