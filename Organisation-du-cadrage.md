## 1. Objectif et durée

Le cadrage a pour but de **clarifier le besoin, fixer le périmètre et identifier les risques** avant de commencer le développement.

| | |
|---|---|
| **Durée** | 2 semaines |
| **Point de départ** | Réunion de lancement avec le référent projet |
| **Point d'arrivée** | Cahier des charges validé par le référent |

## 2. Acteurs et rôles

| Acteur | Rôle pendant le cadrage |
|---|---|
| **Référent projet (Efrei)** | Exprime le besoin, répond aux questions ouvertes, valide le cahier des charges |
| **Mentor et intervenants extérieurs** | Apportent un regard méthodologique ou technique sur sollicitation |
| **Mattias** | Interlocuteur principal du référent : organise les réunions, transmet les questions et les comptes rendus |
| **Équipe projet (5 élèves)** | Analyse, recherche technique, rédaction des livrables |

L'équipe fonctionne **sans rôles fixes** : chaque membre peut prendre n'importe quelle tâche du tableau. Mattias reste le point de contact unique avec le référent, pour éviter les messages en doublon et garder une trace cohérente des échanges.

## 3. Instances d'échange

| Instance | Participants | Fréquence | Objet |
|---|---|---|---|
| **Réunion de lancement** | Référent, équipe | Une fois, au début | Présenter notre compréhension du besoin, poser les questions ouvertes, valider les hypothèses |
| **Point d'équipe** | Équipe | 2 fois par semaine, format court | Avancement du tableau Kanban, blocages, répartition des tâches |
| **Échange avec le référent** | Référent, Mattias (et équipe si besoin) | À la demande | Lever une question bloquante, arbitrer un choix |
| **Réunion de validation** | Référent, équipe | Une fois, en fin de cadrage | Présenter le cahier des charges et obtenir sa validation |

Chaque réunion avec le référent fait l'objet d'un **compte rendu** : décisions prises, réponses obtenues, actions à mener.

## 4. Méthode de travail

L'équipe utilise la méthode **Kanban** : les tâches circulent en flux continu sur un tableau, sans découpage en sprints.

```mermaid
flowchart LR
    A[Backlog] --> B[À faire] --> C[En cours] --> D[En revue] --> E[Terminé]
```

| Colonne | Contenu |
|---|---|
| **Backlog** | Toutes les tâches identifiées, pas encore priorisées |
| **À faire** | Tâches priorisées, prêtes à être prises |
| **En cours** | Tâches en traitement, avec un responsable assigné |
| **En revue** | Livrable terminé, en attente de relecture par un autre membre |
| **Terminé** | Livrable relu et intégré au Wiki |

**Règles de fonctionnement :**

- Une tâche **en cours** a toujours un responsable assigné.
- **Deux tâches en cours maximum par personne**, pour terminer avant de commencer autre chose.
- Une tâche est **terminée** seulement après relecture par un autre membre de l'équipe.
- Les étiquettes `besoin`, `technique`, `documentation` et `question-référent` facilitent le tri.

## 5. Outils

| Outil | Usage |
|---|---|
| **GitHub Projects** | Tableau Kanban et suivi des tâches |
| **GitHub Issues** | Une issue par tâche ou par question ouverte |
| **GitHub Wiki** | Documentation du projet : cahier des charges, journal des décisions |
| **Discord** | Communication interne de l'équipe |
| **Microsoft Teams** | Communication avec le référent, le mentor et les intervenants extérieurs |
| **SharePoint** | Gestion documentaire interne : comptes rendus, supports de réunion, documents de travail |

## 6. Déroulé

### Semaine 1 : comprendre

- Planifier la réunion de lancement avec le référent.
- Analyser la fiche projet.
- Étudier le fonctionnement de `pkg` et des dépôts FreeBSD.
- Réaliser un état de l'art des solutions de mirroring existantes.
- Rédiger une première version des pages *Compréhension du besoin* et *Hypothèses et risques*.
- Préparer la liste des questions ouvertes pour le référent.
- Tenir la réunion de lancement et rédiger son compte rendu.

### Semaine 2 : consolider et valider

- Intégrer les réponses du référent et mettre à jour les hypothèses.
- Fixer le périmètre définitif.
- Tester la faisabilité technique (exécution des outils FreeBSD dans un conteneur).
- Rédiger le cahier des charges complet.
- Relire le cahier des charges en équipe.
- Envoyer le cahier des charges au référent, puis tenir la réunion de validation.

## 7. Livrables du cadrage

| Livrable | Emplacement |
|---|---|
| Compréhension du besoin et du contexte | Wiki |
| Hypothèses et risques | Wiki |
| Organisation du cadrage (cette page) | Wiki |
| Journal des décisions | Wiki |
| Comptes rendus de réunion | SharePoint |
| Cahier des charges validé | Wiki |

## 8. Prise de décision et validation

- **Décisions internes** : prises lors des points d'équipe, par consensus.
- **Décisions qui touchent au besoin ou au périmètre** : soumises au référent par Mattias, via Teams ou en réunion.
- **Traçabilité** : chaque décision est inscrite dans la page *Journal des décisions* du Wiki, avec sa date, son contenu et la personne qui l'a validée.
- **Validation du cahier des charges** : relecture interne, envoi au référent, réunion de validation, intégration des corrections, puis version finale marquée comme validée dans le Wiki.