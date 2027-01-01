# Architecture Decision Records (ADR)

Chaque décision structurante du projet est consignée dans une ADR courte, numérotée et jamais
supprimée. Une décision remplacée passe au statut « Remplacée par NNNN ».

**14/12/2026** : l'architecture est repensée de zéro. Les ADR 0001, 0002, 0004 et 0005 sont
abandonnées ; de nouvelles ADR les remplaceront. Voir
[docs/archives/cadrage-initial-2026-11/](../archives/cadrage-initial-2026-11/README.md).

## Index

| N° | Titre | Statut | Date |
| - | - | - | - |
| [0001](0001-monolithe-modulaire.md) | Monolithe modulaire prêt pour les microservices | **Abandonnée** (2026-12-14) | 2026-11-26 |
| [0002](0002-front-expo-nextjs.md) | Front : Expo (joueurs) et Next.js (MJ) | **Abandonnée** (2026-12-14) | 2026-11-26 |
| [0003](0003-orm-prisma.md) | ORM : Prisma | **Remplacée par 0013** | 2026-11-26 |
| [0004](0004-hebergement-gratuit.md) | Hébergement sur offres gratuites | **Abandonnée** (2026-12-14) | 2026-11-26 |
| [0005](0005-authentification-maison.md) | Authentification maison | **Abandonnée** (2026-12-14), remplacée par 0012 | 2026-11-26 |
| [0006](0006-licence-du-code.md) | Licence du code | **Proposée** | 2026-11-20 |
| [0007](0007-icones-lucide.md) | Bibliothèque d'icônes : Lucide | **Acceptée** | 2026-11-27 |
| [0008](0008-session-web-bff.md) | Session du site MJ : BFF (backend for frontend) | **Acceptée** | 2026-12-16 |
| [0009](0009-barrieres-de-qualite.md) | Barrières de qualité avant fusion | **Acceptée** | 2026-12-19 |
| [0010](0010-outils-de-test.md) | Tests unitaires et d'intégration : Vitest, et Jest pour le mobile | **Acceptée** | 2026-12-19 |
| [0011](0011-validation-zod.md) | Validation des données : Zod | **Acceptée** | 2026-12-19 |
| [0012](0012-fournisseur-identite-keycloak.md) | Fournisseur d'identité : Keycloak | **Acceptée** | 2026-12-19 |
| [0013](0013-acces-donnees-kysely.md) | Accès aux données : Kysely | **Acceptée** | 2026-12-21 |
| [0014](0014-validation-des-jetons.md) | Validation des jetons : @nestjs/authentication | **Acceptée** | 2026-12-21 |
| [0015](0015-versionnement-api.md) | Versionnement de l'API : préfixe `/api/v1` | **Acceptée** | 2026-12-22 |
| [0016](0016-application-joueur-expo.md) | Application joueur : Expo, avec un APK de développement | **Acceptée** | 2026-12-27 |
| [0017](0017-session-longue-joueur.md) | Session du joueur : session longue Keycloak | **Acceptée** | 2026-12-27 |
| [0018](0018-connexion-et-sessions-du-site-mj.md) | Connexion et sessions du site MJ : `@nestjs/authentication`, jetons chiffrés | **Acceptée** | 2027-01-01 |
| [0019](0019-theme-des-pages-de-connexion.md) | Pages de connexion aux couleurs de Rolliste : thème Keycloak en CSS | Acceptée | 2027-01-01 |

## Modèle

```markdown
# NNNN — Titre

- **Statut** : Proposée | Acceptée | Remplacée par NNNN | Abandonnée
- **Date** : AAAA-MM-JJ
- **Décideurs** : personas concernés
- **Issue** : #n

## Contexte
Le problème, les contraintes, ce qui force à décider.

## Options envisagées
| Option | Avantages | Inconvénients |

## Décision
L'option retenue, en une phrase, puis la justification.

## Conséquences
Ce qui devient plus facile, plus difficile, et les actions qui en découlent.
```
