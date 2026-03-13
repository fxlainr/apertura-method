---
name: 6-wf-r2
description: "[WORKFLOW] Orchestre Ring 2 (Build Preparation) sur un domaine : specs detaillees, architecture C4 L3, BPMN L3."
color: blue
---

# /apertura:6-wf-r2

## Protocole de communication

### Au demarrage :
```
⏳ Workflow Ring 2 (Build Preparation) lance pour le domaine [domain-id].
Pipeline : ① domain-analyst → ② domain-po → ③ domain-process-architect → ④ domain-solution-architect → ⑤ domain-change-agent
Cross-domain : integration contracts + ADRs
```

### A chaque transition :
```
═══ Skill [N/5] : [nom] ═══
```

### A la fin :
```
✅ Ring 2 (Build Preparation) termine pour le domaine [domain-id].

📄 Artifacts produits :
  • gap-analysis.md — Analyse d'ecart AS-IS / TO-BE
  • specs-detailed.md — Specifications detaillees (user stories, acceptance criteria)
  • bpmn-l3.md — Processus BPMN niveau L3 (implementation-ready)
  • architecture-c4-l3.md — Architecture C4 L3 (composants, API contracts)
  • migration-strategy.md — Strategie de migration et plan de transition

🔗 Cross-domain :
  • integration-contracts.md [mis a jour]
  • ADRs generes : X

→ PROCHAINE ETAPE :
  Lancer /apertura:7-gate-r2-r3 [domain-id] pour verifier la quality gate R2→R3.
```

## Workflow

### 1. Prerequis

Verifier que la gate R1→R2 est passee pour ce domaine :
- `program-state.json` : domaine en `R1: complete` et `R2: pending` ou `R2: in_progress`
- Si la gate n'est pas passee → signaler et proposer de lancer `/apertura:5-gate-r1-r2 [domain-id]`

### 2. Pipeline Ring 2 (partiellement parallelisable)

**Vague 1 — parallelisable :**

**Skill ① — `domain-analyst` (mode R2)**
Analyse d'ecart detaillee : AS-IS vs TO-BE, regles metier detaillees, donnees de reference, matrices de tracabilite.
Entree : `domains/{domain-id}/R1/as-is-detailed.md` + `domains/{domain-id}/R1/prd-structured.md`
→ Produit : `domains/{domain-id}/R2/gap-analysis.md`

**Skill ② — `domain-po` (mode R2)**
Specifications detaillees : user stories avec acceptance criteria, definition of done, priorites sprint-ready.
Entree : `domains/{domain-id}/R1/prd-structured.md`
→ Produit : `domains/{domain-id}/R2/specs-detailed.md`

**Skill ③ — `domain-process-architect` (mode R2)**
BPMN L3 : processus implementation-ready, regles de routage, SLA, KPIs de processus.
Entree : `domains/{domain-id}/R1/bpmn-l1-l2.md`
→ Produit : `domains/{domain-id}/R2/bpmn-l3.md`

**Vague 2 — attend la vague 1 :**

**Skill ④ — `domain-solution-architect` (mode R2)**
Architecture C4 L3 : diagrammes de composants, API contracts (OpenAPI), schemas de donnees, patterns d'integration.
Entree : `domains/{domain-id}/R1/architecture-sketch.md` + artifacts vague 1
→ Produit : `domains/{domain-id}/R2/architecture-c4-l3.md`

**Skill ⑤ — `domain-change-agent` (mode R2)**
Strategie de migration : plan de transition, coexistence ancien/nouveau, formation, communication.
Entree : `domains/{domain-id}/R2/gap-analysis.md` + `domains/{domain-id}/R0/stakeholder-impact.md`
→ Produit : `domains/{domain-id}/R2/migration-strategy.md`

### 3. Cross-domain

- Lancer le skill `cross-domain-architect` pour mettre a jour les contrats d'integration inter-domaines
  → Met a jour : `cross-domain/integration-contracts.md`
- Generer les ADRs pour les decisions architecturales significatives prises durant R2
  → Produit : `cross-domain/adrs/ADR-XXX-[titre].md`

### 4. Mise a jour de l'etat

Mettre a jour `program-state.json` :
- `R2.status` → `in_progress` puis `complete`
- `R2.artifacts` → liste des fichiers generes avec leur statut
