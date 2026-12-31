# 0016 — Application joueur : Expo, avec un APK de développement

- **Statut** : Acceptée (décision de la PO le 2026-12-27)
- **Date** : 2026-12-27
- **Décideurs** : Gaiane (PO), Karim (Tech Lead), Sarah (front web et mobile)
- **Issues** : BielsaG/rolliste#11 (RL-011) ; liée : #8 (RL-008)
- **Remplace** : [ADR 0002](0002-front-expo-nextjs.md) pour la partie joueur (abandonnée)

## Contexte

- Le joueur utilise un smartphone : APK Android, version web de secours, et plus tard des fonctions
  natives (notifications, vibration, secousse pour lancer les dés).
- L'application a été créée avec Expo (RL-008) et testée avec **Expo Go**, une application générique
  qui ouvre le code d'un projet Expo.
- La connexion par Keycloak (RL-011) revient dans l'application par l'adresse `rolliste://`. Expo Go
  ne la gère pas : la documentation d'Expo l'exclut pour tester une connexion OAuth ou OpenID Connect.
- L'application compte moins de 100 lignes : un changement de framework coûte peu aujourd'hui, et
  de plus en plus à chaque écran ajouté.

## Options envisagées

| Option | Avantages | Inconvénients |
| - | - | - |
| **A. Expo, avec un APK de développement** | Framework recommandé par React Native ; interface native ; code actuel conservé ; version web incluse | Un APK à refabriquer quand la partie native change |
| B. React Native sans framework | Contrôle total | Déconseillé par React Native pour un nouveau projet ; plus de configuration |
| C. React + Vite, emballé avec Capacitor | Mêmes outils que le site MJ | Interface affichée dans une WebView ; RL-008 à refaire |
| D. Next.js, emballé avec Capacitor | Framework déjà connu de l'équipe | Comme C ; l'export statique retire les fonctions serveur de Next.js |

## Décision

**Option A** : on garde **Expo** et on abandonne **Expo Go**.

- Les essais se font avec un **APK de développement** (`expo-dev-client`) au nom de Rolliste.
- L'APK est fabriqué dans le cloud d'Expo (EAS), sans Android Studio.
- Le téléphone est relié en USB. `adb reverse` lui donne accès aux services du PC, sans les ouvrir au
  réseau local.

## Conséquences

- **Coût** : 0 € avec l'offre gratuite (15 builds Android, file d'attente non prioritaire) ; un
  compte Expo est nécessaire. Au-delà : offre payante, ou fabrication sur le PC avec les outils
  Android.
- L'APK est refabriqué quand une bibliothèque native est ajoutée, pas à chaque changement de code.
- Le cahier des charges (§2, §7.6 et §8), la faisabilité et le SWOT sont corrigés en conséquence.
- **Retour en arrière** : passer plus tard à Capacitor reste possible. Les `libs/` (contrats, dés,
  règles) seraient conservées ; les écrans seraient à réécrire en HTML. Règle à tenir : aucune
  logique métier dans les écrans.
- Ce choix ne dépend pas de l'hébergement : l'application appelle l'API en HTTPS, sur AWS ou ailleurs.

## Sources

- React Native, choix du framework : <https://reactnative.dev/docs/environment-setup>
- Expo, authentification et Expo Go : <https://docs.expo.dev/guides/authentication/>
- Expo, builds de développement : <https://docs.expo.dev/develop/development-builds/introduction/>
- Expo, tarifs : <https://expo.dev/pricing>
- Capacitor : <https://capacitorjs.com/docs>
- Next.js, export statique : <https://nextjs.org/docs/app/guides/static-exports>
