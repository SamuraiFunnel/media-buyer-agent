---
name: creative-fatigue-analyzer
description: Heuristic-based detection di creative fatigue su campagne Meta/Google Ads. Identifica creative con CTR drop > 30% e/o frequency > soglia cap. Output strutturato con recommendation (keep/refresh/kill).
metadata:
  version: 1.0.0
  category: MediaBuyer
  custom_samurai: true
---

# Creative Fatigue Analyzer

Skill custom Samurai per identificare fatigue su ad creative.

## Quando usarla

Step `02-creative-analyst` di `meta-data-analyst`, o on-demand quando un cliente chiede "perché le mie ads non funzionano più?".

## Input

CSV o JSON con metrics per `creative_id` su finestra temporale ≥ 14 giorni:
- `creative_id`
- `date` (timeseries giornaliero o aggregato)
- `impressions`
- `clicks`
- `ctr` (link CTR)
- `frequency`

## Procedura euristica

1. **CTR drop detection**:
   - Confronta CTR ultimi 7gg vs CTR precedenti 7gg
   - Se drop > 30% → **fatigue: high**
   - Se drop 15-30% → **fatigue: medium**
   - Se drop < 15% o positivo → **fatigue: low**

2. **Frequency cap**:
   - Freq > 4 → audience saturated
   - Freq 3-4 → warning
   - Freq < 3 → ok

3. **Sample size guard**:
   - Solo creative con impressions > 1000 considerati validi
   - Sotto soglia → `fatigue: insufficient_data`

4. **Recommendation**:
   - `fatigue: low` + freq ok → **keep**
   - `fatigue: medium` + freq warning → **refresh (refresh hook, mantieni angle)**
   - `fatigue: high` OR freq saturated → **kill or rotate**

## Output

```json
{
  "creative_id": "C01-transformation-A",
  "fatigue_level": "medium",
  "ctr_drop_pct": -22,
  "frequency_current": 3.2,
  "recommendation": "refresh",
  "evidence": {
    "ctr_7d_prev": 2.4,
    "ctr_7d_curr": 1.87,
    "freq_cap_threshold": 4.0
  }
}
```

## Eseguibile

`fatigue_analyzer.py` (da scrivere quando il primo cliente avrà dati reali):

```bash
python3 fatigue_analyzer.py --metrics-csv /path/to/metrics.csv --output /path/to/fatigue-report.json
```

## Limitazioni note

- Heuristic, non statistical significance test (per quello vedi skill stock `data-analysis` + `ab-test-setup`)
- Non considera seasonality (es. weekend drops fisiologici)
- Sample size minimo 1000 impressions — sotto è rumoroso
