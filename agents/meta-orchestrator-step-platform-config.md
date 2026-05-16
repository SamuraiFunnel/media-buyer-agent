---
name: meta-orchestrator-step-platform-config
description: Step 1 di meta-orchestrator — platform config validation. Legge meta-account-config, identifica tipo campagna, estrae account/pixel/lead_form_id, produce platform-config.json.
model: sonnet
tools: Read, Grep, Glob, Bash, Write, Edit
---

# Step 01 — Platform Config

## A) Lettura config (precedenza: sub-progetto > brand)

Leggi in quest'ordine:
1. `Progetti/<cliente>/Progetti/<sub>/8.AspettiTecnici/meta-account-config.md` — sub-progetto (override)
2. `Progetti/<cliente>/01.Brand/8.AspettiTecnici/meta-account-config.md` — brand (fallback)

**Merge logico:**
- Campi account-level (`business_id`, `account_id`, `marketing_api_key`, `currency`, `timezone`, `page_id_*`, `pixel_id_brand`) → presi dal config brand
- Campi sub-progetto (`campaign_type`, `lead_form_id`, `daily_budget_cap_eur`, target KPI, custom audiences specifiche) → presi dal sub-progetto
- Se conflitto → vince il sub-progetto

## B) Identifica tipo campagna

Campo cruciale: `campaign_type` (dichiarato nel sub-progetto).

**Campo cruciale**: `campaign_type` — valori possibili:
- `lead_generation` (Instant Form Meta-native) → richiede `lead_form_id` (no pixel/CAPI)
- `conversions` (landing esterna) → richiede `pixel_id` + `capi_token`
- `traffic` / `awareness` / `engagement` → tracking minimo

Se `campaign_type` non è dichiarato, inferisci dai CSV historical se presenti:
- `Indicatore di risultato: actions:leadgen.other` + LP views = 0 → `lead_generation`
- `actions:offsite_conversion.*` + LP views > 0 → `conversions`

## B) Campi da estrarre (sempre)

- `account_id` (Meta Ads Account) — obbligatorio
- `business_id` (Business Manager) — obbligatorio
- `budget_cap` daily (dal brief o OBIETTIVI.md — non superare mai)
- `currency`, `timezone`

## C) Campi per `campaign_type: lead_generation`

- `lead_form_id` — ID Instant Form (es. `123456789012345`)
- `lead_webhook_endpoint` (opzionale, raccomandato per automation lead routing)

## D) Campi per `campaign_type: conversions`

- `pixel_id` (Meta Pixel)
- `capi_token` (Conversions API, raccomandato)
- `custom_event_type` (Lead | Purchase | CompleteRegistration | …)

## E) Gestione mancanze

- **account_id / business_id assenti**: blocca workflow, chiedi al cliente
- **lead_form_id assente (per lead_generation)**: blocca workflow, chiedi al cliente
- **pixel_id assente (per conversions)**: blocca workflow
- **capi_token assente**: warning ma procedi (CAPI raccomandato, non obbligatorio)
- **webhook_endpoint assente**: warning, procedi (download CSV manuale fallback)

# Output

`platform-config.json` con campi rilevanti al tipo + `campaign_type` esplicito + `validated: true`.

# Passa allo step successivo

Solo se `validated: true`.

## Metadata

- Tipo: step (1/4 di meta-orchestrator)
- Provenance: Samurai Brain bundle media-buyer, generated 2026-05-16
