---
name: x-status
description: "[DASHBOARD] Affiche la heatmap de resolution du programme et l'etat de chaque domaine."
color: purple
---

# /apertura:x-status

## Protocole de communication

### Reponse immediate :
```
📋 Programme : [nom du programme]
🏢 Client : [client] | Secteur : [secteur]
🎯 Strategie : [strategie de resolution]
📅 Initialise le : JJ/MM/AAAA

═══ HEATMAP DE RESOLUTION ═══

             R0 (Discovery)  R1 (Design)  R2 (Build Prep)  R3 (Build)
[domain-1]      🟢              🟡            ⬜              ⬜
[domain-2]      🟢              🟢            🟡              ⬜
[domain-3]      🟡              ⬜            ⬜              ⬜
[domain-4]      🔴              ⬜            ⬜              ⬜
[domain-5]      ⬜              ⬜            ⬜              ⬜

Legende : ⬜ pending | 🟡 in_progress | 🟢 complete | 🔴 blocked

═══ WIDTH × DEPTH ═══
Width  (domaines touches) : X/Y domaines (XX%)
Depth  (ring max atteint) : RN

═══ ARTIFACTS PAR DOMAINE ═══

[domain-id] — Ring [N] [status]
  ✅ artifact-1.md
  ✅ artifact-2.md
  ❌ artifact-3.md (manquant)
  ...

═══ PROCHAINES ACTIONS ═══
  1. [action recommandee]
  2. [action recommandee]
  3. [action recommandee]
```

### Si aucun programme initialise :
```
📋 Aucun programme detecte.
→ Lancer /apertura:1-init pour initialiser un nouveau programme de transformation.
```

## Workflow

### 1. Chargement de la configuration

Lire `program-config.yaml` et `program-state.json`.
Si absents → afficher le message "aucun programme detecte".

### 2. Affichage de la heatmap

Construire la matrice domaines × rings avec les statuts depuis `program-state.json` :
- ⬜ = `pending` ou `locked`
- 🟡 = `in_progress`
- 🟢 = `complete`
- 🔴 = `blocked`

### 3. Calcul Width × Depth

- **Width** : nombre de domaines ayant au moins un ring demarre / nombre total de domaines
- **Depth** : ring le plus avance atteint par au moins un domaine

### 4. Inventaire des artifacts

Pour chaque domaine, lister les artifacts attendus vs presents dans chaque ring :
- R0 : `as-is-domain.md`, `proto-prd.md`, `value-stream-map.md`, `stakeholder-impact.md`
- R1 : `as-is-detailed.md`, `prd-structured.md`, `bpmn-l1-l2.md`, `architecture-sketch.md`
- R2 : `gap-analysis.md`, `specs-detailed.md`, `bpmn-l3.md`, `architecture-c4-l3.md`, `migration-strategy.md`
- Cross-domain : `context-map.md`, `integration-contracts.md`, `adrs/`

Marquer chaque artifact comme ✅ (present) ou ❌ (manquant).

### 5. Recommandations

Analyser l'etat global et proposer les prochaines actions :
- Domaines bloques → actions correctives
- Domaines en attente → prochain workflow ou gate a lancer
- Coherence inter-domaines → alertes si des domaines sont trop en avance ou en retard par rapport a la strategie choisie
