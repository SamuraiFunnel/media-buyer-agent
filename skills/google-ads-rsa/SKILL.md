---
name: google-ads-rsa
description: Genera e valida Responsive Search Ads (RSA) per Google Ads. Enforcement char-limit (15 headlines × 30 char + 4 description × 90 char), Ad Strength target Good+, distribuzione semantica per categoria (benefit/keyword/social-proof/urgency).
metadata:
  version: 1.0.0
  category: MediaBuyer
  custom_samurai: true
---

# Google Ads RSA Skill

Skill custom Samurai per produzione e validazione Responsive Search Ads (RSA).

## Quando usarla

- `google-strategy-builder` quando `campaign_type=search`
- `google-creative-plan-builder/steps/02-data-driven-strategist/` per generare gli RSA finali

## Vincoli char-limit Google Ads (CRITICI)

| Asset | Min count | Max count | Max char |
|---|---|---|---|
| Headline | 3 | 15 | 30 |
| Description | 2 | 4 | 90 |
| Path 1 (URL) | 0 | 1 | 15 |
| Path 2 (URL) | 0 | 1 | 15 |

**Validation**: ogni headline > 30 char o description > 90 char → SCARTARE.

## Distribuzione semantica raccomandata per 15 headlines

| Categoria | Count | Esempio |
|---|---|---|
| Benefit-driven | 5 | "Spedizione gratuita oggi" |
| Keyword-anchored | 5 | "Abbigliamento etico online" (contiene keyword target) |
| Social proof | 3 | "Scelto da 12.000+ clienti" |
| Urgency | 2 | "Solo per 24 ore" |

Per 4 description: 2 benefit-expanded, 1 features-focused, 1 CTA-driven.

## Ad Strength targets

- **Minimo accettabile**: `Good` (yellow)
- **Ideale**: `Excellent` (green)
- **MAI**: `Poor` (red) o `Average` (orange) — riscrivere

Google calcola Ad Strength su:
1. Numero di headline/description forniti (più meglio)
2. Diversità testuale (no ripetizioni keyword-stuffing)
3. Inclusione keyword
4. Pinning (avoid se possibile — limita rotation)

## Pinning rules

Pinare un asset = forzarlo in posizione fissa. **Usare solo se necessario** (es. branding compliance):
- Headline 1 (posizione 1): solo se obbligato dal cliente per brand
- Description 1: solo per disclaimer legali

## Output schema

```json
{
  "rsa_id": "rsa-001",
  "ad_group": "high-intent-it",
  "headlines": [
    {"text": "Spedizione gratuita oggi", "char": 24, "category": "benefit", "pinned": null}
  ],
  "descriptions": [
    {"text": "Scopri la collezione sostenibile. Reso gratuito.", "char": 49, "category": "benefit"}
  ],
  "path_1": "collezione",
  "path_2": "sostenibile",
  "final_url": "https://example.com/collezione-sostenibile",
  "ad_strength_predicted": "Good"
}
```

## Validazione tramite validator alveare

```yaml
# In agent.yaml/validation_logic dell'agente che genera RSA:
- must_have_field("output.headlines", type="list", min_length=3)
- must_match_schema("output", schema="Agenti/Skills/MediaBuyer/google-ads-rsa/rsa-schema.json")
```

## Cosa NON fare

- ❌ Stuffing della stessa keyword in tutte le 15 headlines (Ad Strength penalizza)
- ❌ Headlines tutte simili (es. "Sconto 10%", "Sconto del 10%", "10% di sconto") — diversità richiesta
- ❌ Description senza CTA chiaro
- ❌ Pinning aggressivo (limita le combinazioni)

## Riferimenti

- Google Ads API: https://developers.google.com/google-ads/api
- RSA best practices Google: ricerca interna in `paid-ads` stock skill
- Ad Strength algorithm: Google official guidance (non-public exact rules)
