# Sprint SP-01 — du 15/12/2026 au 19/12/2026

> Phase de développement, premier sprint. Méthode : [methode.md](../methode.md).
> Tableau : [GitHub Projects « Rolliste — Développement »](https://github.com/users/BielsaG/projects/4),
> filtre `sprint:"SP-01"`. Code : dépôt [BielsaG/rolliste](https://github.com/BielsaG/rolliste).

## Planification (15/12/2026)

**Participants** : Gaiane (PO), Karim (Tech Lead), Jonas (en anglais), Sarah, Paul (facilitateur).

**Objectif de sprint** (revu le 15/12/2026) : *le socle est prêt : les trois applications démarrent
en local avec leurs services, chaque PR est vérifiée par la CI et chaque fusion sur `main` produit
une version.*

**Périmètre** :

| Ticket | Livrable | Persona | Points |
| - | - | - | - |
| RL-001 | Initialisation du monorepo Nx | Karim | 3 |
| RL-002 | Environnement local (PostgreSQL et Keycloak) | Karim | 2 |
| RL-003 | Configuration de Keycloak | Karim | 3 |
| RL-004 | Intégration continue | Karim | 3 |
| RL-005 | Règles du dépôt GitHub | Karim | 3 |
| RL-006 | Gestion des versions | Karim | 2 |
| RL-007 | Squelette de l'API | Karim | 3 |
| RL-008 | Squelette de l'application joueur | Jonas | 3 |
| RL-009 | Squelette du site MJ | Sarah | 2 |
| | **Engagement initial** | | **24** |
| RL-023 | Analyse de la qualité du code (SonarQube Cloud) — ajouté le 17/12 | Karim | 3 |
| RL-028 | Anomalie : fermeture automatique des tickets — ajoutée le 18/12 | Karim | 1 |
| RL-035 | Anomalie : Sonar bloque la fusion du sprint dans `main` — ajoutée le 19/12 | Karim | 2 |
| | **Total réalisé** | | **30** |

**Risque identifié** : sprint très chargé en outillage (CI/CD), domaine que la PO découvre. Parade :
chaque outil est expliqué et vérifié par la PO avant le commit.

## Journal

| Date | Fait | À faire | Blocages |
| - | - | - | - |
| 16/12/2026 | RL-001 monorepo Nx (TypeScript strict, ESLint, Prettier) ; RL-002 PostgreSQL 18 et Keycloak dans Docker ; RL-003 realm Keycloak (mot de passe conforme à la CNIL, pseudo sans prénom ni nom) | Intégration continue | Script d'initialisation de base refusé par la PO : base dédiée à Keycloak à la place |
| 17/12/2026 | RL-004 CI (secrets, qualité, build, tests). Demande de la PO : barrières de qualité bloquantes → RL-023 (Sonar) ajouté au sprint, RL-024 (Lighthouse) au backlog | Sonar et règles du dépôt | — |
| 18/12/2026 | RL-023 Sonar (barrière en échec, puis verte une fois les actions GitHub figées) ; règles de protection : fusion bloquée tant que la CI est rouge ; RL-005 modèles d'issue et de PR | Gestion des versions | Ticket non fermé à la fusion → anomalie RL-028, corrigée le jour même |
| 19/12/2026 | RL-006 release-please ; RL-007 API (`/health`, OpenAPI en français) ; RL-008 application Expo validée sur téléphone ; RL-009 site MJ ; RL-035 (CI sécurisée, Sonar limité aux PR et à `main`) ; fusion dans `main` et **version 0.1.0 publiée**. **Objectif atteint** | — | Téléphone non relié au Wi-Fi lors du premier essai Expo ; Sonar refuse la fusion du sprint (note de sécurité C sur la CI) → anomalie RL-035 |

### Arbitrage n°1 — Contrôle du titre des PR retiré (19/12/2026)

Un contrôle automatique du format du titre des PR avait été ajouté avec RL-006. La PO le juge trop
complexe pour son niveau en CI/CD : il ne bloque plus la fusion. La CI garde un contrôle
« classique » (secrets, qualité, build, tests, Sonar).

### Arbitrage n°2 — Docker séparé du lancement des applications (19/12/2026)

Les services Docker et les applications se lancent séparément, selon la pratique courante en
entreprise. Une commande unique `npm run dev` enchaîne les deux pour le développement. Pas de sonde
de santé en CI (déjà couverte par les tests d'intégration) ; un test après déploiement est prévu
avec le déploiement continu.

### Arbitrage n°3 — Outil officiel d'Expo plutôt que le générateur Nx (19/12/2026)

Le générateur Nx installe au mieux Expo SDK 56, alors qu'Expo Go ne lance que la dernière version
(SDK 58). L'application joueur est générée avec `create-expo-app` et se lance directement avec
Expo ; Nx garde les tests, le lint et la CI.

### Arbitrage n°4 — Exception unique sur la PR de version (19/12/2026)

Le fichier `.prettierignore` (CHANGELOG et manifeste de release-please) a été ajouté directement
dans la PR de version 0.1.0, sans ticket, et le CHANGELOG a été nettoyé à la main (RL-001 en
double, « init commit »). Désormais, toute modification passe par un ticket et la branche de
sprint. Reste à régler : le commit de fusion du sprint réapparaîtra dans chaque CHANGELOG.

## Revue (19/12/2026)

**Démonstration** : l'API répond sur `/health` et présente sa documentation OpenAPI en français ;
l'application joueur s'ouvre sur un téléphone Android (Expo Go) ; le site MJ s'ouvre dans le
navigateur ; une PR dont un contrôle échoue ne peut pas être fusionnée ; la version 0.1.0 est publiée avec son
CHANGELOG en français.

**Points à faire valider par la cliente** (règles proposées le 14/12/2026) :

- un personnage n'est engagé que dans une seule partie active à la fois ;
- une modification du MJ ne vaut que dans sa partie ;
- deux joueurs peuvent avoir le même pseudo : un numéro (`Pseudo#1234`) les distingue.

**Retours de la cliente** : *à compléter par Gaiane, dans le rôle de Marion Leclerc.*

## Rétrospective (19/12/2026)

| Continuer | Arrêter | Commencer |
| - | - | - |
| **Karim** : CI bloquante et Sonar dès le premier sprint ; ils ont relevé cinq vrais problèmes (actions non figées, fuite d'information par `/health`, couverture mal attribuée, faux secret, adresse en `http`) | **Gaiane** : empiler de l'outillage non demandé (contrôle du titre des PR, modèles d'issue non expliqués) | **Gaiane** : expliquer chaque outil de CI/CD en trois lignes et le faire valider avant de l'ajouter |
| **Paul** : vérification par la PO de chaque scénario Gherkin sur la vraie application avant le commit | **Karim** : les commentaires qui répètent le code (l'un d'eux a été pris pour un secret par Sonar) | **Karim** : rédiger les ADR au fil de l'eau (cinq en retard : BFF, barrières de qualité, Vitest, Zod, accès aux données) |
| **Jonas** : préférer l'outil officiel quand le générateur Nx est en retard | **Paul** : mettre des valeurs personnelles dans `.env.example`, le modèle partagé | **Jonas** : tester tôt sur un vrai téléphone (réseau, pare-feu) |
| **Tous** : citer les sources officielles de chaque choix | | **Sarah** : contrôler l'accessibilité automatiquement (Lighthouse, RL-024) |

**Action d'amélioration retenue pour le sprint SP-02** : rattraper les ADR en retard avant de
commencer le code de SP-02.

---

*Summary for Jonas (EN): Sprint SP-01 goal "the foundation is ready" is met: 30 points delivered
(24 committed, plus SonarQube and two bug fixes). Version 0.1.0 released. The API, the Expo player app and the GM web app run
locally; every PR is blocked until CI and the Sonar quality gate pass. Retrospective action for
SP-02: write the overdue ADRs before coding. Keep testing on a real phone early.*
