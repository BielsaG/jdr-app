# API — fonctionnement technique

Code : [`apps/api`](https://github.com/BielsaG/rolliste/tree/main/apps/api) et
[`libs/backend/`](https://github.com/BielsaG/rolliste/tree/main/libs/backend) du dépôt rolliste.

## Modules métier

L'API est un monolithe modulaire : `apps/api` assemble les modules métier de `libs/backend/`
(`identity` aujourd'hui ; `character`, `play`, `content` ensuite).

Chaque module suit la Clean Architecture :

| Dossier | Contenu |
| - | - |
| `domain/` | entités, value objects, interfaces (repositories…) ; aucun import de framework |
| `application/` | cas d'usage ; ne dépend que de `domain/` |
| `infrastructure/` | implémentations techniques : repositories Kysely, migrations, clients externes |
| `presentation/http/` | contrôleurs REST |
| `presentation/http/dto/` | formats des requêtes et des réponses (OpenAPI) |

- Les dépendances pointent vers l'intérieur : `presentation` et `infrastructure` → `application`
  → `domain`.
- Le module NestJS de chaque bibliothèque relie les interfaces du domaine à leurs
  implémentations ; les cas d'usage restent sans décorateur NestJS.
- Un dossier n'est créé que lorsqu'il reçoit un premier fichier.

## Base de données ([ADR 0013](../adr/0013-acces-donnees-kysely.md))

- Requêtes Kysely ; `snake_case` en base, `camelCase` en TypeScript (`CamelCasePlugin`).
- **Un schéma PostgreSQL par module**, sans jointure entre schémas. Les connexions (`Pool`)
  appartiennent à l'API, qui les transmet aux modules (`IdentityModule.registerAsync`).
- **Migrations** : écrites à la main (`up` / `down`) dans `infrastructure/persistence/migrations/`
  de chaque module, nommées par horodatage (`AAAAMMJJ-HHMM-description.ts`) et déclarées dans la
  liste du module (`identity-migrations.ts`) : l'API compilée ne lit pas de dossier. Le suivi est
  rangé dans le schéma du module (`identity.kysely_migration`).
- `npm run db:migrate` applique les migrations de tous les modules sans démarrer l'API (point
  d'entrée `apps/api/src/migrate.ts`). En production, on migre une fois avant de lancer les
  instances.

## Authentification ([ADR 0014](../adr/0014-validation-des-jetons.md))

- Toutes les routes exigent un jeton Keycloak (`Authorization: Bearer …`), sauf la sonde de santé
  et la documentation OpenAPI. Une route publique est marquée `@Public()`.
- L'API vérifie la signature avec les clés publiques du realm, l'émetteur, le destinataire
  `rolliste-api` et l'expiration ; sinon elle répond 401.
- Le contrôleur reçoit le joueur connecté (`sub` et `pseudo` du jeton) par `@CurrentUser()`.

## Versionnement ([ADR 0015](../adr/0015-versionnement-api.md))

Toutes les routes sont sous `/api/v1`. Une version 2 n'est créée que pour un changement
incompatible (`@Version('2')` sur la route concernée).

## Module `identity` : profil et tag

- Le profil local (`identity.profile`) est créé à la première visite (`GET /api/v1/me`), à partir
  du jeton.
- **Tag**, comme un BattleTag : 4 chiffres (1000 à 9999) tirés au hasard, uniques pour un même
  pseudo **sans tenir compte des majuscules** (index unique sur `lower(pseudo), tag`).
- Nouveau tag quand le pseudo change dans Keycloak, sauf si seules les majuscules changent.
- Tag déjà pris : nouveau tirage, 20 au plus ; au-delà, l'API répond 409.
- `GET /api/v1/me` renvoie le pseudo, le tag et le nom affiché (`Gandalf#4821`), calculé et non
  stocké.
