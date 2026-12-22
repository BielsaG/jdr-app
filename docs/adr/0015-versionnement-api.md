# 0015 — Versionnement de l'API : préfixe `/api/v1`

- **Statut** : Acceptée (décision de la PO le 2026-12-22)
- **Date** : 2026-12-22
- **Décideurs** : Gaiane (PO), Karim (Tech Lead)
- **Issue** : BielsaG/rolliste#45 (RL-045)

## Contexte

- L'API sert l'application joueur (Expo), le site MJ, puis d'autres clients après la V1 (joueur sur
  PC, Discord).
- Une application mobile installée n'est pas mise à jour le jour même : une ancienne version doit
  pouvoir appeler l'API après un changement incompatible.
- Les routes sont aujourd'hui à la racine (`/health`, `/me`, `/docs`), sans version.
- L'exploitation prévoit d'imposer une version minimale d'application (CLAUDE.md, BC04).

## Options envisagées

| Option | Exemple | Avantages | Inconvénients |
| - | - | - | - |
| **A. Version dans l'URL** | `/api/v1/me` | La plus répandue ; visible dans les journaux et les outils (Bruno, Swagger) ; prise en charge native par NestJS | Les adresses changent quand une version change |
| B. En-tête dédié | `Accept-Version: 1` | Adresses stables | Version invisible dans l'URL ; plus difficile à tester et à déboguer |
| C. Type de média | `Accept: application/vnd.rolliste.v1+json` | Le plus rigoureux du point de vue HTTP | Lourd pour les clients ; peu courant |
| D. Pas de version | `/me` | Rien à faire | Aucun moyen de faire coexister deux formats de réponse |

## Décision

**Option A** : préfixe global `api` et versionnement par l'URL de NestJS, version 1 par défaut.

- **Toutes** les routes sont sous `/api/v1`, y compris la sonde de santé (`/api/v1/health`) et la
  documentation OpenAPI (`/api/v1/docs`, JSON sur `/api/v1/docs-json`). Décision de la PO.
- Une nouvelle version n'est créée que pour un **changement incompatible** : champ retiré ou
  renommé, type ou sens modifié, route supprimée. Un ajout (nouveau champ, nouvelle route) reste
  dans la version en cours.
- Une version n'est retirée que lorsque la version minimale imposée des applications ne l'utilise
  plus.

## Conséquences

- **Coût** : aucun ; quelques lignes de configuration dans `apps/api`.
- Les clients appellent `/api/v1/…` : requêtes Bruno, puis application joueur et site MJ.
- La future sonde de l'hébergeur visera `/api/v1/health`.
- À l'arrivée d'une version 2, la documentation OpenAPI sera publiée par version.

## Sources

- NestJS, versionnement : <https://docs.nestjs.com/techniques/versioning>
- NestJS, préfixe global : <https://docs.nestjs.com/faq/global-prefix>
- Google, AIP-185 (version majeure dans le chemin de l'URL) : <https://google.aip.dev/185>
