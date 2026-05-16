---
name: brief-json-schema
description: JSON Schema canonico per creative brief Samurai. Validato dal predicato `must_match_schema` del validator alveare. Consumato da creative-brief-writer come schema di output, e da video-editor/image-gen come schema di input.
metadata:
  version: 1.0.0
  category: MediaBuyer
  custom_samurai: true
---

# Brief JSON Schema

Schema standard per creative brief prodotti dalla suite MediaBuyer e consumati da VideoEditor / Design.

## File

- `schema.json` — JSON Schema Draft-07 conforme

## Uso nel validator

```yaml
# In agent.yaml/validation_logic:
- must_match_schema("output.brief_json", schema="Agenti/Skills/MediaBuyer/brief-json-schema/schema.json")
```

## Esempio uso

```bash
# Validare un brief contro lo schema
~/.venvs/alveare/bin/python3 -c "
import json, jsonschema
schema = json.load(open('Agenti/Skills/MediaBuyer/brief-json-schema/schema.json'))
brief = json.load(open('/path/to/brief.json'))
jsonschema.validate(brief, schema)
print('OK')
"
```

## Quando aggiornare lo schema

Quando aggiungi un campo:
1. Bump `version` in frontmatter
2. Mantieni backward-compatibility (campi nuovi `optional`)
3. Aggiorna `creative-brief-writer/system-prompt.md` con il nuovo campo
