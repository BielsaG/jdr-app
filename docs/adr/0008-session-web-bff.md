# 0008 — Session du site MJ : BFF (backend for frontend)

- **Statut** : Acceptée (décision de la PO le 2026-12-16)
- **Date** : 2026-12-16
- **Décideurs** : Gaiane (PO), Karim (Tech Lead), Sarah (front web)
- **Issues** : BielsaG/rolliste#13 (BFF) ; liées : #3, #12, #17, #19

## Contexte

- Le site MJ est une application **React (Vite)** qui se connecte par **Keycloak** (OIDC, code +
  PKCE).
- Un jeton gardé dans le navigateur (`localStorage`, `sessionStorage`) peut être volé par une faille
  XSS.
- Un jeton gardé seulement **en mémoire** disparaît à chaque rechargement de la page : le MJ
  devrait se reconnecter.
- Le **renouvellement silencieux** par Keycloak (iframe cachée) dépend des cookies tiers, bloqués
  par certains navigateurs (Safari, mode strict de Firefox).
- L'application joueur (Expo) n'est pas concernée : elle garde ses jetons dans le stockage sécurisé
  du téléphone.

## Options envisagées

| Option | Avantages | Inconvénients |
| - | - | - |
| A. Jetons dans le navigateur + renouvellement silencieux | Simple ; rien à ajouter côté API | Jetons exposés au XSS ; renouvellement bloqué par certains navigateurs |
| **B. BFF dans l'API NestJS** | Aucun jeton dans le navigateur ; cookie `HttpOnly` ; méthode recommandée par l'IETF (« OAuth 2.0 for Browser-Based Applications ») ; pas de nouveau service à déployer | Plus de travail dans l'API (session, CSRF, renouvellement) ; deux modes d'accès à gérer |
| C. BFF dans un service à part | Sépare bien les rôles | Un service de plus à déployer et à surveiller, sans besoin mesuré (contraire au monolithe modulaire) |

## Décision

**Option B : BFF dans l'API NestJS**, dans le module `identity`.

- Routes `/auth/login` (avec `?mode=register` pour ouvrir l'inscription), `/auth/callback` et
  `/auth/logout` (en POST).
- Jetons gardés côté serveur, dans une table de session du schéma `identity` ; l'API renouvelle
  elle-même le jeton d'accès.
- Cookie de session `HttpOnly`, `Secure`, `SameSite=Lax`, et jeton anti-CSRF sur les requêtes qui
  modifient des données.

## Conséquences

- Le client Keycloak `rolliste-web` devient **confidentiel** (PKCE + secret). Le secret passe par une
  variable d'environnement, jamais dans le dépôt.
- Les routes protégées de l'API acceptent **deux modes d'accès** : le jeton du mobile (en-tête
  `Authorization`) ou le cookie de session du site.
- Le site MJ ne fait que réagir : 401 → retour à l'accueil (« Votre session a expiré »).
- Coût : environ 2 points de plus sur SP-02 ; aucun coût en argent.
- Le mode par cookie pourra resservir plus tard (joueur sur PC, Activité Discord).
- Avec plusieurs instances de l'API, la table de session pourra être remplacée par Redis.
- La vérification de l'e-mail à l'inscription (message neutre contre l'énumération des comptes) est
  repoussée après la V1 : elle demande un serveur d'envoi d'e-mails.
