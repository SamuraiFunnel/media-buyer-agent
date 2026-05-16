# Changelog — media-buyer-agent

Tutti i cambiamenti rilevanti a questo plugin sono documentati qui.

Formato basato su [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versionamento del plugin è via **commit SHA** (niente `version` in `plugin.json`). Questo CHANGELOG traccia release umane.

## [Unreleased]

## [0.1.0] — 2026-05-16

### Added
- **16 agents** in `agents/`:
  - Single-task: `media-buyer`, `creative-brief-writer`, `audience-targeting-spec`, `meta-strategy-builder`
  - Orchestrator root: `meta-orchestrator` (opus), `meta-creative-plan-builder`, `meta-data-analyst`
  - Sub-step Meta Orchestrator (4): `meta-orchestrator-step-{platform-config,strategy,creative-plan,launch-spec}`
  - Sub-step Creative Plan (3): `meta-creative-step-{what-works,data-driven,brief-handoff}`
  - Sub-step Data Analyst (2): `meta-data-step-{metrics,creative}`
- **4 commands** in `commands/`:
  - `media-buyer` (entry router cross-platform)
  - `meta-orchestrator` (workflow 4-step end-to-end)
  - `meta-creative-plan` (workflow 3-step creative)
  - `meta-data-analyst` (workflow 2-step analisi)
- **3 skills** in `skills/`:
  - `brief-json-schema` (JSON Schema brief campagna)
  - `creative-fatigue-analyzer` (CTR decay, frequency cap)
  - `google-ads-rsa` (RSA validation 15×30 / 4×90)

### Notes
- Trasformazione Brain → Plugin format applicata da `/push-agente media-buyer` (specifiche in `PROCEDURA_git-push-agenti.md`)
- Modelli mappati: `claude-opus-4-7` → `opus` (meta-orchestrator), `claude-sonnet-4-6` → `sonnet` (tutti gli altri)
- `validation_logic` Prolog-style trasformati in prosa testuale (sezione `## Validation Rules` per agente)
- Source-of-truth: `Samurai Brain/Agenti/Agenti/MediaBuyer/` — modifiche dirette qui verranno sovrascritte

## [0.0.1] — 2026-05-16

### Added
- Bootstrap iniziale del repo da `Samurai Brain` (POLICY_STRUTTURA v1.2+)
- Scaffolding `.claude-plugin/marketplace.json` + `plugin.json`
- README, INSTALL, LICENSE (MIT), .gitignore

Brain commit di origine: `pre-repo:2026-05-16` (Brain non è ancora un repo Git — bootstrap manuale)
