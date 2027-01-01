# 0018 — Connexion et sessions du site MJ : @nestjs/authentication, jetons chiffrés

- **Statut** : Acceptée (2027-01-01, selon le critère fixé par la PO : la pratique la plus sûre qui reste
  simple à mettre en place, à l'image d'applications reconnues)
- **Date** : 2027-01-01
- **Décideurs** : Gaiane (PO), Karim (Tech Lead)
- **Issues** : BielsaG/rolliste#13 (RL-013), #12 (RL-012), #70 (RL-070), #67 (RL-067) ; complète les ADR 0008 et 0014

## Contexte

- L'ADR 0008 confie la connexion du site MJ à l'API : le navigateur ne reçoit qu'un cookie, jamais
  de jeton. Il reste à choisir **avec quel outil** l'API parle à Keycloak et gère les sessions, et
  **comment** elle garde les jetons.
- Ces échanges comportent plusieurs vérifications de sécurité (PKCE, `state`, `nonce`, signature et
  destinataire du jeton). Une seule oubliée suffit à ouvrir une faille.
- L'API utilise déjà `@nestjs/authentication` pour vérifier les jetons du mobile (ADR 0014). Ce paquet
  sait aussi gérer la connexion OpenID Connect et les sessions par cookie, ce que l'ADR 0014 avait
  noté sans en avoir besoin.

## Pratiques de référence

| Référence | Pratique | Notre choix |
| - | - | - |
| IETF, RFC 10017 | Jetons gardés côté serveur, client confidentiel, cookie `Secure`, `HttpOnly`, `SameSite=Strict`, préfixe `__Host-Http-`, protection CSRF obligatoire | Suivi en entier |
| GitHub | Cookies de session `__Host-` et `SameSite`, valables 2 semaines | Même protection, durée plus courte |
| GitLab | Fin de session après 7 jours sans activité, par défaut | Plus strict : 1 jour sans activité |
| NIST SP 800-63B (connexion par mot de passe seul) | Nouvelle connexion au moins tous les 30 jours | Plus strict : 7 jours |
| OWASP | Numéro de session aléatoire (64 bits au moins), dont on garde une empreinte ; 15 à 30 minutes sans activité et 4 à 8 heures au total, selon le risque | Numéro et empreinte suivis ; durées plus longues, justifiées plus bas |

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
- **Cookie de session** : `__Host-Http-sid`, avec `HttpOnly`, `Secure` et **`SameSite=Strict`** (plus
  sévère que le `Lax` prévu par l'ADR 0008). Il contient un numéro tiré au hasard ; la base n'en garde
  que l'**empreinte SHA-256**. Seul le cookie temporaire de connexion reste en `Lax`, car il doit
  survivre au retour depuis Keycloak.
- **Requêtes venues d'un autre site** : refusées dès RL-013 pour tout ce qui modifie des données.
- **Durée** : 7 jours au maximum, ou 1 jour sans activité. C'est plus long que les valeurs de l'OWASP,
  car une séance de jeu dure plusieurs heures, avec de longs moments sans clic : déconnecter le MJ en
  pleine partie serait pire que le risque couvert. L'application ne contient ni paiement ni donnée
  sensible, et la session peut être fermée à tout moment côté serveur.
- **Jeton gardé** : le jeton de renouvellement (le jeton d'identité ne l'est plus, voir le complément). Il est
  chiffré en **AES-256-GCM** avec le module `crypto` de Node.js et un vecteur d'initialisation tiré au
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
- **Lien entre jetons et session** (essai du 2027-01-01, réussi) : le paquet remet les jetons de
  Keycloak avant de créer la session. Un contexte propre à chaque connexion (`AsyncLocalStorage` de
  Node.js) les transmet à la table de sessions, qui les chiffre avant de les enregistrer. Sur 20 connexions simultanées, chaque
  session a reçu les jetons de son propre MJ.
- **Ne jamais mettre les jetons dans les métadonnées de session du paquet** : elles sont recopiées dans
  ses événements de connexion, donc potentiellement dans des journaux.
- **Déconnexion, vérification du compte et requêtes d'un autre site** : voir le complément ci-dessous.
- **Clé de chiffrement perdue ou changée** : les jetons gardés deviennent illisibles et les MJ doivent
  se reconnecter. Aucune donnée de jeu n'est perdue.
- **Limite du chiffrement** : il ne protège pas si un attaquant obtient à la fois la base et la
  configuration de l'API.
- **Même adresse pour le site et l'API** (complément du 2027-01-01, RL-012) : le navigateur n'appelle
  que l'adresse du site, et les appels `/api` sont transmis à l'API. Aucune autorisation entre sites
  (CORS) n'est à ouvrir, et le cookie est toujours envoyé. En local, Vite s'en charge. En production,
  le serveur web devra faire de même, en `https`, et `API_URL` vaudra l'adresse du site : à prévoir
  dans l'ADR sur l'hébergement.
- **Savoir si une session est ouverte** (RL-070) : le site appelle `GET /api/v1/auth/session`, qui répond
  200 même à un visiteur. `/me` répondrait 401, une erreur affichée dans la console du navigateur.
- Les mises à jour du paquet sont à suivre de près, car il est récent (1.1.0 du 2026-12-22 disponible).

## Complément du 2027-01-01 : fin de session et vérification du compte (RL-067)

Décidé par Gaiane (PO), sur proposition de Karim (Tech Lead), après un essai sur un Keycloak jetable.

- **Vérifier le compte toutes les 15 minutes au plus**, quand le MJ utilise le site : l'API renouvelle
  le jeton gardé. Si Keycloak refuse (compte désactivé, session fermée par un administrateur), la session
  du site est fermée. Un compte désactivé garde donc l'accès 15 minutes au maximum.
- **Une seule requête fait la vérification**, les autres passent sans attendre : Keycloak n'accepte chaque
  jeton de renouvellement qu'une fois.
- **Keycloak lent ou injoignable** : après 2 secondes, le MJ continue et l'API revérifie plus tard. Une
  panne ne doit pas interrompre une partie. L'appel se termine en arrière-plan (10 secondes au plus), pour
  ne pas perdre le nouveau jeton.
- **Coût mesuré** (essai local du 2027-01-01, valeurs médianes) : 61 ms pour une requête avec
  vérification, contre 10 ms sans.
- **Le jeton d'identité n'est plus gardé** : il ne sert qu'à la connexion.
- **Mêmes durées dans Keycloak et sur le site** : 1 jour sans activité, 7 jours au total. Avec les valeurs
  par défaut de Keycloak (30 minutes et 10 heures), un MJ en pause serait déconnecté. Ce réglage vaut
  aussi pour la version web de l'application joueur ; le téléphone garde sa session longue.
- **Déconnexion** : l'API supprime sa session, puis révoque le jeton de renouvellement auprès de Keycloak,
  ce qui ferme aussi la session Keycloak. Aucun jeton ne passe par le navigateur. La page de déconnexion
  de Keycloak est écartée : elle demanderait d'envoyer le jeton d'identité dans une adresse, et la
  documentation déconseille de l'appeler directement depuis l'API.
- **Requêtes d'un autre site** : `enableCsrfProtection` de NestJS vérifie l'origine de chaque requête de
  modification et répond 403. Le jeton anti-CSRF prévu par l'ADR 0008 est abandonné.

| Référence | Pratique comparable |
| - | - |
| Mozilla, module OpenID Connect pour Django | Utilisateur revérifié toutes les 15 minutes par défaut |
| Microsoft Entra | Compte réévalué au renouvellement du jeton, toutes les heures par défaut |
| Apache, `mod_auth_openidc` | Jeton renouvelé à l'arrivée d'une requête, selon son âge ; déconnexion possible en cas de refus |
| OAuth2 Proxy | Session renouvelée à intervalle réglable |
| Duende BFF | Jeton de renouvellement révoqué à la déconnexion |

**Limites** : si Keycloak est en panne pendant la déconnexion, la session du site est bien fermée, mais
celle de Keycloak reste ouverte jusqu'à son expiration. Si l'API s'arrête juste après un renouvellement,
avant d'avoir enregistré le nouveau jeton, le MJ devra se reconnecter.

## Sources

- GitHub, liste des cookies : <https://docs.github.com/en/site-policy/privacy-policies/github-cookies>
- GitLab, durée des sessions : <https://docs.gitlab.com/user/profile/>
- NIST SP 800-63B, révision 4 : <https://pages.nist.gov/800-63-4/sp800-63b.html>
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
- Keycloak, point d'accès de déconnexion et révocation :
  <https://www.keycloak.org/securing-apps/oidc-layers>
- NestJS, protection CSRF : <https://docs.nestjs.com/security/csrf>
- mozilla-django-oidc :
  <https://github.com/mozilla/mozilla-django-oidc/blob/main/docs/installation.rst>
- Microsoft Entra, évaluation continue de l'accès :
  <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation>
- mod_auth_openidc : <https://github.com/OpenIDC/mod_auth_openidc/blob/master/auth_openidc.conf>
- OAuth2 Proxy, sessions :
  <https://github.com/oauth2-proxy/oauth2-proxy/blob/master/docs/docs/configuration/sessions.md>
- Duende BFF, gestion des jetons : <https://docs.duendesoftware.com/bff/fundamentals/tokens/>
