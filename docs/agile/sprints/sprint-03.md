# Sprint SP-03 — du 04/01/2027 au 17/01/2027

> Sprint de deux semaines simulées, réalisé en décalé (voir [methode.md](../methode.md)).

## Planification (01/01/2027)

**Participants** : Gaiane (PO), Karim (Tech Lead), Sarah (front web et mobile).

**Objectif de sprint** : *le MJ crée son compte, se connecte et se déconnecte depuis le site, sur des
pages de connexion aux couleurs de Rolliste.*

**Périmètre**, dans l'ordre de réalisation :

| Ticket | Livrable | Persona | Points |
| - | - | - | - |
| RL-065 | Anomalie : Lighthouse audite l'écran de panne au lieu de l'accueil du joueur | Karim | 3 |
| RL-013 | Connexion du site MJ par l'API (BFF) | Karim | 5 |
| RL-012 | Connexion MJ | Sarah | 3 |
| RL-015 | Inscription MJ | Gaiane | 2 |
| RL-067 | Déconnexion et vérification du compte du MJ (API) | Karim | 3 |
| RL-017 | Déconnexion MJ | Gaiane | 1 |
| RL-019 | Session MJ expirée | Gaiane | 1 |
| RL-043 | Pages de connexion aux couleurs de Rolliste (thème Keycloak) | Sarah | 5 |
| | **Engagement** | | **23** |

**Répartition** : Karim 11 points, Sarah 8 points, Gaiane 4 points.

**Capacité** : la vélocité moyenne est de 26,5 points, mesurée sur deux sprints seulement.
L'engagement reste donc en dessous. Il dépasse de 3 points les 20 points pressentis à la fin de
SP-02, car RL-067 a été ajouté à l'affinage.

**Préalable** : une ADR sur le thème Keycloak, acceptée avant d'écrire le code de RL-043.

**Action d'amélioration (rétrospective de SP-02)** : mettre à jour la matrice RNCP à la fin de chaque
ticket, en commençant par rattraper RL-011, RL-014, RL-018, RL-054, RL-055 et RL-058.

**Point tranché le 01/01/2027** : le seuil de performance de Lighthouse (RL-065) reste à 80, et non 90
comme prévu dans le ticket, car le score varie de 81 à 97 sur le même code. L'objectif reste 100
([ADR 0009](../../adr/0009-barrieres-de-qualite.md)).

## Revue (01/01/2027)

**Objectif atteint** : le MJ crée son compte, se connecte et se déconnecte depuis le site, sur des pages
de connexion aux couleurs de Rolliste.

**Démonstration** (sur un ordinateur et un téléphone Android) :

1. création d'un compte depuis le site, puis arrivée sur « Mes parties » ;
2. mauvais mot de passe : message neutre et champ signalé en rouge ;
3. déconnexion, puis nouvelle connexion ;
4. session expirée : message, puis reconnexion ;
5. mêmes pages depuis l'application joueur, en thème clair et en thème sombre.

**Indicateurs** :

| Indicateur | Valeur |
| - | - |
| Points terminés / engagés | 23 / 23 |
| Vélocité moyenne (SP-01 : 30, SP-02 : 23, SP-03 : 23) | 25,3 points |
| Tâche ajoutée, non chiffrée | 1 (RL-070) |
| Anomalie corrigée | 1 (RL-065) |
| ADR acceptées | 2 (0018 et 0019) |
| Lighthouse, dernière PR | site : 100 partout ; application joueur : 98 en performance, 100 ailleurs |

**Limites connues** :

- les boutons Google, Steam, Discord, Facebook et X sont inactifs et annoncés « Bientôt disponible » ;
- « Mot de passe oublié » et « Rester connecté » n'existent pas encore ;
- l'acceptation des conditions d'utilisation attend les textes de la cliente (RL-061) ;
- l'accueil du site et celui de l'application n'ont pas encore le style des pages de connexion ;
- la note de performance de l'application varie selon la machine de la CI (RL-073).

**Retours de la cliente** : *à compléter par Gaiane, dans le rôle de Marion Leclerc.*

## Rétrospective (01/01/2027)

**Action de SP-02** (mettre à jour la matrice RNCP à la fin de chaque ticket) : **faite**, le retard est
rattrapé et la matrice est à jour jusqu'à RL-043.

### Ressenti de l'équipe

| Ressenti | Pourquoi |
| - | - |
| 😀 **Satisfaite du sprint** | L'objectif est atteint, tous les points engagés sont terminés et aucun conflit Git n'est à signaler |
| 😕 **Perdue dans le code** | Beaucoup de modifications en peu de temps, surtout sur la sécurité et Keycloak |
| 🤔 **Exigeante sur la qualité** | Le résultat doit rester sûr et soigné, mais aussi simple, léger et rapide |

### Pratiques

| Conserver | Améliorer |
| - | - |
| Essayer soi-même chaque ticket avant le commit : les défauts de bordure et d'alignement de RL-043 n'étaient visibles qu'à l'œil | Prendre le temps de comprendre le code livré avant de passer au ticket suivant |
| Décider par une ADR avant de coder (0018 et 0019) | Comparer avec la maquette avant de coder un écran (le thème de RL-043 a été refait) |
| Mettre à jour la matrice RNCP à chaque ticket | |

**Action d'amélioration proposée pour SP-04** : terminer chaque ticket par une courte explication du
code, reformulée par la PO avec ses mots. *À confirmer en planification.*

**À surveiller** : la maquette peut encore changer. Les valeurs de la charte restent donc des variables
([ADR 0019](../../adr/0019-theme-des-pages-de-connexion.md)).

### Vélocité calculée

| Sprint | Points engagés | Points terminés |
| - | - | - |
| SP-01 | 24 | 30 |
| SP-02 | 18 | 23 |
| SP-03 | 23 | 23 |
| **Moyenne** | **21,7** | **25,3** |
