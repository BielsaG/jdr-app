# 0017 — Session du joueur : session longue Keycloak

- **Statut** : Acceptée (décision de la PO le 2026-12-27)
- **Date** : 2026-12-27
- **Décideurs** : Gaiane (PO), Karim (Tech Lead), Jonas (mobile), Paul (QA, sécurité)
- **Issues** : BielsaG/rolliste#11, #16, #18 (RL-011, RL-016, RL-018)
- **Complète** : [ADR 0012](0012-fournisseur-identite-keycloak.md) (Keycloak)

## Contexte

- Le joueur se connecte une fois sur son téléphone et doit le rester jusqu'à ce qu'il se déconnecte.
- Les parties peuvent être espacées de plusieurs semaines. Une session classique de Keycloak
  s'arrête après une période d'inactivité bien plus courte.
- Le téléphone est un client public : il ne peut pas garder de secret.

## Options envisagées

| Option | Avantages | Inconvénients |
| - | - | - |
| A. Session classique | Rien à régler | Le joueur se reconnecte presque à chaque partie |
| **B. Session longue (`offline_access`)** | Connexion conservée entre les parties ; prévue par Keycloak ; ne change rien pour le site MJ | Jeton de longue durée à protéger et à révoquer |
| C. Formulaire de connexion dans l'application | Apparence libre | L'envoi direct du mot de passe est interdit par la RFC 9700 |
| D. Authentification maison | Contrôle total | Déjà écartée (ADR 0005) : sécurité à notre charge |

## Décision

**Option B** : l'application joueur demande une session longue (portée `offline_access`).

- La connexion passe par le navigateur du téléphone (code + PKCE), jamais par une WebView (RFC 8252).
- Le jeton de rafraîchissement est gardé dans le stockage sécurisé (`expo-secure-store`).
- La session prend fin après **90 jours sans ouvrir l'application** (durée réglable). Repères : 30 jours
  par défaut chez Auth0, 90 jours chez Microsoft, 6 mois chez Google, aucune limite d'inactivité chez
  Firebase.
- **Pas de durée maximale** : la session continue tant que le joueur revient. La RFC 9700 ne recommande
  qu'une expiration par inactivité ; le NIST (SP 800-63B-4) demande un maximum, de 30 jours conseillés
  au niveau AAL1. Écart accepté : données peu sensibles, jeton à usage unique, stockage sécurisé.
- **Rotation** : chaque jeton de rafraîchissement ne sert qu'une fois, comme la RFC 9700 le demande
  aux clients publics qui n'ont pas de jeton lié à l'appareil.
- **Version web** : pas de session longue ; jetons en mémoire seulement, car
  `expo-secure-store` n'existe pas dans un navigateur.

## Conséquences

- **Coût** : aucun en argent.
- **RL-018** (renouvellement) devient nécessaire à l'objectif : il ne peut plus être abandonné en
  premier.
- **RL-016** (déconnexion) doit révoquer le jeton : il reste valable après une simple déconnexion.
- La rotation se règle pour tout le realm : le BFF du site MJ (RL-013) devra aussi enregistrer le
  nouveau jeton à chaque renouvellement.
- L'application ne doit lancer qu'un renouvellement à la fois, sinon le second serait refusé.
- **Retour en arrière** : la connexion est isolée dans `apps/mobile/src/auth/` ; changer de durée ou
  de fournisseur ne touche pas les écrans.

## Sources

- Keycloak, accès hors ligne et durées de session :
  <https://www.keycloak.org/docs/latest/server_admin/#_offline-access>
- IETF, RFC 8252 (OAuth pour les applications natives) : <https://www.rfc-editor.org/rfc/rfc8252>
- IETF, RFC 9700 (bonnes pratiques de sécurité OAuth 2.0) : <https://www.rfc-editor.org/rfc/rfc9700>
- NIST, SP 800-63B-4 (durée des sessions) : <https://pages.nist.gov/800-63-4/sp800-63b.html>
- Durées de session : [Auth0](https://auth0.com/docs/secure/tokens/refresh-tokens/configure-refresh-token-expiration),
  [Microsoft](https://learn.microsoft.com/en-us/entra/identity-platform/refresh-tokens),
  [Google](https://developers.google.com/identity/protocols/oauth2),
  [Firebase](https://firebase.google.com/docs/auth/admin/manage-sessions)
- Expo, stockage sécurisé : <https://docs.expo.dev/versions/latest/sdk/securestore/>
