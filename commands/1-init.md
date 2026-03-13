---
name: 1-init
description: "[WORKFLOW] Initialise un nouveau programme de transformation. Cree la structure, configure les domaines."
color: green
---

# /apertura:1-init

## Protocole de communication

### Au demarrage :
```
⏳ Initialisation du programme de transformation.
Pipeline : ① Dialogue decouverte → ② Configuration domaines → ③ Choix strategie → ④ Generation structure
```

### A chaque transition :
```
═══ Etape [N/4] : [nom] ═══
```

### A la fin :
```
✅ Programme initialise avec succes.

**Programme** : [nom] | **Client** : [client] | **Secteur** : [secteur]

📊 Domaines configures : X
🎯 Strategie de resolution : [strategie]
📁 Structure creee : domains/[domain-id]/R0..R3 + cross-domain/adrs/

→ PROCHAINE ETAPE :
  Lancer /apertura:2-wf-r0 [domain-id] pour demarrer Ring 0 sur un domaine.
```

## Workflow

### 1. Prerequis
Aucun — c'est le premier command a executer pour un nouveau programme.

### 2. Dialogue de decouverte avec l'utilisateur

Poser les questions suivantes (une par une ou en bloc selon le contexte) :
- **Nom du programme** et **client**
- **Secteur d'activite** (industrie, banque/assurance, retail, services, secteur public, etc.)
- **Objectif de transformation** (ERP convergence, digital transformation, modernisation SI, migration cloud, fusion/acquisition SI, etc.)
- **Nombre estime de domaines metier** (fourchette acceptable)

### 3. Proposition des domaines

Proposer une liste de **5 a 15 domaines** basee sur la chaine de valeur du client et le secteur d'activite.
Chaque domaine a :
- Un `domain-id` (ex: `finance`, `supply-chain`, `hr`, `sales`, `manufacturing`)
- Un nom complet
- Une description courte (1 ligne)

L'utilisateur valide ou ajuste la liste (ajout, suppression, renommage, fusion).

### 4. Choix de la strategie de resolution

Presenter les 4 strategies disponibles et leurs cas d'usage :

| Strategie | Description | Cas d'usage |
|-----------|-------------|-------------|
| **Exhaustive Macro** | Tous les domaines avancent ensemble ring par ring | Programmes bien cadres, equipe nombreuse |
| **Lighthouse First** | 1-2 domaines pilotes completent R0-R2 avant les autres | Incertitude elevee, besoin de prouver l'approche |
| **Balanced Progressive** | Groupes de domaines avancent en vagues | Compromis entre vitesse et maitrise |
| **Domain-by-Domain** | Chaque domaine avance independamment | Domaines tres heterogenes |

L'utilisateur choisit la strategie.

### 5. Generation de `program-config.yaml`

Generer le fichier a partir du template `{PLUGIN_DIR}/config/program-config.yaml` en remplissant :
- Nom du programme, client, secteur
- Liste des domaines avec leurs IDs
- Strategie de resolution choisie
- Date d'initialisation

### 6. Generation de `program-state.json`

Generer l'etat initial avec tous les domaines a `R0: pending` :
```json
{
  "program_id": "[nom-programme]",
  "created_at": "YYYY-MM-DD",
  "domains": {
    "[domain-id]": {
      "R0": { "status": "pending", "artifacts": {} },
      "R1": { "status": "locked", "artifacts": {} },
      "R2": { "status": "locked", "artifacts": {} },
      "R3": { "status": "locked", "artifacts": {} }
    }
  }
}
```

### 7. Creation de la structure de dossiers

Creer l'arborescence suivante :
```
domains/
  [domain-id]/
    R0/
    R1/
    R2/
    R3/
cross-domain/
  adrs/
```

Un dossier par domaine, avec les 4 sous-dossiers R0 a R3.
Le dossier `cross-domain/adrs/` accueillera les Architecture Decision Records transverses.

### 8. Recapitulatif

Afficher le resume complet :
- Nombre de domaines configures
- Strategie selectionnee
- Structure creee
- Prochaines etapes recommandees (selon la strategie)
