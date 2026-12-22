# Keycloak — réglages du realm `rolliste`

Fichier : [`docker/keycloak/realm-rolliste.json`](https://github.com/BielsaG/rolliste/blob/main/docker/keycloak/realm-rolliste.json)
du dépôt rolliste ([ADR 0012](../adr/0012-fournisseur-identite-keycloak.md)). Il ne contient aucun
secret : le secret du client web et le mot de passe du compte de test viennent du `.env`.

| Élément | Réglage |
| - | - |
| Inscription | ouverte : e-mail (identifiant de connexion, unique), pseudo (2 à 32 caractères, non unique), mot de passe |
| Mot de passe | 12 caractères minimum, majuscule, minuscule, chiffre et caractère spécial, différent de l'identifiant et de l'e-mail (recommandation CNIL, 80 bits) |
| Force brute | blocage temporaire après 5 échecs, jusqu'à 15 minutes ; même message si le compte est bloqué |
| `rolliste-mobile` | client public, code + PKCE (application joueur) |
| `rolliste-web` | client confidentiel, code + PKCE + secret (BFF de l'API pour le site MJ) |
| `rolliste-api` | destinataire (audience) des jetons |
| Jeton | contient le `pseudo` |
| Après la V1 | vérification de l'e-mail, mot de passe oublié (serveur d'e-mails), connexion par Google, Discord… |
