# 0011 — Validation des données : Zod

- **Statut** : Acceptée (décision de la PO le 2026-12-19)
- **Date** : 2026-12-19
- **Décideurs** : Gaiane (PO), Karim (Tech Lead), Jonas (mobile), Sarah (front web)
- **Issues** : BielsaG/rolliste#7 (configuration de l'API) ; à venir : #10 (premier corps de requête)

## Contexte

- Toute donnée qui entre doit être validée en bordure (Definition of Done) : configuration, corps et
  paramètres des requêtes de l'API, formulaires du site MJ et de l'application joueur.
- Une même règle (ex. pseudo de 2 à 32 caractères) doit être écrite **une seule fois** et partagée
  entre le front et le back, dans `libs/contracts`.
- Les descriptions OpenAPI doivent rester en français.
- Décision rattrapée : Zod valide déjà la configuration des trois applications depuis SP-01.

## Options envisagées

| Option | Avantages | Inconvénients |
| - | - | - |
| A. class-validator | Exemple historique de la documentation NestJS | Règles en décorateurs sur des classes : difficiles à partager avec React Native ; deux sources de vérité (type et règle) |
| **B. Zod 4** | Un seul schéma donne le type TypeScript, la validation et le schéma JSON ; fonctionne dans l'API, React et React Native ; pris en charge nativement par NestJS 12 ; déjà utilisé | Plus lourd que Valibot dans le paquet du front |
| C. Valibot | Très léger | Moins répandu ; une seconde bibliothèque à côté de la configuration déjà en Zod |

## Décision

**Option B : Zod 4**, intégré à NestJS **sans bibliothèque tierce**.

- Les schémas partagés vivent dans `libs/contracts` ; les schémas propres à une application restent
  dans celle-ci (ex. configuration).
- Dans l'API, la validation passe par le pipe natif `StandardSchemaValidationPipe` de NestJS 12 et
  l'option `schema` des décorateurs (`@Body`, `@Param`, `@Query`). Une requête invalide reçoit une
  erreur 400.
- La documentation OpenAPI est produite par `@nestjs/swagger` à partir des mêmes schémas (Zod 4.2
  et plus, sans réglage). Les descriptions en français s'écrivent dans les schémas
  (`.describe()` ou `.meta()`).
- Les messages d'erreur sont en français (`z.locales.fr()`).

## Conséquences

- Une seule source de vérité pour une règle : le front et l'API ne peuvent plus diverger.
- Pas de dépendance à `nestjs-zod` ou à un autre paquet communautaire, qui suivent NestJS avec
  retard.
- Les DTO Swagger écrits à la main pour `/health` (RL-007) restent tels quels : ils décrivent une
  réponse, pas une entrée.
- Le pipe natif est récent : la première route validée (RL-010) doit vérifier par un test
  d'intégration la réponse 400 et le schéma publié dans `/docs-json`.
- Coût : aucun.

## Sources

- NestJS, validation et `StandardSchemaValidationPipe` : <https://docs.nestjs.com/application/validation>
- NestJS, pipes (exemple Zod) : <https://docs.nestjs.com/pipes>
- NestJS, OpenAPI : <https://docs.nestjs.com/openapi/introduction>
- Zod, conversion en JSON Schema : <https://zod.dev/json-schema>
- Zod, métadonnées (`.describe()`, `.meta()`) : <https://zod.dev/metadata>
