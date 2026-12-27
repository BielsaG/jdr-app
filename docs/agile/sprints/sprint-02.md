# Sprint SP-02 — du 21/12/2026 au 03/01/2027

> Sprint de deux semaines simulées, réalisé en décalé (voir [methode.md](../methode.md)).

## Planification (19/12/2026)

**Participants** : Gaiane (PO), Karim (Tech Lead), Jonas (en anglais), Sarah, Paul (facilitateur).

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
| RL-011 | Connexion joueur | Jonas | 3 |
| RL-014 | Inscription joueur | Jonas | 2 |
| RL-016 | Déconnexion joueur | Jonas | 1 |
| | **Engagement** | | **12** |
| RL-018 | Renouvellement de session joueur (best effort) | Jonas | 2 |
| RL-038 | Rangement du fichier Docker Compose — ajouté le 21/12 | Karim | 1 |
| RL-042 | Profil local du joueur et tag — découpé de RL-010 le 21/12 | Jonas | 3 |
| RL-045 | Préfixe `/api/v1` sur toutes les routes — ajouté le 22/12 | Karim | 1 |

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
  profil local et le tag passent dans RL-042 (3 points, Jonas). Le tag suit le modèle du BattleTag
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
  RL-018 (2 points, Jonas) passe de « best effort » à l'engagement.
- **Conséquence** : engagement porté de 16 à 18 points.

**En cas de retard** : RL-018 n'est plus abandonné en premier (arbitrage n°4) ; tous les tickets
engagés forment l'objectif et ne sont pas négociables.

## Notes pour la rétrospective

- **À améliorer plus tard** (21/12/2026) : les tickets se citent désormais par un lien
  `[RL-001](…)` au lieu de `#1 (RL-001)`, et les 22 tickets existants ont été convertis. L'exemple du
  champ « Pré-requis » des modèles d'issue montre encore l'ancienne forme : correction reportée,
  à condition de rester rigoureux sur les nouveaux tickets.

*Summary for Jonas: SP-02 goal is automated quality and accessibility checks (Lighthouse), and
player sign-up, login and logout on the phone. GM side moves to SP-03. Overdue ADRs come first.*
