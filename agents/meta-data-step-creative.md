---
name: meta-data-step-creative
description: Step 2 di meta-data-analyst — creative analyst. Analizza performance per creative + fatigue detection con skill creative-fatigue-analyzer.
model: sonnet
tools: Read, Grep, Glob, Bash, Write, Edit
---

# Step 02 — Creative Analyst

Analizza performance per singolo creative + fatigue detection.

# Input

- `metrics-aggregated.json` (step 01)
- Skill custom: `creative-fatigue-analyzer` in `Agenti/Skills/MediaBuyer/creative-fatigue-analyzer/`

# Procedura

1. Per ogni `creative_id` con impressions > 1000:
   - CTR vs CTR medio campagna (delta %)
   - Freq attuale vs freq cap (es. 3.0)
   - CPA vs CPA medio campagna (delta %)
2. **Fatigue detection** (skill `creative-fatigue-analyzer`):
   - CTR drop > 30% nelle ultime 2 settimane → fatigue
   - Freq > 4 → audience saturata
3. **Hook quality scoring** (qualitativo):
   - Consulta `/nick-theriot` per "questo hook ha qualità da scale o da kill?"
4. **Recommendations**:
   - Scale: CPA < target × 0.8 + no fatigue
   - Refresh: CTR drop > 20% ma audience non saturata
   - Kill: CPA > target × 1.5 + 7+ giorni
   - Variant test: ab_variants disponibili in launch-spec

# Output

```markdown
## Risultato

Per ad-set:
- LAL-1pct-IT: CTR 2.1%, CPA 18€ (target 20€), freq 2.4 → **SCALE +20%**
- Interest-fitness: CTR 0.8% (drop -45%), freq 3.8 → **REFRESH creative**

Per creative:
- C01-transformation-A: CTR 2.4%, fatigue=false → keep
- C02-authority-B: CTR drop -38% → fatigue, refresh

## Limiti

- Sample size limitato per Interest-fitness (3 giorni run)
- Conversion lag fino a 7 giorni (Meta attribution window)
```

# Output canonico

Tutto va in `Progetti/<cliente>/Progetti/<sub>/10.MediaBuyer/_output/[YYYY-MM-DD]_<slug>-recap/analytics-recap.md` con sezioni canoniche.

## Metadata

- Tipo: step (2/2 di meta-data-analyst)
- Provenance: Samurai Brain bundle media-buyer, generated 2026-05-16
