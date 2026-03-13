---
name: 5-gate-r1-r2
description: "[GATE] Verifie les quality gates Ring 1 → Ring 2."
color: yellow
---

# /apertura:5-gate-r1-r2

## Protocole de communication

### Au demarrage :
```
🚪 Quality Gate R1 → R2 pour le domaine [domain-id].
Verification des criteres de passage Ring 1 (Detailed Design) → Ring 2 (Build Preparation).
```

### A la fin (si passe) :
```
✅ Quality Gate R1 → R2 PASSEE pour le domaine [domain-id].

📊 Resultats :
  ✅ AS-IS detaille valide (X pages)
  ✅ Pain points quantifies
  ✅ BPMN L1 complet
  ✅ Architecture sketch (C4 L2)
  ✅ PRD structure
  ✅ Dependances inter-domaines identifiees
  ✅ Core Model candidates identifies

→ PROCHAINE ETAPE :
  Lancer /apertura:6-wf-r2 [domain-id] pour demarrer Ring 2.
```

### A la fin (si bloquee) :
```
❌ Quality Gate R1 → R2 BLOQUEE pour le domaine [domain-id].

📊 Resultats :
  [✅/❌ pour chaque critere]

🔧 Actions correctives :
  1. [action requise]
  2. [action requise]

→ Corriger les blockers puis relancer /apertura:5-gate-r1-r2 [domain-id].
```

## Workflow

### 1. Prerequis

Verifier que les artifacts R1 existent pour le domaine specifie.
Charger `program-state.json` et confirmer que le domaine est en `R1: in_progress` ou `R1: complete`.

### 2. Verification des quality gates

Evaluer chaque critere :

- [ ] **AS-IS detaille valide** — `domains/{domain-id}/R1/as-is-detailed.md` existe et contient au moins 10 pages equivalentes (donnees, regles metier, volumetrie, dette technique)
- [ ] **Pain points quantifies** — Les pain points dans `as-is-detailed.md` sont accompagnes de donnees chiffrees (cout, frequence, impact)
- [ ] **BPMN L1 complet** — `domains/{domain-id}/R1/bpmn-l1-l2.md` couvre le happy path et les exceptions principales avec swimlanes
- [ ] **Architecture sketch** — `domains/{domain-id}/R1/architecture-sketch.md` contient un diagramme C4 niveau L2 et les choix technologiques
- [ ] **PRD structure** — `domains/{domain-id}/R1/prd-structured.md` contient epics, personas et user journeys
- [ ] **Dependances inter-domaines identifiees** — Les interactions avec les autres domaines sont documentees (dans architecture-sketch ou context-map)
- [ ] **Core Model candidates identifies** — Les entites metier partagees entre domaines sont listees et marquees comme candidates Core Model

### 3. Affichage des resultats

Afficher le resultat gate par gate avec ✅ ou ❌ pour chaque critere.
Calculer le score global (X/7 criteres passes).

### 4. Decision

**Si tous les criteres passent :**
- Mettre a jour `program-state.json` : `R1.status` → `complete`, `R2.status` → `pending`
- Debloquer Ring 2 pour ce domaine

**Si des criteres echouent :**
- Lister les actions correctives specifiques pour chaque critere echoue
- Ne pas modifier `program-state.json`
- Indiquer quels skills relancer ou quels complements apporter
