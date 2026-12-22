# Archives — cadrage initial (novembre 2026)

Documents gelés le **14/12/2026**, quand l'architecture et la technique ont été **repensées de
zéro**. Ils montrent l'état de la réflexion avant la refonte et restent une trace de la démarche
(évolution des choix, BC01.7 et BC01.10). **Ils ne font plus foi.**

## Pourquoi la refonte

- Le code de la maquette ne sera pas repris : elle sert d'aperçu fonctionnel et visuel.
- Les évolutions prévues après la V1 (autres systèmes de jeu, règles optionnelles, montée de
  niveau, scénarios, bestiaire du MJ, cartes de combat, jeu sur PC, Discord) demandent un cœur de
  jeu générique et des systèmes de jeu enfichables (port `GameSystem`, dès la V1).
- Nouvelles règles métier (14/12/2026, à valider par la cliente) : un personnage n'est engagé que
  dans **une seule partie active à la fois** et porte son état durable ; une **surcharge du MJ ne
  vaut que dans sa partie**.

## Contenu

| Document archivé | Raison | Remplacé par |
| - | - | - |
| [cahier-des-charges-v0.10.md](cahier-des-charges-v0.10.md) | Copie figée : §2 (contraintes), §7 (architecture) et §8 (hébergement) dépassés ; §1 à §6 toujours valables | [Cahier des charges](../../cadrage/cahier-des-charges.md), version suivante |
| [02-analyse/faisabilite.md](02-analyse/faisabilite.md) | Copie figée : faisabilité fondée sur Expo + Next.js et l'hébergement gratuit | [Étude de faisabilité](../../cadrage/02-analyse/faisabilite.md), à refaire |
| [02-analyse/swot.md](02-analyse/swot.md) | Copie figée : dépendances (Render, Neon, Expo Go) dépassées | [SWOT](../../cadrage/02-analyse/swot.md), à mettre à jour |
| [agile/equipe-v3.md](agile/equipe-v3.md) | Copie figée : équipe de cadrage à 9 personnes, langue de travail en anglais | [Équipe](../../agile/equipe.md) v4 : équipe de réalisation à 5 personnes (15/12/2026) |
| [agile/methode.md](agile/methode.md) | Copie figée : flux Git `type/rl-<n°>-description`, commits et issues en anglais, projet n° 3 | [Méthode](../../agile/methode.md) mise à jour (dépôt `rolliste`, projet n° 4) |
| [seq-01-inscription](03-specifications/sequences/seq-01-inscription.puml), [seq-02-connexion](03-specifications/sequences/seq-02-connexion.puml) | Authentification maison (Argon2id, jetons émis par l'API) ; remplacée par un fournisseur d'identité OIDC | À refaire (OIDC, code + PKCE) |
| [seq-03-creer-pj](03-specifications/sequences/seq-03-creer-pj.puml) | Règles DRAGONS codées en dur ; ni système de jeu, ni file de choix | À refaire |
| [seq-04-creer-partie](03-specifications/sequences/seq-04-creer-partie.puml) | Ni système de jeu, ni modules optionnels, ni mode de progression | À refaire |
| [seq-10-surcharger-valeur](03-specifications/sequences/seq-10-surcharger-valeur.puml) | Surcharge rattachée au PJ (désormais à la participation) ; « datée, visible » contraire au cahier des charges v0.9 | À refaire |
| [Modèle de classes](03-specifications/classes/modele-classes.puml) et [MCD](03-specifications/MCD/) | 5e codée en dur (caractéristiques, Éveil, peuples et classes en tables) ; surcharge liée au personnage ; empreinte du mot de passe | À refaire (cœur générique, système de jeu, paquets de contenu) |

Restent en place et **à jour** : cas d'utilisation, séquences 05 à 09, user stories, wireframes.
Les ADR ne sont pas déplacées : elles restent dans [docs/adr/](../../adr/) avec leur nouveau
statut (journal des décisions).

Les liens internes des copies figées pointent vers les emplacements d'origine et peuvent ne plus
fonctionner.
