# 0014 — Validation des jetons : @nestjs/authentication

- **Statut** : Acceptée (décision de la PO le 2026-12-21)
- **Date** : 2026-12-21
- **Décideurs** : Gaiane (PO), Karim (Tech Lead), Jonas (full-stack)
- **Issues** : BielsaG/rolliste#10 (RL-010), #42 (RL-042)

## Contexte

- Keycloak émet les jetons (ADR 0012). L'API ne fait que les **vérifier** : signature avec les clés
  publiques de Keycloak, émetteur, destinataire `rolliste-api`, expiration.
- Toutes les routes de l'API sont protégées par défaut, sauf `/health` et `/docs`.
- Pas d'authentification maison : l'API ne gère ni mot de passe ni session.
- Aucune des options n'est connue de l'équipe. La PO a choisi de ne pas suivre de formation
  préalable : le code est expliqué au fil de RL-010.

## Options envisagées

| Option | Avantages | Inconvénients |
| - | - | - |
| **A. `@nestjs/authentication`** | Paquet officiel de NestJS 12 (licence MIT), sans dépendance ; garde globale, `@Public()`, `@CurrentUser()` ; vérifie les jetons d'un émetteur externe par ses clés publiques, émetteur et destinataire obligatoires | Version 1.0.0 du 2026-12-04 : peu de recul ; il sait aussi gérer la connexion elle-même, inutile ici |
| B. Passport (`@nestjs/passport`, `passport-jwt`, `jwks-rsa`) | Méthode historique de la documentation NestJS, très répandue | Trois ou quatre paquets, dont des paquets communautaires |
| C. `jose` et une garde écrite par l'équipe | Bibliothèque de référence pour les jetons, très légère | Code de sécurité à écrire et à maintenir nous-mêmes |

## Décision

**Option A : `@nestjs/authentication`**, utilisé seulement pour vérifier les jetons de Keycloak.

- Les clés publiques sont lues à l'adresse JWKS du realm `rolliste` ; l'émetteur attendu est
  l'adresse du realm, le destinataire `rolliste-api`. Seuls les algorithmes asymétriques sont
  acceptés (RS256, ES256).
- La garde globale protège toutes les routes ; `/health` est marqué `@Public()`. Un test vérifie que
  `/docs` reste accessible sans jeton.
- Le contrôleur reçoit l'utilisateur connecté par `@CurrentUser()`.
- L'adresse du realm vient de la configuration de l'API, validée par Zod. Aucun secret n'est
  nécessaire : la vérification n'utilise que des clés publiques.

## Conséquences

- **Coût** : aucun.
- Les clés de Keycloak sont gardées en cache (10 minutes par défaut) ; un changement de clé est pris
  en compte sans redémarrer l'API.
- L'adresse JWKS doit être en `https`, sauf sur `localhost` : le Keycloak de développement convient,
  la production devra être en `https`.
- Tests : jetons signés avec une clé de test, sans conteneur Keycloak ; le vrai Keycloak sert dans
  les tests de bout en bout (Playwright).
- Les mises à jour du paquet sont suivies par Renovate. En cas de défaut bloquant, l'option C prend
  le relais sans changer les contrôleurs (même garde, mêmes décorateurs).
- Les rôles du jeu (MJ, joueur) restent gérés par l'API, dans sa base (ADR 0012).

## Sources

- NestJS, authentification (`@nestjs/authentication`) : <https://docs.nestjs.com/security/authentication>
- Dépôt du paquet : <https://github.com/nestjs/authentication>
- NestJS, recette Passport : <https://docs.nestjs.com/recipes/passport>
- jose : <https://github.com/panva/jose>
