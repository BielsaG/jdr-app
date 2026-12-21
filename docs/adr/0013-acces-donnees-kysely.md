# 0013 — Accès aux données : Kysely

- **Statut** : Acceptée (décision de la PO le 2026-12-21, après formation et exercices pratiques)
- **Date** : 2026-12-21
- **Décideurs** : Gaiane (PO), Karim (Tech Lead)
- **Issues** : BielsaG/rolliste#10 (premier repository : profil local)
- **Remplace** : [ADR 0003](0003-orm-prisma.md) (ORM Prisma, restée au statut Proposée)

## Contexte

- PostgreSQL, **un schéma par module**, aucune jointure entre schémas.
- Fiche de personnage en **JSONB** (avec `systemId` et `schemaVersion`).
- **Event sourcing** dans `play` : table d'événements en ajout seul, table outbox, écriture des deux
  dans une même transaction.
- **Verrouillage optimiste** sur les commandes (colonne `version`).
- Clean Architecture : le domaine ne dépend d'aucun outil de base de données.
- Position de la PO : un ORM convient aux requêtes simples mais gêne dès qu'il faut des requêtes sur
  mesure. L'équipe connaît Prisma, Sequelize, TypeORM et le SQL brut ; Kysely était nouveau et a fait
  l'objet d'une formation (cours, 5 exercices, interrogation) avant la décision.

## Options envisagées

| Option | Avantages | Inconvénients |
| - | - | - |
| A. Prisma | Connu de l'équipe ; client typé généré | Langage de schéma propre ; JSONB et event sourcing poussent vers le SQL brut |
| B. TypeORM / Sequelize | Connus de l'équipe | Entités à décorateurs couplées à l'ORM (contraire à la Clean Architecture) ; typage des requêtes complexes faible |
| C. Drizzle | Léger, proche du SQL | Reste un ORM ; nouveau pour l'équipe |
| **D. Kysely** | On écrit du SQL, typé par TypeScript ; aucune magie ; JSONB, transactions et `ON CONFLICT` sans détour ; migrations incluses | Plus de code pour les opérations simples ; nouveau pour l'équipe (formation faite) |
| E. SQL brut avec `pg` | Connu ; contrôle total | Aucun typage : erreurs découvertes à l'exécution |

## Décision

**Option D : Kysely**, avec le pilote `pg`.

- Kysely n'est utilisé que dans `infrastructure/`, dans des repositories qui implémentent les ports
  du domaine.
- Chaque module travaille dans son schéma (`db.withSchema('identity')`) et possède ses propres
  migrations, enregistrées dans son schéma (option `migrationTableSchema` du `Migrator`).
- Les migrations sont écrites à la main en TypeScript (`up` / `down`), indépendantes du code de
  l'application (`Kysely<unknown>`), et lancées par le `Migrator` de Kysely.
- Les types des tables sont écrits à la main, à côté des migrations du module. La génération
  automatique pourra être réexaminée si les schémas grossissent.
- Les requêtes non couvertes par Kysely passent par le gabarit `sql`, toujours paramétré ;
  `sql.raw` est interdit sur une valeur venant de l'extérieur.

## Conséquences

- Les tests d'intégration des repositories tournent sur PostgreSQL avec Testcontainers.
- **Nommage** (complément du 2026-12-21, RL-042) : `snake_case` en base, `camelCase` en
  TypeScript, avec le greffon `CamelCasePlugin` de Kysely et l'option
  `maintainNestedObjectKeys: true`, pour que les clés des objets JSON (fiches en JSONB) ne soient
  pas converties. Les migrations (`Kysely<unknown>`, sans greffon) et le gabarit `sql` écrivent les
  noms en `snake_case`.
- Les règles apprises en formation s'appliquent en revue : `trx` et jamais `db` dans une
  transaction ; `numUpdatedRows` comparé à `0n` ; aucune jointure entre modules.
- Coût : aucun.

## Sources

- Kysely, options du greffon `CamelCasePlugin` :
  <https://kysely-org.github.io/kysely-apidoc/interfaces/CamelCasePluginOptions.html>
- Kysely, démarrage : <https://kysely.dev/docs/getting-started>
- Kysely, migrations : <https://kysely.dev/docs/migrations>
- Kysely, types de données : <https://kysely.dev/docs/recipes/data-types>
- Kysely face à TypeORM : <https://kysely.dev/docs/comparisons/kysely-vs-typeorm>
- Constructeur de requêtes ou ORM : <https://kysely.dev/docs/comparisons/query-builder-vs-orm>
