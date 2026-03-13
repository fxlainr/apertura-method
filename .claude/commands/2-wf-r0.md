---
name: 2-wf-r0
description: "[WORKFLOW] Orchestre Ring 0 (Discovery) sur un domaine : analyse AS-IS macro, proto-PRD, value stream map."
color: blue
---

# /apertura:2-wf-r0

## Protocole de communication

### Au demarrage :
```
⏳ Workflow Ring 0 (Discovery) lance pour le domaine [domain-id].
Pipeline : ① domain-analyst → ② domain-po → ③ domain-process-architect → ④ domain-change-agent
(①②③④ parallelisables)
```

### A chaque transition :
```
═══ Skill [N/4] : [nom] ═══
```

### A la fin :
```
✅ Ring 0 (Discovery) termine pour le domaine [domain-id].

📄 Artifacts produits :
  • as-is-domain.md — Analyse AS-IS macro
  • proto-prd.md — Proto-PRD avec vision
  • value-stream-map.md — Cartographie de la chaine de valeur
  • stakeholder-impact.md — Analyse d'impact stakeholders

→ PROCHAINE ETAPE :
  Lancer /apertura:3-gate-r0-r1 [domain-id] pour verifier la quality gate R0→R1.
```

## Workflow

### 1. Prerequis

Verifier que `program-config.yaml` et `program-state.json` existent.
Si absents → signaler et proposer de lancer `/apertura:1-init` d'abord.

### 2. Identification du domaine

Argument attendu : `domain-id` (ex: `finance`, `supply-chain`).
Si absent, lister les domaines disponibles depuis `program-config.yaml` et demander a l'utilisateur de choisir.
Verifier que le domaine est bien en statut `R0: pending` ou `R0: in_progress` dans `program-state.json`.

### 3. Pipeline Ring 0 (parallelisable)

Les 4 skills suivants peuvent etre lances en parallele car ils n'ont pas de dependances entre eux :

**Skill ① — `domain-analyst` (mode R0)**
Analyse AS-IS macro du domaine.
→ Produit : `domains/{domain-id}/R0/as-is-domain.md`

**Skill ② — `domain-po` (mode R0)**
Proto-PRD : vision produit, hypotheses cles, premiers besoins identifies.
→ Produit : `domains/{domain-id}/R0/proto-prd.md`

**Skill ③ — `domain-process-architect` (mode R0)**
Cartographie de la chaine de valeur : processus principaux, flux, acteurs.
→ Produit : `domains/{domain-id}/R0/value-stream-map.md`

**Skill ④ — `domain-change-agent` (mode R0)**
Identification des stakeholders et analyse d'impact initiale.
→ Produit : `domains/{domain-id}/R0/stakeholder-impact.md`

### 4. Mise a jour de l'etat

Mettre a jour `program-state.json` :
- `R0.status` → `in_progress` puis `complete` (selon les artifacts produits)
- `R0.artifacts` → liste des fichiers generes avec leur statut
