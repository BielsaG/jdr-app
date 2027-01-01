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
| RL-067 | Déconnexion et renouvellement de la session du site MJ (API) | Karim | 3 |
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
