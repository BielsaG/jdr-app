# Sprint SP-02 — du 21/12/2026 au 03/01/2027

> Sprint de deux semaines simulées, réalisé en décalé (voir [methode.md](../methode.md)).

## Planification (19/12/2026)

**Participants** : Gaiane (PO), Karim (Tech Lead), Sarah (front web et mobile).

**Objectif de sprint** : *mettre en place l'audit automatique de qualité et d'accessibilité, et
permettre au joueur de créer son compte et de se connecter depuis son téléphone.*

**Préalable (action de la rétrospective de SP-01)** : rédiger les ADR en retard dont le sprint a
besoin, avant d'écrire le code. Ce travail n'est pas estimé en points.

| ADR | Sujet | Utile pour |
| - | - | - |
| 0009 | Barrières de qualité (CI, SonarQube Cloud, Lighthouse, seuils) | RL-024 |
| 0010 | Tests avec Vitest (Jest seulement pour Expo) | Tous les tickets |
| 0011 | Validation avec Zod | RL-010 |
| 0012 | Fournisseur d'identité Keycloak (OIDC, code + PKCE) | RL-010, RL-011 |
| 0013 | Accès aux données : requêtes typées, sans ORM (remplace l'ADR 0003) | RL-010 |

**Périmètre** :

| Ticket | Livrable | Persona | Points |
| - | - | - | - |
| RL-024 | Audit Lighthouse des pages web | Sarah | 3 |
| RL-010 | Jeton de connexion, `/me`, profil local et tag | Karim | 3 |
| RL-011 | Connexion joueur | Sarah | 3 |
| RL-014 | Inscription joueur | Sarah | 2 |
| RL-016 | Déconnexion joueur | Sarah | 1 |
| | **Engagement** | | **12** |
| RL-018 | Renouvellement de session joueur (best effort) | Sarah | 2 |
| RL-038 | Rangement du fichier Docker Compose — ajouté le 21/12 | Karim | 1 |
| RL-042 | Profil local du joueur et tag — découpé de RL-010 le 21/12 | Karim | 3 |
| RL-045 | Préfixe `/api/v1` sur toutes les routes — ajouté le 22/12 | Karim | 1 |
| | **Engagement révisé** (arbitrages n°2 à 4, sans RL-038) | | **18** |
| RL-039 | Formatage Prettier dans VS Code | Karim | 1 |
| RL-058 | Anomalie : Lighthouse audite la page « introuvable » | Karim | 1 |
| RL-055 | Anomalie : bouton « Se connecter » bloqué sans réseau — ajoutée le 31/12 | Sarah | 2 |
| | **Total réalisé** (avec RL-038) | | **23** |

Tâches non chiffrées : RL-048 (fermeture automatique des tickets), RL-049 (README recentrés sur le
fonctionnel), RL-054 (rangement du code mobile par fonctionnalité).

### Arbitrage n°1 — Côté joueur d'abord, côté MJ en SP-03 (19/12/2026)

- **Contexte** : le backlog d'authentification compte 23 points (joueur et MJ), plus 3 points pour
  Lighthouse, alors que le sprint commence par cinq ADR en retard.
- **Options** : tout engager (26 points) ; engager l'authentification sans Lighthouse ; livrer
  un premier parcours complet côté joueur avec Lighthouse.
- **Décision** (PO) : premier parcours complet côté joueur. Le côté MJ (RL-012, RL-013 BFF,
  RL-015, RL-017, RL-019 : 12 points) passe en SP-03. Un objectif « commencer l'authentification »
  a été écarté : il ne se vérifie pas en revue.
- **Conséquence** : 12 points engagés contre 30 réalisés en SP-01 ; la marge absorbe les ADR.

### Arbitrage n°2 — RL-010 découpé (21/12/2026)

- **Contexte** : RL-010 (3 points) cumulait la validation des jetons, une ADR sur la bibliothèque,
  le premier module métier, la première migration, le premier repository Kysely et le tag.
- **Décision** (PO) : RL-010 garde le jeton, `GET /me` et la protection des routes (Karim). Le
  profil local et le tag passent dans RL-042 (3 points, Karim). Le tag suit le modèle du BattleTag
  de Blizzard : tiré au hasard, nouveau tag quand le pseudo change.
- **Conséquence** : engagement porté de 12 à 15 points.

### Arbitrage n°3 — Versionnement de l'API (22/12/2026)

- **Contexte** : à la relecture de RL-042, la PO demande que toutes les routes soient versionnées
  (`/api/v1`), pour faire évoluer l'API sans casser les applications mobiles déjà installées.
- **Options** : l'intégrer à RL-042 ; le reporter en SP-03 ; créer un ticket dans SP-02.
- **Décision** (PO) : ticket à part RL-045 (1 point, Karim) dans SP-02, avant les tickets mobiles,
  pour que RL-011 appelle directement les adresses versionnées. ADR 0015 acceptée.
- **Conséquence** : engagement porté de 15 à 16 points.

### Arbitrage n°4 — Session longue du joueur (27/12/2026)

- **Contexte** : le joueur doit rester connecté entre deux parties. Une session Keycloak classique
  est trop courte. La PO a aussi remis en question Expo Go et le framework mobile avant RL-011.
- **Options** : session classique ; session longue (`offline_access`) ; formulaire dans
  l'application ; authentification maison.
- **Décision** (PO) : session longue (ADR 0017) et Expo avec un APK de développement (ADR 0016).
  RL-018 (2 points, Sarah) passe de « best effort » à l'engagement.
- **Conséquence** : engagement porté de 16 à 18 points.

### Arbitrage n°5 — Anomalie RL-055 corrigée dans le sprint (31/12/2026)

- **Contexte** : sans Keycloak, le bouton « Se connecter » reste grisé, sans message. L'anomalie
  était prévue pour SP-03 ; la PO l'a rencontrée sur son téléphone pendant l'essai de RL-014.
- **Options** : clore SP-02 et la corriger en SP-03 ; la corriger tout de suite.
- **Décision** (PO) : corrigée dans SP-02, car elle touche le bouton que RL-014 vient de modifier.
- **Conséquence** : 2 points ajoutés après la fin de l'engagement.

**En cas de retard** : RL-018 n'est plus abandonné en premier (arbitrage n°4) ; tous les tickets
engagés forment l'objectif et ne sont pas négociables.

## Notes pour la rétrospective

- **À améliorer plus tard** (21/12/2026) : les tickets se citent désormais par un lien
  `[RL-001](…)` au lieu de `#1 (RL-001)`, et les 22 tickets existants ont été convertis. L'exemple du
  champ « Pré-requis » des modèles d'issue montre encore l'ancienne forme : correction reportée,
  à condition de rester rigoureux sur les nouveaux tickets.

## Revue (31/12/2026)

**Objectif atteint** : les pages web sont auditées automatiquement, et le joueur crée son compte, se
connecte et se déconnecte depuis son téléphone.

**Démonstration** (sur un téléphone Android) :

1. création d'un compte, puis arrivée sur « Mes parties » ;
2. inscription refusée avec un e-mail déjà utilisé, par un message neutre ;
3. fermeture et réouverture de l'application : le joueur reste connecté ;
4. déconnexion, puis nouvelle connexion avec le mot de passe ;
5. service de connexion arrêté : message « Rolliste ne répond pas », puis reprise avec
   « Réessayer ».

**Indicateurs** :

| Indicateur | Valeur |
| - | - |
| Points terminés / engagés | 18 / 18, plus 5 points ajoutés (23 au total) |
| Vélocité moyenne (SP-01 : 30, SP-02 : 23) | 26,5 points |
| Anomalies trouvées et corrigées | 3 (RL-048, RL-055, RL-058) |
| ADR acceptées | 9 (0009 à 0017) |

**Limites connues** :

- les pages de connexion et d'inscription ont encore l'apparence de Keycloak (RL-043) ;
- l'acceptation des conditions d'utilisation n'existe pas encore (RL-061) ;
- l'e-mail n'est pas vérifié et le mot de passe oublié n'est pas géré (prévu après la V1) ;
- le lecteur d'écran TalkBack n'a pas été essayé.

**Points à faire valider par la cliente** :

- la forme du pseudo et la limite de changements de pseudo ;
- les textes des conditions d'utilisation et de la politique de confidentialité (RL-061) ;
- les règles de la partie, proposées par la PO pour SP-04 :
  - une partie est inactive, active, terminée ou archivée ; un MJ en a une seule active à la fois ;
  - le code d'invitation est créé à chaque activation et cesse de marcher quand le statut change ;
  - les personnages restent inscrits, mais les joueurs saisissent le nouveau code pour revenir ;
  - 6 places par défaut, avertissement au-dessus de 7, maximum technique de 10.

**Retours de la cliente** : *à compléter par Gaiane, dans le rôle de Marion Leclerc.*

## Rétrospective (31/12/2026)

**Action de SP-01** (rattraper les ADR avant le code) : **faite**. Les cinq ADR prévues étaient
acceptées le 21/12, et les suivantes ont été écrites au fil de l'eau.

### Ressenti de l'équipe

| Ressenti | Pourquoi |
| - | - |
| 😀 **Fière du résultat** | Le parcours du joueur fonctionne de bout en bout sur un vrai téléphone |
| 📈 **En progression** | Le code est mieux compris, et la PO en écrit elle-même une partie, à partir de consignes courtes |
| 😕 **Perdue par moments** | Beaucoup de notions nouvelles en même temps : Keycloak, jetons, code asynchrone, CI |
| 😤 **Freinée par la technique** | Du temps perdu sur l'environnement : liaison USB, Expo, réglages de Keycloak |

### Pratiques

| Conserver | Améliorer | Supprimer |
| - | - | - |
| Essayer chaque ticket mobile sur un vrai téléphone, avec une panne provoquée | Prévoir le cas « service injoignable » dès l'écriture du ticket (RL-055) | Croire un contrôle vert sans vérifier ce qu'il contrôle (Lighthouse auditait la page « introuvable », RL-058) |
| Écrire l'ADR avant le code | Introduire une seule notion nouvelle à la fois, expliquée par comparaison avec ce qui est connu | Laisser le Keycloak local s'écarter du fichier versionné (remplacé par `npm run env:realm`) |
| Avancer par petites étapes, avec relecture | Mettre à jour la matrice RNCP à la fin de chaque ticket (Definition of Done) | Agrandir l'engagement en cours de sprint (de 12 à 18 points) |
| Ranger le code par fonctionnalité | Affiner les tickets deux sprints à l'avance | |

**Action d'amélioration retenue pour SP-03** : mettre à jour la matrice RNCP à la fin de chaque
ticket.

### Vélocité calculée

| Sprint | Points engagés | Points terminés |
| - | - | - |
| SP-01 | 24 | 30 |
| SP-02 | 18 | 23 |
| **Moyenne** | **21** | **26,5** |

Deux sprints ne suffisent pas pour une mesure fiable : la prévision de SP-03 reste sous la moyenne.

### Objectif du prochain sprint (SP-03)

> *Le MJ crée son compte, se connecte et se déconnecte depuis le site, sur des pages de connexion aux
> couleurs de Rolliste.*

Objectif validé par la PO le 31/12/2026. Tickets pressentis : RL-012, RL-013, RL-015, RL-017, RL-019,
RL-043 et RL-065, soit 20 points. *Engagement à confirmer en planification.*
