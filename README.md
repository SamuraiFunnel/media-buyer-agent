# media-buyer-agent

> Suite MediaBuyer Samurai — router cross-platform + Meta Ads end-to-end (orchestrator, strategy, creative plan, data analyst). Multi-agent con handoff.
>
> Generato dal [Samurai Brain](https://github.com/SamuraiFunnel) — sistema operativo di agenti AI per marketing.

## Install

```
/plugin marketplace add SamuraiFunnel/media-buyer-agent
/plugin install media-buyer-agent@media-buyer-marketplace
```

Vedi [INSTALL.md](./INSTALL.md) per setup completo (autenticazione GitHub per repo privato).

## Cosa contiene

### Agents

| Nome | Categoria | Model | Descrizione |
|---|---|---|---|
| `media-buyer` | Router L1 | sonnet | Entry point cross-platform — instrada il brief a meta-ads o google-ads |
| `creative-brief-writer` | Shared | sonnet | Trasforma brief grezzo in `brief.json` strutturato |
| `audience-targeting-spec` | Shared | sonnet | Definisce audience specs (CBO/ABO, lookalike, custom) |
| `meta-orchestrator` | Meta Ads | opus | Workflow 4-step end-to-end (platform config → strategy → creative → launch spec) |
| `meta-strategy-builder` | Meta Ads | sonnet | Genera strategy.json + strategy.md |
| `meta-creative-plan-builder` | Meta Ads | sonnet | Workflow 3-step creative plan |
| `meta-data-analyst` | Meta Ads | sonnet | Workflow 2-step analisi metriche + creative fatigue |

_Dettaglio completo (16 file `agents/*.md` con sub-step) generato al primo `/push-agente media-buyer` dal Brain._

### Commands

| Comando | Descrizione |
|---|---|
| `/media-buyer` | Entry router (input: brief utente) |
| `/meta-orchestrator` | Workflow Meta Ads end-to-end 4-step |
| `/meta-creative-plan` | Workflow creative plan 3-step |
| `/meta-data-analyst` | Workflow analisi 2-step |

### Skills

| Nome | Descrizione |
|---|---|
| `brief-json-schema` | JSON Schema per validazione `brief.json` (consumato da creative-brief-writer) |
| `creative-fatigue-analyzer` | Analisi pattern di stanchezza creativa (CTR decay, frequency cap) |
| `google-ads-rsa` | Validazione Responsive Search Ads (15×30 / 4×90 char) |

## Provenance

Questo plugin è generato automaticamente dal `Samurai Brain` (formato proprietario `agent.yaml` + `system-prompt.md`) tramite lo slash command `/push-agente media-buyer`. La source-of-truth è il Brain — modifiche dirette in questo repo verranno sovrascritte al prossimo push.

- Brain commit di origine: vedi `CHANGELOG.md`
- Versionamento: via commit SHA (niente `version` esplicita in `plugin.json`)

## Licenza

MIT — vedi [LICENSE](./LICENSE).
