---
name: conventions-apertura
description: Conventions partagées du framework Apertura. Toutes les skills doivent appliquer ces règles.
---

# Conventions Apertura

## Protocole de communication

Toutes les skills utilisent ce format :

### Au démarrage :
⏳ [Nom de la skill] lancée.
[Contexte spécifique]

### À la fin :
✅ Terminé.
[Résultats clés]
→ Prochaine action : [suggestion]

### En cas d'erreur :
❌ Erreur : [description]
→ Action corrective : [suggestion]

## Résolution des chemins

### Structure projet attendue
Chaque programme de transformation doit être organisé ainsi :

```
[PROGRAMME_ROOT]/
├── program-config.yaml          # Configuration du programme (domaines, stratégie, équipe)
├── program-state.json           # État de résolution de chaque domaine (auto-généré)
├── domains/
│   ├── [domain-id]/
│   │   ├── R0/                  # Artifacts Ring 0
│   │   │   ├── as-is-domain.md
│   │   │   ├── proto-prd.md
│   │   │   ├── value-stream-map.md
│   │   │   └── stakeholder-impact.md
│   │   ├── R1/                  # Artifacts Ring 1
│   │   │   ├── as-is-detailed.md
│   │   │   ├── prd-structured.md
│   │   │   ├── architecture-sketch.md
│   │   │   └── bpmn-l1-l2.md
│   │   ├── R2/                  # Artifacts Ring 2
│   │   │   ├── functional-spec.md
│   │   │   ├── architecture-detailed.md
│   │   │   └── bpmn-l3-executable.md
│   │   └── R3/                  # Artifacts Ring 3
│   │       ├── living-prd.md
│   │       ├── operations-manual.md
│   │       └── hypercare-log.md
│   └── [domain-id-2]/
│       └── ...
├── cross-domain/
│   ├── context-map.md           # DDD Context Map (Cross-Domain Architect)
│   ├── adrs/                    # Architecture Decision Records
│   │   └── ADR-001-*.md
│   └── core-model.json          # Core Model decisions (Core Model Guardian)
└── dashboard.html               # Program dashboard (auto-generated)
```

### Règles de résolution de chemins

- `PROGRAMME_ROOT` = le répertoire courant (pwd) au moment de l'exécution
- `PLUGIN_DIR` = le répertoire du plugin apertura-method
- `DOMAIN_DIR` = `{PROGRAMME_ROOT}/domains/{domain-id}`
- `RING_DIR` = `{DOMAIN_DIR}/R{0|1|2|3}`

Toujours résoudre en chemins absolus. Ne jamais utiliser de chemins relatifs dans les artifacts produits.

### Règles d'écriture des artifacts

1. Toujours vérifier que le répertoire cible existe avant d'écrire
2. Si le fichier existe déjà, enrichir plutôt que remplacer (Progressive Context Engineering)
3. Chaque artifact doit inclure un en-tête avec :
   - Domain ID et nom
   - Ring actuel
   - Date de dernière mise à jour
   - Auteur (agent qui l'a produit)
4. Les artifacts utilisent les templates du plugin comme base (`{PLUGIN_DIR}/templates/R{n}/`)

## program-state.json

Fichier auto-maintenu qui trace la résolution de chaque domaine :

```json
{
  "program_name": "...",
  "last_updated": "2026-03-13T10:00:00Z",
  "domains": {
    "domain-001": {
      "name": "Stratégie & Planning",
      "current_ring": 0,
      "ring_history": [
        {"ring": 0, "started": "2026-04-01", "completed": null}
      ],
      "artifacts": {
        "R0": {
          "as-is-domain.md": {"status": "complete", "date": "2026-04-05"},
          "proto-prd.md": {"status": "in_progress", "date": null},
          "value-stream-map.md": {"status": "pending", "date": null}
        }
      },
      "quality_gates": {
        "R0_to_R1": {"passed": false, "date": null, "blockers": []}
      }
    }
  }
}
```

Ce fichier est lu et mis à jour par les skills `resolution-tracker` et `program-director`.

## Tags de résolution

Chaque artifact est taggé avec son ring :
- `[R0]` — Sketch (1-2 pages)
- `[R1]` — Structured (10-15 pages)
- `[R2]` — Detailed (40+ pages)
- `[R3]` — Living (production)

## Langue

- Artifacts produits : **français** (sauf termes techniques anglais : DDD, BPMN, API, C4, etc.)
- Noms de fichiers : **anglais** (kebab-case)
- Messages Claude : **français**
