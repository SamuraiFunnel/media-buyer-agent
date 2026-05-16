# Install — media-buyer-agent

## Prerequisiti

- Claude Code installato (`claude --version`)
- `gh` CLI autenticato (`gh auth status`) — necessario per repo privato
- Almeno scope `repo` (read) per il Personal Access Token GitHub

## Installazione (chat Claude Code)

```
/plugin marketplace add SamuraiFunnel/media-buyer-agent
/plugin install media-buyer-agent@media-buyer-marketplace
```

Verifica:
```
/plugin list
```

## Smoke test

```
/media-buyer "test brief"
```

## Auto-update

Per ricevere update automatici dal repo privato, esporta in `.zshrc` (o equivalente):

```bash
export GITHUB_TOKEN=ghp_xxxxxxxxxxxx
```

Poi:
```
/plugin marketplace update media-buyer-marketplace
```

## Troubleshooting

- **"Permission denied"** in `marketplace add`: il repo è privato — autenticati con `gh auth login` e ritenta.
- **Plugin non discoverable** dopo install: riavvia Claude Code (`exit` + `claude`).
- **Comando `/media-buyer` non trovato**: verifica con `/agents` che gli agenti del bundle siano caricati.

## Disinstallazione

```
/plugin remove media-buyer-agent@media-buyer-marketplace
/plugin marketplace remove media-buyer-marketplace
```
