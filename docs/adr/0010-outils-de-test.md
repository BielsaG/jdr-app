# 0010 — Tests unitaires et d'intégration : Vitest, et Jest pour le mobile

- **Statut** : Acceptée (décision de la PO le 2026-12-19)
- **Date** : 2026-12-19
- **Décideurs** : Gaiane (PO), Karim (Tech Lead), Jonas (mobile), Sarah (front web), Paul (QA)
- **Issues** : BielsaG/rolliste#7 (API), #8 (mobile), #9 (site web)

## Contexte

- Le monorepo contient trois applications aux outils différents : l'API (NestJS 12), le site MJ
  (React + Vite) et l'application joueur (Expo).
- NestJS 12 et `@nestjs/terminus` ne sont publiés qu'en modules ES.
- Le site MJ lit sa configuration par `import.meta.env` (variables `VITE_…`).
- Expo ne documente qu'un seul outil de test : Jest, avec le préréglage `jest-expo`.
- Un outil unique serait plus simple à retenir pour une développeuse seule.
- Décision rattrapée : les trois applications sont déjà testées ainsi depuis SP-01.

## Options envisagées

| Option | Avantages | Inconvénients |
| - | - | - |
| A. Jest partout | Un seul outil | Mode ES de Jest encore expérimental (API) ; `import.meta.env` non compris et configuration de Vite à dupliquer (site) |
| B. Vitest partout | Un seul outil ; rapide | Non pris en charge par Expo |
| **C. Vitest partout, sauf Jest pour le mobile** | Chaque application suit l'outil recommandé par son framework | Deux outils à connaître |

## Décision

**Option C.**

| Application | Outil | Complément |
| - | - | - |
| API | Vitest + `unplugin-swc` (décorateurs de NestJS) | Testcontainers (PostgreSQL) et supertest pour l'intégration |
| Site MJ | Vitest (même configuration que Vite) | Testing Library |
| Application joueur | Jest + `jest-expo` | React Native Testing Library |
| Bibliothèques `libs/` (à venir) | Vitest | — |

## Conséquences

- Vitest reprend l'API de Jest (`describe`, `it`, `expect`, simulations) : les tests s'écrivent
  presque de la même façon partout.
- Une seule commande lance tous les tests : `nx run-many -t test`. La CI les lance par
  `nx affected -t test`.
- La couverture est produite au format lcov par les deux outils, puis contrôlée par SonarQube Cloud
  (voir [ADR 0009](0009-barrieres-de-qualite.md)).
- Les tests de bout en bout (Playwright) feront l'objet d'une décision à part, avec le premier
  parcours testé.
- Si Expo prend un jour en charge Vitest, l'option B pourra être réexaminée.

## Sources

- Expo, tests unitaires avec Jest : <https://docs.expo.dev/develop/unit-testing/>
- Expo, simulation des appels natifs : <https://docs.expo.dev/modules/mocking/>
- Jest, modules ECMAScript (expérimental) : <https://jestjs.io/docs/ecmascript-modules>
- Vitest, fonctionnalités et compatibilité avec Jest : <https://vitest.dev/guide/features>
