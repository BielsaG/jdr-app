# Keycloak — réglages du realm `rolliste`

Fichier : [`docker/keycloak/realm-rolliste.json`](https://github.com/BielsaG/rolliste/blob/main/docker/keycloak/realm-rolliste.json)
du dépôt rolliste ([ADR 0012](../adr/0012-fournisseur-identite-keycloak.md)). Il ne contient aucun
secret : le secret du client web et le mot de passe du compte de test viennent du `.env`.

| Élément | Réglage |
| - | - |
| Inscription | ouverte : e-mail (identifiant de connexion, unique), pseudo (2 à 32 caractères, non unique), mot de passe |
| Mot de passe | 12 caractères minimum, majuscule, minuscule, chiffre et caractère spécial, différent de l'identifiant et de l'e-mail (recommandation CNIL, 80 bits) |
| Force brute | blocage temporaire après 5 échecs, jusqu'à 15 minutes ; même message si le compte est bloqué |
| Session | 1 jour sans activité, 7 jours au plus ([ADR 0018](../adr/0018-connexion-et-sessions-du-site-mj.md)) |
| Apparence | thème `rolliste` (`docker/keycloak-theme/rolliste/`), clair ou sombre selon l'appareil ([ADR 0019](../adr/0019-theme-des-pages-de-connexion.md)) |
| `rolliste-mobile` | client public, code + PKCE (application joueur) |
| `rolliste-web` | client confidentiel, code + PKCE + secret (BFF de l'API pour le site MJ) |
| `rolliste-api` | destinataire (audience) des jetons |
| Jeton | contient le `pseudo` |
| Après la V1 | vérification de l'e-mail, mot de passe oublié (serveur d'e-mails), connexion par Google, Discord… |

## Modifier l'apparence des pages

| À changer | Fichier, dans `docker/keycloak-theme/rolliste/login/` |
| - | - |
| Couleurs, polices, tailles, espaces | `resources/css/tokens.css` |
| Couleurs du bouton et du losange | `resources/img/button.svg` et `diamond.svg` (un fond SVG ne lit pas les variables CSS) |
| Textes des pages | `messages/messages_fr.properties` |
| Messages d'erreur de connexion et de mot de passe | `localizationTexts` dans `realm-rolliste.json` |
| Panneau d'ambiance, boutons des autres comptes | `footer.ftl` |

Le thème est lu à chaque page : recharger suffit. Un changement de `realm-rolliste.json` s'applique
avec `npm run env:realm`.
