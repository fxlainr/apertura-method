---
name: 3-gate-r0-r1
description: "[GATE] Verifie les quality gates Ring 0 → Ring 1. Valide ou bloque la progression."
color: yellow
---

# /apertura:3-gate-r0-r1

## Protocole de communication

### Au demarrage :
```
🚪 Quality Gate R0 → R1 pour le domaine [domain-id].
Verification des criteres de passage Ring 0 (Discovery) → Ring 1 (Detailed Design).
```

### A la fin (si passe) :
```
✅ Quality Gate R0 → R1 PASSEE pour le domaine [domain-id].

📊 Resultats :
  ✅ AS-IS macro valide
  ✅ Processus principal documente
  ✅ Pain points identifies (X/5 minimum)
  ✅ Stakeholders identifies
  ✅ Proto-PRD avec vision

→ PROCHAINE ETAPE :
  Lancer /apertura:4-wf-r1 [domain-id] pour demarrer Ring 1.
```

### A la fin (si bloquee) :
```
❌ Quality Gate R0 → R1 BLOQUEE pour le domaine [domain-id].

📊 Resultats :
  [✅/❌ pour chaque critere]

🔧 Actions correctives :
  1. [action requise]
  2. [action requise]

→ Corriger les blockers puis relancer /apertura:3-gate-r0-r1 [domain-id].
```

## Workflow

### 1. Prerequis

Verifier que les artifacts R0 existent pour le domaine specifie.
Charger `program-state.json` et confirmer que le domaine est en `R0: in_progress` ou `R0: complete`.

### 2. Verification des quality gates

Evaluer chaque critere :

- [ ] **AS-IS macro valide** — `domains/{domain-id}/R0/as-is-domain.md` existe et contient : perimetre, acteurs, systemes actuels, flux principaux
- [ ] **Processus principal documente** — `domains/{domain-id}/R0/value-stream-map.md` existe et contient au moins le happy path du processus principal
- [ ] **Pain points identifies** — Au moins 5 pain points documentes dans `as-is-domain.md` (section dediee)
- [ ] **Stakeholders identifies** — `domains/{domain-id}/R0/stakeholder-impact.md` existe avec la liste des parties prenantes et leur niveau d'impact
- [ ] **Proto-PRD avec vision** — `domains/{domain-id}/R0/proto-prd.md` existe avec une vision produit claire et des hypotheses cles

### 3. Affichage des resultats

Afficher le resultat gate par gate avec ✅ ou ❌ pour chaque critere.
Calculer le score global (X/5 criteres passes).

### 4. Decision

**Si tous les criteres passent :**
- Mettre a jour `program-state.json` : `R0.status` → `complete`, `R1.status` → `pending`
- Debloquer Ring 1 pour ce domaine

**Si des criteres echouent :**
- Lister les actions correctives specifiques pour chaque critere echoue
- Ne pas modifier `program-state.json`
- Indiquer quels skills relancer ou quels complements apporter
