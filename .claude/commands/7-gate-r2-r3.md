---
name: 7-gate-r2-r3
description: "[GATE] Verifie les quality gates Ring 2 → Ring 3. Derniere validation avant build."
color: yellow
---

# /apertura:7-gate-r2-r3

## Protocole de communication

### Au demarrage :
```
🚪 Quality Gate R2 → R3 pour le domaine [domain-id].
Derniere validation avant build — verification des criteres Ring 2 (Build Preparation) → Ring 3 (Build & Deploy).
```

### A la fin (si passe) :
```
✅ Quality Gate R2 → R3 PASSEE pour le domaine [domain-id].

📊 Resultats :
  ✅ Specifications build-ready
  ✅ API contracts definis (OpenAPI)
  ✅ Strategie de migration validee
  ✅ Revue securite effectuee
  ✅ BPMN L3 implementation-ready
  ✅ Architecture C4 L3 complete
  ✅ Equipe prete (roles, competences, plan de formation)

🏁 Le domaine [domain-id] est pret pour le build (Ring 3).

→ PROCHAINE ETAPE :
  Le domaine entre en phase de build. Utiliser /apertura:x-status pour suivre l'avancement global.
```

### A la fin (si bloquee) :
```
❌ Quality Gate R2 → R3 BLOQUEE pour le domaine [domain-id].

📊 Resultats :
  [✅/❌ pour chaque critere]

🔧 Actions correctives :
  1. [action requise]
  2. [action requise]

⚠️ Cette gate est critique — aucun build ne doit demarrer tant que tous les criteres ne sont pas valides.

→ Corriger les blockers puis relancer /apertura:7-gate-r2-r3 [domain-id].
```

## Workflow

### 1. Prerequis

Verifier que les artifacts R2 existent pour le domaine specifie.
Charger `program-state.json` et confirmer que le domaine est en `R2: in_progress` ou `R2: complete`.

### 2. Verification des quality gates

Evaluer chaque critere :

- [ ] **Specifications build-ready** — `domains/{domain-id}/R2/specs-detailed.md` contient des user stories avec acceptance criteria testables et definition of done
- [ ] **API contracts definis** — `domains/{domain-id}/R2/architecture-c4-l3.md` contient les contrats API (OpenAPI ou equivalent) pour chaque interface exposee
- [ ] **Strategie de migration validee** — `domains/{domain-id}/R2/migration-strategy.md` couvre : plan de transition, coexistence, rollback, donnees de migration
- [ ] **Revue securite effectuee** — Les aspects securite sont documentes dans `architecture-c4-l3.md` : authentification, autorisation, chiffrement, conformite
- [ ] **BPMN L3 implementation-ready** — `domains/{domain-id}/R2/bpmn-l3.md` est suffisamment detaille pour implementer directement (regles de routage, SLA, gestion d'erreurs)
- [ ] **Architecture C4 L3 complete** — `domains/{domain-id}/R2/architecture-c4-l3.md` contient les diagrammes de composants, schemas de donnees et patterns d'integration
- [ ] **Equipe prete** — `domains/{domain-id}/R2/migration-strategy.md` inclut : roles necessaires, competences requises, plan de formation, plan de communication

### 3. Affichage des resultats

Afficher le resultat gate par gate avec ✅ ou ❌ pour chaque critere.
Calculer le score global (X/7 criteres passes).

### 4. Decision

**Si tous les criteres passent :**
- Mettre a jour `program-state.json` : `R2.status` → `complete`, `R3.status` → `ready`
- Le domaine est officiellement pret pour le build

**Si des criteres echouent :**
- Lister les actions correctives specifiques pour chaque critere echoue
- Ne pas modifier `program-state.json`
- Indiquer quels skills relancer ou quels complements apporter
- Souligner que cette gate est la derniere avant le build — la qualite doit etre maximale
