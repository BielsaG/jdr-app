# 0012 — Fournisseur d'identité : Keycloak

- **Statut** : Acceptée (décision de la PO le 2026-12-19)
- **Date** : 2026-12-19
- **Décideurs** : Gaiane (PO), Karim (Tech Lead), Paul (QA, sécurité)
- **Issues** : BielsaG/rolliste#2 (environnement local), #3 (realm) ; liées : #10 à #19
- **Remplace** : [ADR 0005](0005-authentification-maison.md) (authentification maison, abandonnée)

## Contexte

- L'authentification maison a été abandonnée le 14/12/2026 : trop risquée pour une développeuse
  seule (stockage des mots de passe, blocage après échecs, renouvellement des jetons).
- Deux interfaces se connectent : l'application joueur (mobile, client public) et le site MJ (par le
  BFF, voir [ADR 0008](0008-session-web-bff.md)).
- Mots de passe conformes à la recommandation de la CNIL ; données personnelles minimisées (RGPD).
- Plus tard : connexion avec Google, Discord ou Steam.
- Décision rattrapée : Keycloak tourne déjà en local depuis SP-01 (RL-002, RL-003).

## Options envisagées

| Option | Avantages | Inconvénients |
| - | - | - |
| A. Service géré (Auth0, Clerk, Cognito) | Rien à héberger ni à mettre à jour | Offres gratuites limitées ; comptes stockés chez un tiers, souvent hors de l'UE ; dépendance au fournisseur |
| **B. Keycloak** | Logiciel libre, certifié OpenID, très répandu en entreprise ; connexion par Google ou Discord prévue d'origine ; données chez nous | Lourd en mémoire ; un service de plus à héberger et à mettre à jour |
| C. Autre solution auto-hébergée (Zitadel, Authentik) | Plus légère | Moins répandue en entreprise ; moins de documentation |

## Décision

**Option B : Keycloak**, avec OpenID Connect et le flux **code + PKCE** (méthode S256).

- Un seul realm `rolliste`. L'e-mail sert d'identifiant ; le pseudo n'est pas unique (2 à 32
  caractères) et figure dans le jeton ; ni prénom ni nom.
- Trois clients :

  | Client | Type | Utilisé par |
  | - | - | - |
  | `rolliste-mobile` | Public, PKCE | Application joueur |
  | `rolliste-web` | Confidentiel, PKCE + secret | BFF de l'API, pour le site MJ |
  | `rolliste-api` | Audience des jetons | API |

- L'API vérifie la signature des jetons avec les clés publiques de Keycloak.
- Mot de passe : au moins 12 caractères avec majuscule, minuscule, chiffre et caractère spécial,
  différent de l'e-mail (exemple de la CNIL). Blocage temporaire après 5 échecs.
- **Les rôles du jeu (MJ, joueur) ne viennent pas de Keycloak** : ils existent dans une partie et
  sont gérés par l'API, dans sa base.

## Conséquences

- **Coût** : 0 € pour le logiciel. En production, un service de plus qui consomme de la mémoire :
  à chiffrer dans l'ADR d'hébergement.
- La configuration du realm est versionnée dans `docker/keycloak/realm-rolliste.json`, sans secret
  (les secrets passent par des variables d'environnement).
- Les mises à jour de Keycloak sont suivies par Renovate.
- Les pages de connexion et d'inscription sont celles de Keycloak, en français ; un thème aux
  couleurs de Rolliste viendra plus tard.
- Après la V1 : vérification de l'e-mail, mot de passe oublié (serveur d'envoi d'e-mails), double
  authentification, connexion par Google, Discord ou Steam.

## Sources

- Keycloak, spécifications prises en charge et certifications :
  <https://www.keycloak.org/securing-apps/specifications>
- OpenID Foundation, fournisseurs certifiés :
  <https://openid.net/certification/certified-openid-providers-profiles/>
- IETF, RFC 9700 « Best Current Practice for OAuth 2.0 Security » (PKCE) :
  <https://www.rfc-editor.org/rfc/rfc9700.html>
- CNIL, délibération 2022-100 sur les mots de passe :
  <https://www.legifrance.gouv.fr/cnil/id/CNILTEXT000046437451>
- CNIL, recommandations sur les mots de passe :
  <https://www.cnil.fr/fr/mots-de-passe-recommandations-pour-maitriser-sa-securite>
