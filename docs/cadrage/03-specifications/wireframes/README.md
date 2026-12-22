# Wireframes (maquettes filaires)

> Basse fidélité : aucun texte dans les cadres (barres, formes, icônes), une note à côté de chaque
> cadre. Sources dans Whimsical : multipages « Rolliste – Wireframes app joueur (Android) » et
> « Rolliste – Wireframes MJ (web) ». Les images sont exportées par la PO.

**Convention retenue (arbitrage n°4, 07/12/2026)** : seuls les **écrans clés** du parcours
principal sont présentés en wireframe. Les autres écrans sont décrits en une ligne ci-dessous et
dessinés directement en maquette. Les pages Whimsical correspondantes portent le préfixe
« Annexe · ».

## Écrans clés

### Joueur (Android, smartphone)

Parcours : se connecter → choisir un personnage → consulter sa fiche → lancer un jet → attendre →
recevoir le verdict ; rejoindre une partie → suivre la séance → jouer son tour de combat.

| N° | Écran | Rôle |
| - | - | - |
| 1 | Connexion | Identifiant, mot de passe, bouton en bas pour le pouce |
| 2 | Mes personnages | Liste des PJ ; « + » lance la création |
| 3a | Fiche – Caractéristiques | En-tête (PV, CA, initiative, vitesse), onglets, caractéristiques et sauvegardes touchables |
| 4 | Panneau de jet | Monte du bas : expression, normal / avantage / désavantage, « lancer » |
| 5 | Jet en attente | Bandeau d'attente du verdict ; la fiche reste consultable |
| 6 | Verdict reçu | Notification : réussite, échec ou valeur modifiée par le MJ, sans détail du calcul |
| 7 | Rejoindre une partie | Étape 1 : code d'invitation (6 cases) ; étape 2 : choix du PJ |
| 8 | Séance | Fil des jets de la table ; bandeau « combat en cours » |
| 9 | Combat | Ordre d'initiative ; état « c'est votre tour » (attaque, dégâts) |

![Écrans 1 à 6](<Rolliste – Wireframes app joueur (Android).png>)
![Écrans 7 à 9](<Page 2 · Parties, séance, combat (écrans 7–9).png>)

### MJ (web, ≥ 1024 px)

| N° | Écran | Rôle |
| - | - | - |
| 1a | Mes parties | Accueil du MJ : une carte par partie, « créer une partie » |
| 3a | Table – séance ouverte | Tableau de bord : personnages, jets à arbitrer (réussite / échec), fil de la table, dés du MJ |
| 6 | Préparer un combat | Bestiaire (données inventées), ennemi saisi à la main, combattants |
| 7 | Combat en cours | Ordre d'initiative, tour actif, PV des ennemis cachés, mini-fiche de l'ennemi |

![Écrans 1a à 2](<Page 1 · Parties et joueurs (1a–2).png>)
![Écrans 3a à 5](<Page 2 · Table, verdict et fiche (3a–5).png>)
![Écrans 6 et 7](<Page 3 · Combat (6–7).png>)

Les pages MJ 1 à 3 contiennent aussi des écrans annexes (1b, 1c, 2, 3b, 4, 5), décrits plus bas.

## Écrans annexes (description)

Les wireframes annexes restent dans Whimsical et dans ce dossier (images « Annexe · … ») comme
trace de la démarche. Leurs notes ont été réduites à 1 à 3 lignes. Certains ont été dépassés par
les maquettes : la maquette fait foi.

### Joueur

| Écran | Description |
| - | - |
| 1b · Inscription | Pseudo, e-mail, mot de passe et confirmation ; acceptation des CGU et de la politique de confidentialité |
| 1c · Mot de passe oublié | E-mail du compte ; même message que l'adresse existe ou non (on ne révèle pas les comptes) |
| 3 · En-tête de fiche déplié / replié | Remplace l'en-tête de 3a : grand avatar, niveau, 4 tuiles, jauge de PV ; se replie en barre fixe au défilement |
| 3b · Compétences | 18 compétences : maîtrise, expertise, bonus ; perception passive en tête |
| 3c · Attaques et sorts | Remplace les onglets Combat et Sorts (arbitrage n°3) : cartes d'armes, puis DD, bonus d'attaque, emplacements et grimoire |
| 3d · Inventaire | Objets, quantités, pièces de monnaie |
| 10.1 à 10.7 · Création de personnage | Assistant pas à pas (peuple, civilisation, classe, caractéristiques, Éveil à la magie, historique, maîtrises, équipement et sorts…), puis résumé. Les wireframes montrent 7 étapes, la maquette en compte 10 |
| 11 · Mes parties | Parties rejointes et état de la séance ; « rejoindre une partie » |
| 5a à 5g · Profil | Profil, modifier le profil, e-mail et mot de passe, notifications, mes données (RGPD : consulter, exporter), signaler un problème, supprimer le compte (délai de grâce de 30 jours) |

### MJ

| Écran | Description |
| - | - |
| 0a à 0c · Connexion, inscription, mot de passe oublié | Mêmes règles que côté joueur ; un seul compte pour les deux rôles |
| 1b · Créer une partie | Nom, description, nombre de places |
| 1c · Mes parties (vide) | Première connexion : invitation à créer une partie |
| 2 · Joueurs de la partie | Code d'invitation, demandes d'adhésion, participants |
| 3b · Table – pas de séance | Aucun jet possible ; bouton « ouvrir la séance » |
| 4 · Ajuster le verdict | Maquiller, modifier, visibilité, note : **après la V1** |
| 5 · Fiche d'un PJ (panneau MJ) | Points de vie, onglets de la fiche, surcharge d'une valeur signalée « Modifié » |
