<p align="center">
  <img src="docs/brand/logo-rolliste.svg" alt="Rolliste" width="420">
</p>

<p align="center">
  <strong>L'application compagnon des parties de jeu de rôle autour d'une vraie table.</strong>
</p>

<p align="center">
  <em>Statut : développement de la V1 · sprint 2 en cours · version 0.1.0</em>
</p>

---

## Présentation

**Rolliste** accompagne les parties de jeu de rôle sur table **en présentiel**. Le jeu reste autour
de la table ; l'application s'occupe des chiffres.

- **Joueurs, sur smartphone** : leur fiche de personnage (calculée automatiquement), leurs lancers
  de dés, et des notifications quand le meneur agit sur leur personnage.
- **Meneur de jeu, sur ordinateur ou tablette** : une vue d'ensemble de la table (joueurs, ennemis,
  combat), avec la main sur **tous** les résultats.

> **Principe n°1 : le MJ a toujours le dernier mot.** L'application calcule et propose ; le meneur
> valide, maquille ou modifie. Aucune règle ne bloque l'improvisation.

L'application est pensée pour les règles de **DRAGONS** (compatibles 5e).

## Contexte

Ce projet sert de support à la certification **RNCP39583 — Expert en développement logiciel**
(niveau 7). Il simule un projet mené par une agence fictive, *Forge & Pixel*, pour une cliente
fictive, l'association *La Guilde du Dé*.

## Fonctionnalités visées (MVP)

| Domaine | Fonctionnalités |
| - | - |
| Compte | Inscription, connexion, réinitialisation du mot de passe, suppression du compte |
| Personnages | Création, fiche calculée automatiquement, conservation d'une partie à l'autre |
| Parties | Création d'une partie, invitation par code, ouverture de la séance du jour par le MJ |
| Jeu | Lancers de dés, verdict du MJ en temps réel, modification libre des fiches par le MJ |
| Combat | Initiative, tours, points de vie et états des ennemis et des PJ |

Le détail et les priorités sont dans le [cahier des charges](docs/cadrage/cahier-des-charges.md) et
les [user stories](docs/cadrage/03-specifications/userStories.md).

## Architecture et technologies

| Couche | Choix |
| - | - |
| Application joueur | **Expo** (React Native), livrée en APK Android et en version navigateur |
| Interface MJ | **React + Vite**, TanStack Router et TanStack Query |
| API | **NestJS**, monolithe modulaire découpé par contexte métier, Clean Architecture ; routes versionnées (`/api/v1`) |
| Authentification | **Keycloak** (OpenID Connect, code + PKCE) |
| Temps réel | WebSocket (Socket.IO) |
| Données | **PostgreSQL** (un schéma par module) avec **Kysely** |
| Documentation de l'API | OpenAPI (Swagger) |
| Organisation du code | Monorepo **Nx**, TypeScript strict |
| Qualité | GitHub Actions, SonarQube Cloud, Lighthouse CI |
| Hébergement | À définir |

L'architecture a été repensée le 14/12/2026 (ancien cadrage dans
[docs/archives/](docs/archives/cadrage-initial-2026-11/README.md)). Les décisions sont consignées
dans les [ADR](docs/adr/README.md).

## Organisation des dépôts

- **jdr-app** (ce dépôt) : la documentation.
- **[rolliste](https://github.com/BielsaG/rolliste)** : le code (applications `apps/`,
  bibliothèques `libs/`).

```
docs/
  adr/           # décisions d'architecture
  architecture/  # fonctionnement technique (API, Keycloak)
  agile/         # équipe, méthode de travail, sprints
  archives/      # documents gelés (cadrage initial)
  brand/         # logo et charte graphique
  cadrage/       # cahier des charges, besoins, spécifications, diagrammes UML
  rncp/          # correspondance entre compétences et preuves
```

## Documentation

| Document | Contenu |
| - | - |
| [Cahier des charges](docs/cadrage/cahier-des-charges.md) | Besoins, contraintes, architecture, planning |
| [Plan de cadrage](docs/cadrage/README.md) | Étapes, livrables et avancement de la phase P0 |
| [Spécifications](docs/cadrage/03-specifications/README.md) | User stories, diagrammes de cas d'utilisation |
| [Décisions d'architecture](docs/adr/README.md) | ADR : contexte, options, décision, conséquences |
| [Architecture](docs/architecture/) | Fonctionnement technique : [API](docs/architecture/api.md), [Keycloak](docs/architecture/keycloak.md) |
| [Équipe](docs/agile/equipe.md) | Composition, compétences, responsabilités |
| [Méthode](docs/agile/methode.md) | Scrum, tableau Kanban, flux Git, Definitions of Ready et Done, indicateurs |
| [Sprints](docs/agile/sprints/) | Planification, arbitrages, revues et rétrospectives |
| [Matrice RNCP](docs/rncp/matrice-RNCP39583.md) | Suivi des preuves pour les 34 compétences |

## Suivi du projet

- **Développement** : [kanban « Rolliste — Développement »](https://github.com/users/BielsaG/projects/4)
  (tickets `RL-XXX`, sprints de 2 semaines).
- **Cadrage** : [GitHub Projects « Rolliste »](https://github.com/users/BielsaG/projects/3).
- **Branches, commits et versions** : voir la [méthode](docs/agile/methode.md) (§6).
- **Langues** : code en anglais ; documentation, commentaires de code, commits, issues et PR en
  français.

## Démarrage

L'installation et le lancement en local sont décrits dans le
[README du dépôt rolliste](https://github.com/BielsaG/rolliste#readme).

## Mentions

- *Rolliste* est un projet **non officiel et non commercial**. Il n'est **pas affilié à Studio
  Agate**. DRAGONS est une marque de Studio Agate, et tous les droits sur l'univers et ses contenus
  lui appartiennent.
- En attendant la réponse de Studio Agate, les données de jeu du dépôt sont **inventées** et
  compatibles avec les mécaniques 5e.
- Licence du code : à définir ([ADR 0006](docs/adr/0006-licence-du-code.md), proposée).

---

<details>
<summary>English summary</summary>

**Rolliste** is a companion app for in-person tabletop role-playing games. Players use their phone
as a character sheet and dice roller; the game master runs the table from a laptop or tablet and
always has the final say on every result. Built with Expo, React, NestJS, Keycloak and PostgreSQL,
as a certification project (RNCP39583, *Expert en développement logiciel*). Version 1 is in
development; the code lives in the [rolliste](https://github.com/BielsaG/rolliste) repository.
Unofficial, non-commercial, not affiliated with Studio Agate.

</details>
