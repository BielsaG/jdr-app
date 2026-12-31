# Méthode de travail — Rolliste

> **Statut : v1 validée par la PO le 26/11/2026.** Susceptible d'évoluer après les cours de gestion
> de projet. Livrable de l'étape 0 du cadrage (issue #2).
> Compétences visées : BC03.1 (cadre méthodologique), BC03.2 (outils de suivi et indicateurs).

## 1. Choix de la méthode

| Critère | Cycle en V | Kanban seul | Scrum seul | **Scrum + tableau Kanban (retenu)** |
| - | - | - | - | - |
| Besoin qui évolue (retours des bêta-testeurs, réponse de Studio Agate) | Mal adapté | Adapté | Adapté | **Adapté** |
| Rythme et jalons pour piloter et rendre compte au client | Fort, mais rigide | Faible (flux continu) | Fort (sprints) | **Fort** |
| Visualisation du flux et des goulots | Faible | Fort | Moyen | **Fort** |
| Traitement des anomalies en production (non planifiables) | Faible | **Fort** | Moyen | Fort, en passant en Kanban pur |
| Rôles et rituels attendus en BC03 | Partiel | Partiel | Complet | **Complet** |

**Décision.** Le **cadre Scrum** (rôles, sprints, rituels) donne le rythme et les points de
validation avec la cliente. Le **tableau Kanban** (colonnes, limites de travail en cours) rend le
flux visible. La méthode évolue avec les phases :

| Phases | Mode | Pourquoi |
| - | - | - |
| P0 à P3 (cadrage, socle, MVP, recette) | **Scrum**, sprints de 2 semaines | Travail planifiable, besoin de jalons et de démonstrations |
| P4 (exploitation de la bêta) | **Kanban pur** | Les anomalies et les retours arrivent en continu ; on priorise au fil de l'eau |

## 2. Rôles

Voir [equipe.md](equipe.md). En résumé :

- **Product Owner** : Gaiane, qui est aussi cheffe de projet ;
- **Scrum Master** : Gaiane, à temps partiel (cumul expliqué dans [equipe.md](equipe.md) §7) ;
- **Developers** : Karim (Tech Lead, back et DevOps), Sarah (front web et mobile, UI) et Gaiane, à
  temps partiel (front).

Depuis le 15/12/2026, l'équipe de réalisation compte 3 personnes (voir [equipe.md](equipe.md) §9).

La **cliente** (Marion Leclerc) ne fait pas partie de l'équipe Scrum. Elle participe aux revues de
sprint et valide les jalons.

## 3. Sprint

- **Durée** : 2 semaines, **simulées** : l'objectif et le contenu sont dimensionnés pour l'équipe
  fictive, mais la réalisation se fait **en décalé**, au rythme de Gaiane. Un sprint se termine
  quand son contenu est fait ou arbitré, pas à une date réelle. Champ « Sprint » en liste de choix
  (SP-01, SP-02…) dans GitHub Projects, plutôt qu'en itérations datées.
- **Nommage** : `SP-00.<n>` pour les sprints de la conception (SP-00.1 : du 23/11/2026 au
  04/12/2026), puis `SP-01`, `SP-02`… pour le développement. SP-01 commence par la mise en place
  du cadre de travail (monorepo, outillage).
- **Objectif de sprint** : une phrase, fixée en planification (ex. « La cliente a exprimé son
  besoin et l'existant est analysé »).

### Rituels

La première colonne de durée correspond au Scrum Guide, pour l'équipe fictive. La deuxième indique
comment Gaiane le pratique réellement, seule, avec environ 8 h par sprint.

| Rituel | Équipe fictive | Pratique réelle | Trace |
| - | - | - | - |
| Planification de sprint | 4 h max | 20 min : objectif, choix des issues selon la capacité réelle, champ « Sprint » renseigné | `sprints/sprint-XX.md` § Planification |
| Daily | 15 min par jour (hybride écrit et oral, voir les aménagements) | Journal de bord : 3 lignes à chaque session de travail (fait, à faire, blocages) | `sprints/sprint-XX.md` § Journal |
| Affinage du backlog | ≤ 10 % du sprint | 15 min : préparer les issues du sprint suivant jusqu'à la Definition of Ready | Issues mises à jour |
| Revue de sprint | 2 h max, avec la cliente | 20 min : démonstration ou présentation des livrables à la cliente, avec ses retours | `sprints/sprint-XX.md` § Revue |
| Rétrospective | 1 h 30 max | 15 min : ressenti de l'équipe, pratiques à conserver, à améliorer et à supprimer, une action d'amélioration, vélocité calculée et objectif du sprint suivant | `sprints/sprint-XX.md` § Rétrospective |

Les rituels et les comptes rendus sont en français.

## 4. Tableau Kanban et flux

Tableau du développement : [GitHub Projects « Rolliste — Développement »](https://github.com/users/BielsaG/projects/4),
relié au dépôt de code `BielsaG/rolliste`. Le cadrage reste dans l'ancien tableau
[« Rolliste »](https://github.com/users/BielsaG/projects/3).

| Colonne | Signification | Limite (WIP) |
| - | - | - |
| Backlog | Identifié, pas encore prêt | — |
| Prêt | Respecte la Definition of Ready | — |
| En cours | En cours de réalisation | **2** |
| En revue | En relecture (PR) ou en attente de validation par la cliente | **3** |
| Terminé | Respecte la Definition of Done | — |

Règle : on **termine avant de commencer**. Si une colonne atteint sa limite, on aide à débloquer ce
qui est en relecture plutôt que d'ouvrir une nouvelle tâche.

### Definition of Ready (une issue peut entrer dans un sprint)

- [ ] Titre au format `RL-XXX - [CODE] Titre court`, en français (codes : `[MOBILE]`, `[WEB]`,
  `[API]`, `[LIB]`, `[INFRA]`)
- [ ] Modèle respecté : Fonctionnalité, Pré-requis, Description, Maquette, Cas de test (Gherkin)
- [ ] **Relu et validé par la PO**
- [ ] Estimation renseignée (Fibonacci) ; au-delà de 8, le ticket est découpé
- [ ] Étiquettes : code d'application, persona porteur, bloc RNCP
- [ ] Pré-requis terminés ou planifiés avant lui

### Definition of Done

**Pour un livrable de documentation :**

- [ ] Tous les critères d'acceptation sont cochés
- [ ] Le livrable est relu (checklist de revue) et, si nécessaire, validé par la cliente (compte
  rendu)
- [ ] La matrice RNCP est mise à jour
- [ ] Le livrable est fusionné via une PR qui ferme l'issue (branche du sprint pour le code)

**Pour une fonctionnalité** (s'ajoute à la liste ci-dessus, à partir de P1) :

- [ ] Tests unitaires écrits et au vert ; couverture ≥ 80 % sur `domain/` et `application/`
- [ ] CI au vert (lint, typecheck, tests, frontières de modules, scans de sécurité)
- [ ] Critères d'accessibilité vérifiés (RGAA)
- [ ] Lighthouse : **100 visé dans chaque catégorie**, sur le bon écran ; tout écart est corrigé ou
  expliqué dans la PR, même si le seuil bloquant est respecté (décision du 31/12/2026)
- [ ] Swagger à jour si l'API change
- [ ] Vérifié par la personne qui n'a pas développé le ticket, puis recette par la PO

## 5. Estimation

- **Points de complexité**, en suite de Fibonacci : 1, 2, 3, 5, 8, 13. Au-delà de 13, on découpe
  l'issue.
- **Story de référence** : pour le cadrage, #5 « Map the project stakeholders » = **2 points**.
  Pour le développement, une nouvelle référence sera fixée en planification du sprint 1. Toute
  estimation se fait par comparaison avec elle.
- **Planning poker** fictif : on note la proposition de chaque persona concerné et l'écart discuté
  quand il est significatif. C'est une preuve d'animation d'équipe.
- **Pas de suivi en heures** (décision du 15/12/2026) : on estime et on pilote uniquement en points.
- **Tickets et tâches** (décision du 22/12/2026, comme dans Jira) : un **ticket** est chiffré en
  points et compte dans la vélocité ; une **tâche** n'est pas chiffrée. Elle est créée en
  sous-issue GitHub d'un ticket du sprint (titre et quelques puces, sans Gherkin) et suit le même
  flux Git (`chore/RL-XXX`, `chore(RL-XXX): …`).

## 6. Flux Git (branche de ticket → branche de sprint → `main`)

Le **code** vit dans le dépôt public `BielsaG/rolliste` (dossier local `rolliste/`, ignoré par
`jdr-app`). La **documentation** reste dans `jdr-app`. Le détail des conventions de code est dans
le CLAUDE.md du dépôt de code.

| Branche | Rôle | Fusionnée dans |
| - | - | - |
| `main` | Version livrée | — |
| `feat/SP-<nn>` | Branche du sprint (`feat/SP-01`, `feat/SP-02`…), créée depuis `main` | `main`, par la PO, après validation, en **commit de fusion** |
| `feat/RL-XXX`, `fix/RL-XXX`, `chore/RL-XXX` | Branche de ticket : fonctionnalité, anomalie, tâche technique | Branche du sprint en cours, en **squash** |

1. **Une branche par ticket**, créée depuis l'issue pour être reliée au ticket (encart
   « Development » ou `gh issue develop <n°> --name feat/RL-XXX --base feat/SP-01 --checkout`).
2. **Commits** en Conventional Commits, avec le ticket en portée et la description en français :
   `feat(RL-007): ajoute la connexion joueur`. Compatible avec release-please, qui calcule la
   version et rédige le `CHANGELOG.md` à chaque arrivée sur `main`.
3. **Pull request** vers la **branche du sprint en cours** (jamais directement vers `main`), titre
   au format d'un commit, qui désigne le ticket. Relecture avec la checklist. GitHub ne ferme
   l'issue automatiquement qu'à la fusion dans `main` : une GitHub Action ferme le ticket du titre
   dès la fusion dans `feat/SP-*` (pas de `Closes #<n°>` à écrire, décision du 22/12/2026).
4. **Fusion en squash** vers la branche du sprint (un commit par ticket) ; **commit de fusion** de
   la branche du sprint vers `main` (release-please voit ainsi chaque ticket). Branches supprimées
   après fusion.
5. **Protection** : `main` et `feat/SP-*` n'acceptent que des PR avec la CI au vert (dépôt public).
   Règles GitHub (rulesets), exportées dans `.github/rulesets/` du dépôt rolliste :

   | Règle | `main` | `feat/SP-*` |
   | - | - | - |
   | PR obligatoire (pas de push direct) | oui | oui |
   | Push forcé | interdit | interdit |
   | Suppression de la branche | interdite | permise (fin de sprint) |
   | Méthode de fusion | commit de fusion | squash |
   | Contrôles obligatoires | CI (7 contrôles) + barrière SonarQube | CI (7 contrôles) + barrière SonarQube |
6. **Versions** : SemVer calculé par release-please à partir des commits arrivés sur `main`
   (`feat` → mineure, `fix` → correctif ; avant 1.0.0, un changement cassant ne monte que la
   mineure). release-please ouvre une PR de version (`CHANGELOG.md`, `package.json`) ; la fusionner
   crée l'étiquette et la release GitHub.

## 7. Indicateurs de pilotage (BC03.2)

| Indicateur | Calcul | Source | Usage |
| - | - | - | - |
| Vélocité réelle | Points terminés par sprint | GitHub Projects (Insights, somme des Points par Sprint) | Prévision et recalage du planning |
| Burn-up | Points terminés cumulés, comparés au périmètre | GitHub Projects (Insights) | Suivi de l'avancement de la phase |
| Fiabilité des estimations | Points terminés / points engagés en planification | Champ « Estimation » du tableau | Calibrage des estimations |
| Temps de cycle | Durée entre « En cours » et « Terminé » | Historique des issues | Détection des goulots |
| Couverture RNCP | Compétences avec une preuve ✅ / 34 | [Matrice RNCP](../rncp/matrice-RNCP39583.md) | Priorisation par rapport à l'objectif de certification |

Ces indicateurs sont relevés à chaque revue de sprint. Un écart significatif (par exemple, une
vélocité inférieure de plus de 30 % à la prévision pendant 2 sprints) déclenche un **arbitrage**
documenté (BC03.3).

## 8. Organisation des fichiers

```
docs/agile/
  equipe.md          # composition, compétences, RACI, management
  methode.md         # ce document
  sprints/
    sprint-00-1.md   # planification, journal, revue, rétrospective
  arbitrages/        # cas d'arbitrage documentés (BC03.3)
```
