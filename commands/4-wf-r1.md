---
name: 4-wf-r1
description: "[WORKFLOW] Orchestre Ring 1 (Detailed Design) sur un domaine : AS-IS detaille, PRD structure, architecture sketch, BPMN L1."
color: blue
---

# /apertura:4-wf-r1

## Protocole de communication

### Au demarrage :
```
⏳ Workflow Ring 1 (Detailed Design) lance pour le domaine [domain-id].
Pipeline : ① domain-analyst → ② domain-po → ③ domain-process-architect → ④ domain-solution-architect (attend ①) → ⑤ domain-change-agent
Cross-domain : context-map si d'autres domaines sont a R1+
```

### A chaque transition :
```
═══ Skill [N/5] : [nom] ═══
```

### A la fin :
```
✅ Ring 1 (Detailed Design) termine pour le domaine [domain-id].

📄 Artifacts produits :
  • as-is-detailed.md — Analyse AS-IS detaillee
  • prd-structured.md — PRD structure (epics, personas, journeys)
  • bpmn-l1-l2.md — Processus BPMN niveaux L1-L2
  • architecture-sketch.md — Architecture sketch (C4 L2)
  • stakeholder-impact.md — Mis a jour avec change strategy

🔗 Cross-domain : context-map.md [mis a jour / non applicable]

→ PROCHAINE ETAPE :
  Lancer /apertura:5-gate-r1-r2 [domain-id] pour verifier la quality gate R1→R2.
```

## Workflow

### 1. Prerequis

Verifier que la gate R0→R1 est passee pour ce domaine :
- `program-state.json` : domaine en `R0: complete` et `R1: pending` ou `R1: in_progress`
- Si la gate n'est pas passee → signaler et proposer de lancer `/apertura:3-gate-r0-r1 [domain-id]`

### 2. Pipeline Ring 1 (partiellement parallelisable)

**Vague 1 — parallelisable :**

**Skill ① — `domain-analyst` (mode R1)**
Analyse AS-IS detaillee : donnees, regles metier, volumetrie, dette technique.
Entree : `domains/{domain-id}/R0/as-is-domain.md`
→ Produit : `domains/{domain-id}/R1/as-is-detailed.md`

**Skill ② — `domain-po` (mode R1)**
PRD structure : epics, personas, user journeys, priorites MoSCoW.
Entree : `domains/{domain-id}/R0/proto-prd.md`
→ Produit : `domains/{domain-id}/R1/prd-structured.md`

**Skill ③ — `domain-process-architect` (mode R1)**
BPMN L1-L2 : happy path + exceptions principales, swimlanes, decisions.
Entree : `domains/{domain-id}/R0/value-stream-map.md`
→ Produit : `domains/{domain-id}/R1/bpmn-l1-l2.md`

**Skill ⑤ — `domain-change-agent` (mode R1)**
Mise a jour de l'analyse d'impact avec la strategie de conduite du changement.
Entree : `domains/{domain-id}/R0/stakeholder-impact.md`
→ Met a jour : `domains/{domain-id}/R0/stakeholder-impact.md` (ajout section change strategy)

**Vague 2 — attend la vague 1 (specifiquement ①) :**

**Skill ④ — `domain-solution-architect` (mode R1)**
Architecture sketch : diagramme C4 niveau L2, choix technologiques, integration patterns.
Entree : `domains/{domain-id}/R1/as-is-detailed.md` + `domains/{domain-id}/R1/prd-structured.md`
→ Produit : `domains/{domain-id}/R1/architecture-sketch.md`

### 3. Cross-domain (conditionnel)

Si d'autres domaines sont a R1 ou au-dela dans `program-state.json` :
- Lancer le skill `cross-domain-architect`
- Entree : tous les artifacts R1 des domaines concernes
- → Produit ou met a jour : `cross-domain/context-map.md`

Si aucun autre domaine n'est a R1+ → ignorer cette etape.

### 4. Mise a jour de l'etat

Mettre a jour `program-state.json` :
- `R1.status` → `in_progress` puis `complete`
- `R1.artifacts` → liste des fichiers generes avec leur statut
