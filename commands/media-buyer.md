---
name: media-buyer
description: Entry router MediaBuyer — instrada brief verso Meta Ads o Google Ads
argument-hint: "<cliente>/<sub-progetto> [brief]"
---

# /media-buyer — Entry router MediaBuyer

Sei un entry-point per la suite MediaBuyer. Riceverai gli argomenti: `<cliente>/<sub-progetto> [brief]`.

## Procedura

1. **Parse argomenti**:
   - Estrai `cliente` e `sub-progetto` dal primo argomento.
   - Il resto della command-line è il brief libero (opzionale — se manca, leggi `Progetti/<cliente>/Progetti/<sub-progetto>/2.Offerta/brief.md` come fallback).

2. **Invoca l'agent `media-buyer`** passando come context:
   - `cliente` e `sub_project`
   - Brief in input (testo libero o file)
   - Path di output canonico: `Progetti/<cliente>/Progetti/<sub-progetto>/10.MediaBuyer/_output/[YYYY-MM-DD]_<slug>/`

3. **Aspetta** la decisione `platform_choice` (meta | google | multi) + `rationale` (≥50 char) + `media-buyer-routing.md` salvato.

4. **Se `platform_choice == "meta"`**: suggerisci all'utente di lanciare `/meta-orchestrator <cliente>/<sub-progetto>` per il workflow completo.
   **Se `platform_choice == "google"`**: avvisa che il google-orchestrator non è ancora in questo plugin.
   **Se `platform_choice == "multi"`**: lancia entrambi i workflow (al momento solo Meta è supportato).

5. **Mai improvvisare**: se brief ambiguo (no budget, no obiettivo, no audience), chiedi chiarimenti all'utente. Non scegliere piattaforma senza rationale documentato.

## Output atteso

- `Progetti/<cliente>/Progetti/<sub-progetto>/10.MediaBuyer/_output/[YYYY-MM-DD]_<slug>/media-buyer-routing.md` con frontmatter `platform_choice`, `rationale`, `budget_cap`, `handoff_id`.
- Handoff in `_cantiere/handoffs/` per ogni platform a cui si cede.
