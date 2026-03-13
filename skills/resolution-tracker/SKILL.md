---
name: resolution-tracker
description: Genere la heatmap de resolution du programme. Mesure la progression de chaque domaine et signale les anomalies.
---

# Resolution Tracker

## Protocole de communication

### Au demarrage :
Lire `program-state.json` et scanner tous les artifacts de tous les domaines.

### A la fin :
Produire le dashboard de resolution avec heatmap, alertes et metriques.

## Workflow

### 1. Collecte des donnees de resolution

- Lire `{PROGRAMME_ROOT}/program-state.json`
- Scanner `{PROGRAMME_ROOT}/domains/*/R{0,1,2,3}/` pour verifier l'existence et la completude des artifacts
- Comparer l'etat declare dans `program-state.json` avec l'etat reel des fichiers

### 2. Calcul de la heatmap de resolution

Pour chaque domaine, calculer :

| Metrique | Calcul |
|----------|--------|
| Completude artifacts | Nombre d'artifacts complets / nombre attendus pour le ring |
| Coherence | Les artifacts du ring sont-ils coherents entre eux |
| Velocity | Temps moyen entre debut et fin d'un artifact |
| Blocages | Nombre de quality gates non passes |

Couleurs de la heatmap :
- **Vert** : domaine en avance ou dans les temps, tous artifacts coherents
- **Jaune** : domaine avec retard mineur ou artifacts incomplets
- **Rouge** : domaine bloque, quality gate echoue, ou incoherence detectee

### 3. Detection des anomalies

Signaler automatiquement :

- **Gap alert** : un artifact attendu pour le ring courant est manquant
- **Coherence warning** : des contradictions entre artifacts d'un meme domaine
- **Stale artifact** : un artifact n'a pas ete mis a jour depuis trop longtemps
- **Ring mismatch** : le ring declare ne correspond pas aux artifacts presents

### 4. Production du dashboard

Generer les donnees pour le dashboard :

```json
{
  "generated_at": "<timestamp>",
  "summary": {
    "total_domains": 0,
    "by_ring": { "R0": 0, "R1": 0, "R2": 0, "R3": 0 },
    "blocked": 0,
    "on_track": 0
  },
  "domains": [
    {
      "id": "<domain-id>",
      "ring": 0,
      "completeness": 0.0,
      "status": "green|yellow|red",
      "alerts": []
    }
  ]
}
```

### 5. Mise a jour de program-state.json

Mettre a jour les statuts des artifacts en comparant avec les fichiers reels :

- Si un fichier existe et a du contenu : `"status": "complete"`
- Si un fichier existe mais est vide ou incomplet : `"status": "in_progress"`
- Si un fichier n'existe pas : `"status": "pending"`

## Invocation

Cette skill est appelee par la commande `x-status`. Elle peut aussi etre invoquee directement pour un audit ponctuel.

## Interactions

| Agent | Relation |
|-------|----------|
| program-director | Fournit la heatmap et les metriques pour le steering |
| quality-orchestrator | Recoit les quality gate assessments |
| decision-historian | Enregistre les anomalies detectees dans le journal |

## Comportement par ring

- **R0** : Initialise le baseline de resolution. Definit les KPIs pour chaque domaine.
- **R1** : Track des progressions R0 vers R1. Identifie les domaines en retard ou en avance.
- **R2** : Mesure la completude des artifacts R1. Signale les lacunes aux squad leaders.
- **R3** : Valide l'achevement de la resolution. Documente les lessons learned par domaine.
