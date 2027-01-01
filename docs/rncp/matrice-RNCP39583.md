# Matrice compétences ↔ preuves — RNCP39583 Expert en développement logiciel

Source : [fiche France compétences RNCP39583](https://www.francecompetences.fr/recherche/rncp/39583/)
(certificateur YNOV, niveau 7). Les intitulés ci-dessous sont **reformulés** : se référer au
référentiel officiel pour le libellé exact dans les dossiers.

Statuts : ⬜ à faire · 🟨 en cours · ✅ preuve disponible.

## BC01 — Cadrer un projet de développement d'applications logicielles (oral, devant un client)

| Code | Compétence (reformulée) | Preuve prévue | Phase | Statut |
| - | - | - | - | - |
| BC01.1 | Cartographier les acteurs et parties prenantes | [Cartographie des parties prenantes](../cadrage/01-besoin/parties-prenantes.md) (matrice pouvoir/intérêt, stratégie de communication) | P0 | ✅ |
| BC01.2 | Analyser la demande via un entretien d'explicitation et un état des lieux de l'existant | Compte rendu d'entretien (confidentiel), [guides d'entretien](../cadrage/01-besoin/README.md), [état de l'existant et comparatif](../cadrage/01-besoin/existant.md) | P0 | ✅ |
| BC01.3 | Cartographier opportunités et menaces, dont l'impact environnemental et les dépendances | [SWOT, impact environnemental et dépendances](../cadrage/02-analyse/swot.md) | P0 | ✅ |
| BC01.4 | Évaluer la faisabilité technique (environnement, contraintes, budget) | [Étude de faisabilité](../cadrage/02-analyse/faisabilite.md) (technique, humaine, financière, juridique ; go sous conditions) | P0 | ✅ |
| BC01.5 | Cartographier les risques techniques et fonctionnels avec indicateurs de contrôle | Matrice des risques (criticité), référentiel, indicateurs | P0 | ⬜ |
| BC01.6 | Réaliser une veille technique, technologique et réglementaire, dont l'écoconception | Processus et sources de veille, fiches de veille | P0 → continu | ⬜ |
| BC01.7 | Sélectionner l'architecture par étude comparative, sécurité incluse | [ADR 0008 à 0018](../adr/README.md) acceptées (BFF, barrières de qualité, outils de test, Zod, Keycloak, Kysely, validation des jetons, versionnement de l'API, Expo, sessions du joueur et du MJ) ; [ADR 0018](../adr/0018-connexion-et-sessions-du-site-mj.md) : options comparées aux pratiques de l'IETF, de l'OWASP, du NIST, de GitHub et de GitLab ; ADR 0001, 0002, 0004 et 0005 abandonnées et 0003 remplacée après la refonte du 14/12/2026 ; étude comparative de la refonte à rédiger | P0 | 🟨 |
| BC01.8 | Évaluer la charge de travail | Backlog estimé (points et heures), méthode d'estimation | P0 | ⬜ |
| BC01.9 | Estimer le coût et un budget prévisionnel | Budget à partir des TJM fictifs de l'équipe et des coûts d'infrastructure | P0 | ⬜ |
| BC01.10 | Modéliser l'architecture logicielle (spécifications, sécurité, écoconception) | Diagrammes C4, UML (cas d'utilisation ✅, séquences du MVP ✅, classes), modèle de données (porté par le diagramme de classes) | P0 | 🟨 |
| BC01.11 | Proposer les décisions au client et obtenir sa validation | Support de présentation du cadrage, PV de validation | Fin P0 | ⬜ |

## BC02 — Concevoir et développer des applications logicielles (dossier et code)

| Code | Compétence (reformulée) | Preuve prévue | Phase | Statut |
| - | - | - | - | - |
| BC02.1 | Mettre en œuvre les environnements de déploiement et de test, avec suivi de la qualité et de la performance | Docker Compose local (PostgreSQL, Keycloak : [RL-002](https://github.com/BielsaG/rolliste/issues/2), [RL-038](https://github.com/BielsaG/rolliste/issues/38)), Testcontainers, SonarQube Cloud (qualité, couverture), Lighthouse CI (performance, accessibilité : [RL-024](https://github.com/BielsaG/rolliste/issues/24) ; audit du véritable accueil : [RL-058](https://github.com/BielsaG/rolliste/issues/58), [RL-065](https://github.com/BielsaG/rolliste/issues/65)) ; reste : Sentry, environnement de test hébergé | P1 | 🟨 |
| BC02.2 | Configurer l'intégration continue | [`ci.yml`](https://github.com/BielsaG/rolliste/blob/main/.github/workflows/ci.yml) : gitleaks, formatage, lint (frontières Nx comprises), typage, build, tests avec couverture, Sonar, Lighthouse ; règles de protection des branches ; [ADR 0009](../adr/0009-barrieres-de-qualite.md) | P1 | ✅ |
| BC02.3 | Concevoir un prototype selon l'ergonomie et les supports ciblés, sécurité incluse | [Wireframes des écrans clés](../cadrage/03-specifications/wireframes/README.md) (joueur mobile, MJ web) ; maquettes interactives joueur terminées (captures à venir), dont responsive pliable, profil et RGPD (mot de passe, export, suppression du compte) ; maquettes MJ restantes : Mon compte, paramètres : #42, #43 | P0 | 🟨 |
| BC02.4 | Développer un harnais de tests unitaires | Tests de `domain/` et `application/` du module identity ([RL-042](https://github.com/BielsaG/rolliste/issues/42)) ; tests de l'application joueur : connexion, session, déconnexion, stockage des jetons ([RL-011](https://github.com/BielsaG/rolliste/issues/11), [RL-014](https://github.com/BielsaG/rolliste/issues/14), [RL-018](https://github.com/BielsaG/rolliste/issues/18), [RL-055](https://github.com/BielsaG/rolliste/issues/55)) ; chiffrement, sessions, déconnexion et vérification du compte du site MJ ([RL-013](https://github.com/BielsaG/rolliste/issues/13), [RL-067](https://github.com/BielsaG/rolliste/issues/67)) ; écrans du site MJ : connexion, inscription, échec, panne et reprise ([RL-012](https://github.com/BielsaG/rolliste/issues/12), [RL-015](https://github.com/BielsaG/rolliste/issues/15)) ; couverture suivie dans Sonar (80 % au moins sur le nouveau code) ; reste : `dice-engine`, `rules-dragons` | P2 | 🟨 |
| BC02.5 | Développer le logiciel (évolutivité, sécurité, accessibilité, spécifications) | Code des modules, mesures OWASP, audit RGAA ; accessibilité déjà appliquée dans les maquettes interactives (combat MJ : actions épuisées signalées en texte et pas seulement par la couleur, boutons inactifs restant accessibles au clavier, annonces aux lecteurs d'écran — WCAG 1.4.1, 1.4.3, 4.1.2) ; module identity en Clean Architecture ([RL-010](https://github.com/BielsaG/rolliste/issues/10), [RL-042](https://github.com/BielsaG/rolliste/issues/42)) ; mesures OWASP : vérification des jetons (signature, émetteur, destinataire), requêtes paramétrées, aucun secret dans le dépôt (gitleaks) ; application joueur rangée par fonctionnalité ([RL-054](https://github.com/BielsaG/rolliste/issues/54)), connexion, inscription et session longue ([RL-011](https://github.com/BielsaG/rolliste/issues/11), [RL-014](https://github.com/BielsaG/rolliste/issues/14), [RL-018](https://github.com/BielsaG/rolliste/issues/18)), reprise après une panne de réseau ([RL-055](https://github.com/BielsaG/rolliste/issues/55)) ; inscription du MJ depuis le site ([RL-015](https://github.com/BielsaG/rolliste/issues/15)) ; site MJ ([RL-013](https://github.com/BielsaG/rolliste/issues/13)) : aucun jeton dans le navigateur, jetons chiffrés en base, cookie `HttpOnly`, `Secure` et `SameSite=Strict`, requêtes d'un autre site refusées, même adresse pour le site et l'API, sans autorisation entre sites ([RL-012](https://github.com/BielsaG/rolliste/issues/12), [RL-070](https://github.com/BielsaG/rolliste/issues/70)) ; compte revérifié toutes les 15 minutes, session fermée aussi dans Keycloak à la déconnexion, jeton d'identité non conservé ([RL-067](https://github.com/BielsaG/rolliste/issues/67)) | P2 | 🟨 |
| BC02.6 | Déployer en continu et progressivement, en vérifiant auprès des utilisateurs | Pipeline de déploiement continu, déploiement progressif (bêta-testeurs), retours | P2–P3 | ⬜ |
| BC02.7 | Élaborer le cahier de recettes | Cahier de recettes (scénarios, résultats attendus et obtenus) | P3 | ⬜ |
| BC02.8 | Élaborer un plan de correction des bogues | Plan de correction priorisé | P3 | ⬜ |
| BC02.9 | Rédiger la documentation technique d'exploitation | Manuels de déploiement, d'utilisation et de mise à jour | P3 | ⬜ |

## BC03 — Coordonner et piloter un projet de développement (oral et démonstration)

| Code | Compétence (reformulée) | Preuve prévue | Phase | Statut |
| - | - | - | - | - |
| BC03.1 | Planifier l'exécution (méthode, ordonnancement, ressources) | Choix de méthode : [méthode v1](../agile/methode.md), Scrum + Kanban, validée par la PO le 26/11/2026 ; planification de [SP-01](../agile/sprints/sprint-01.md), [SP-02](../agile/sprints/sprint-02.md) et [SP-03](../agile/sprints/sprint-03.md) (objectif, engagement en points, affectation par persona) ; roadmap à faire | P0 | 🟨 |
| BC03.2 | Piloter l'avancement avec des indicateurs | [GitHub Projects « Rolliste »](https://github.com/users/BielsaG/projects/3) (cadrage, vue Board validée le 26/11/2026), [kanban de développement n° 4](https://github.com/users/BielsaG/projects/4) (Sprint, Estimation, Priorité, statuts) ; reste : burndown, vélocité, tableau de bord | Continu | 🟨 |
| BC03.3 | Arbitrer à partir de l'analyse des écarts | Cas d'arbitrage documenté avec logigramme ; [arbitrage n°1](../agile/sprints/sprint-00-1.md) (écart de périmètre, sprint SP-00.1), [arbitrage n°2](../agile/sprints/sprint-00-1.md) (simplification du backlog), [arbitrage n°3](../agile/sprints/sprint-00-1.md) (combat hors de la fiche), [arbitrage n°4](../agile/sprints/sprint-00-1.md) (périmètre des wireframes) ; [arbitrages n° 1 à 4 de SP-01](../agile/sprints/sprint-01.md) (titre des PR, Docker, outil Expo, exception sur la PR de version) ; [arbitrages n° 1 à 3 de SP-02](../agile/sprints/sprint-02.md) (côté joueur d'abord, découpage de RL-010, versionnement de l'API) ; logigramme à faire | Continu | 🟨 |
| BC03.4 | Piloter l'équipe (handicap, multiculturel, management, communication) | Matrice d'affectation, styles managériaux, plan de communication | Continu | 🟨 |
| BC03.5 | Évaluer les besoins en compétences (recrutement, formation) | Grille de compétences, plan de développement, fiche de poste | P0 → continu | 🟨 |
| BC03.6 | Rendre compte au client | Comptes rendus, points de validation, indicateurs de satisfaction | Continu | ⬜ |
| BC03.7 | Faire la démonstration de la dernière version | Scénario de démonstration et démonstration en direct | P6 | ⬜ |

## BC04 — Maintenir l'application en condition opérationnelle (dossier)

| Code | Compétence (reformulée) | Preuve prévue | Phase | Statut |
| - | - | - | - | - |
| BC04.1 | Gérer les mises à jour des dépendances | Renovate, politique de mise à jour, évaluation des impacts | P1 → P4 | ⬜ |
| BC04.2 | Concevoir un système de supervision et d'alerte | Route de santé (Terminus : API et PostgreSQL, 503 si une dépendance est indisponible) ; reste : Sentry, sonde externe, alertes, indicateurs | P1 → P4 | 🟨 |
| BC04.3 | Consigner les anomalies | [Modèle d'issue « Anomalie »](https://github.com/BielsaG/rolliste/blob/main/.github/ISSUE_TEMPLATE/3-anomalie.yml), exemples [RL-028](https://github.com/BielsaG/rolliste/issues/28), [RL-035](https://github.com/BielsaG/rolliste/issues/35), [RL-055](https://github.com/BielsaG/rolliste/issues/55), [RL-058](https://github.com/BielsaG/rolliste/issues/58) et [RL-065](https://github.com/BielsaG/rolliste/issues/65) ; reste : processus de collecte | P3 → P4 | 🟨 |
| BC04.4 | Créer et déployer un correctif via la CI/CD | Correctifs de bout en bout : [RL-055](https://github.com/BielsaG/rolliste/issues/55) → [PR n° 63](https://github.com/BielsaG/rolliste/pull/63) → version 0.2.0 ; [RL-058](https://github.com/BielsaG/rolliste/issues/58) → [PR n° 59](https://github.com/BielsaG/rolliste/pull/59) → version 0.2.0 ; [RL-065](https://github.com/BielsaG/rolliste/issues/65) → [PR n° 68](https://github.com/BielsaG/rolliste/pull/68) → prochaine version ; reste : déploiement automatique du correctif | P4 | 🟨 |
| BC04.5 | Proposer des axes d'amélioration (indicateurs et retours) | Rapport d'amélioration argumenté | P4 | ⬜ |
| BC04.6 | Tenir un journal des versions | [CHANGELOG](https://github.com/BielsaG/rolliste/blob/main/CHANGELOG.md) produit par release-please (SemVer, Conventional Commits), versions v0.1.0 (19/12/2026) et v0.2.0 (31/12/2026) publiées | P2 → P4 | ✅ |
| BC04.7 | Collaborer avec le support | Exemple de problème résolu avec le support (réel ou fictif) | P4 | ⬜ |
