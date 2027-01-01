# 0018 — Connexion et sessions du site MJ : @nestjs/authentication, jetons chiffrés

- **Statut** : Proposée
- **Date** : 2027-01-01
- **Décideurs** : Gaiane (PO), Karim (Tech Lead)
- **Issues** : BielsaG/rolliste#13 (RL-013), #67 (RL-067) ; complète les ADR 0008 et 0014

## Contexte

- L'ADR 0008 confie la connexion du site MJ à l'API : le navigateur ne reçoit qu'un cookie, jamais
  de jeton. Il reste à choisir **avec quel outil** l'API parle à Keycloak et gère les sessions, et
  **comment** elle garde les jetons.
- Ces échanges comportent plusieurs vérifications de sécurité (PKCE, `state`, `nonce`, signature et
  destinataire du jeton). Une seule oubliée suffit à ouvrir une faille.
- L'API utilise déjà `@nestjs/authentication` pour vérifier les jetons du mobile (ADR 0014). Ce paquet
  sait aussi gérer la connexion OpenID Connect et les sessions par cookie, ce que l'ADR 0014 avait
  noté sans en avoir besoin.

## Options envisagées

### Connexion et sessions

| Option | Avantages | Inconvénients |
| - | - | - |
| **A. `@nestjs/authentication`** (déjà installé) | Aucune dépendance de plus ; PKCE, `state` et `nonce` inclus ; cookie et sessions inclus ; la même garde accepte le jeton du mobile et le cookie du site ; tests fournis pour vérifier notre table de sessions | Paquet jeune (1.0.0 du 2026-12-04) ; ni renouvellement des jetons de Keycloak, ni fermeture de la session Keycloak : à écrire dans RL-067 |
| B. `openid-client` | Bibliothèque spécialisée, certifiée par l'OpenID Foundation, licence MIT ; gère aussi le renouvellement | Une dépendance de plus (et ses deux sous-dépendances) ; sessions, cookies et lien avec la garde à écrire nous-mêmes |
| C. Échanges écrits par l'équipe | Aucune dépendance | Code de sécurité à écrire et à maintenir ; risque d'oublier une vérification |

### Jetons de Keycloak gardés dans la base

| Option | Avantages | Inconvénients |
| - | - | - |
| En clair | Le plus simple | Une fuite de la base donne des jetons utilisables |
| **Chiffrés par l'API** | Une fuite de la base seule ne suffit pas | Une clé secrète de plus à garder et à sauvegarder |

## Décision

**Option A : `@nestjs/authentication`** pour la connexion et les sessions, avec des **jetons chiffrés**.

- **Connexion** : `GET /api/v1/auth/login` et `GET /api/v1/auth/callback` s'appuient sur le service
  OpenID Connect du paquet. Le mode inscription ajoute le paramètre `prompt=create`, comme
  l'application joueur.
- **Retour non demandé** : le `state` est lié au navigateur par un cookie temporaire. Un retour qui ne
  correspond pas est refusé, et aucune session n'est créée.
- **Cookie de session** : `__Host-sid`, avec `HttpOnly`, `Secure` et `SameSite=Lax`. Il contient un
  numéro tiré au hasard ; la base n'en garde que l'**empreinte SHA-256**.
- **Durée** (valeurs par défaut du paquet) : 7 jours au maximum, ou 1 jour sans activité.
- **Jetons gardés** : le jeton de renouvellement et le jeton d'identité, utiles à RL-067. Ils sont
  chiffrés en **AES-256-GCM** avec le module `crypto` de Node.js et un vecteur d'initialisation tiré au
  hasard à chaque chiffrement. Le jeton d'accès n'est pas gardé : l'API n'en a plus besoin une fois sa
  propre session ouverte.
- **Secrets** : le secret du client `rolliste-web` et la clé de chiffrement viennent de la
  configuration de l'API, validée par Zod. Ils ne sont jamais dans le dépôt.

`openid-client` était pressenti. Il est écarté, car il ferait doublon avec un outil déjà en place et
laisserait plus de code de sécurité à notre charge.

## Conséquences

- **Coût** : aucun en argent.
- Le domaine du module `identity` reste sans dépendance à NestJS : la table de sessions et le
  chiffrement sont des adaptateurs d'infrastructure.
- **Point à vérifier en premier** : le paquet remet les jetons de Keycloak avant de créer la session.
  Le code devra les relier à la bonne session. Si c'est impossible proprement, l'option B prend le
  relais pour la connexion.
- **Effet sur RL-067**, à revoir avant de le commencer :
  - le renouvellement sert à vérifier que le compte Keycloak est toujours actif, et non plus à
    obtenir un jeton d'accès ;
  - NestJS protège des requêtes venues d'un autre site en vérifiant leur origine
    (`enableCsrfProtection`). Le jeton anti-CSRF prévu par l'ADR 0008 peut devenir inutile.
- **Clé de chiffrement perdue ou changée** : les jetons gardés deviennent illisibles et les MJ doivent
  se reconnecter. Aucune donnée de jeu n'est perdue.
- **Limite du chiffrement** : il ne protège pas si un attaquant obtient à la fois la base et la
  configuration de l'API.
- En production, le site et l'API devront être en `https` et sur le même site (même domaine parent)
  pour que le cookie soit envoyé.
- Les mises à jour du paquet sont à suivre de près, car il est récent (1.1.0 du 2026-12-22 disponible).

## Sources

- NestJS, authentification (OpenID Connect, sessions) :
  <https://docs.nestjs.com/security/authentication>
- Dépôt de `@nestjs/authentication` : <https://github.com/nestjs/authentication>
- openid-client : <https://github.com/panva/openid-client>
- IETF, RFC 10017, « OAuth 2.0 for Browser-Based Applications » (modèle BFF) :
  <https://www.rfc-editor.org/info/rfc10017>
- OWASP, gestion des sessions :
  <https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html>
- OWASP, stockage chiffré :
  <https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html>
- Keycloak, inscription par `prompt=create` :
  <https://www.keycloak.org/docs/latest/server_admin/index.html>
