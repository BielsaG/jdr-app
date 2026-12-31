# Équipe projet Rolliste (fictive)

> **Statut : v5, 2026-12-31.** Équipe de **réalisation** de 3 personnes à la sortie du cadrage
> (voir §9). La v3 (équipe de cadrage à 9 personnes) est archivée dans
> [docs/archives/cadrage-initial-2026-11/agile/equipe-v3.md](../archives/cadrage-initial-2026-11/agile/equipe-v3.md).
> Compétences visées : BC03.1, BC03.4, BC03.5 (et BC01.9 via les coûts journaliers).
> Tous les personas sont **fictifs**, à l'exception de Gaiane Bielsa. Toute ressemblance avec des
> personnes réelles serait fortuite.

## 1. Cadre organisationnel

| Élément | Choix |
| - | - |
| Structure | **Forge & Pixel** (fictive), agence de développement, Lyon |
| Équipe | **Autonome et pluridisciplinaire**, 3 personnes : produit, développement (back, web, mobile), qualité et exploitation sont couverts dans l'équipe, au prix de **doubles casquettes** (§2) |
| Commanditaire | Persona fictif externe : **Marion Leclerc**, présidente de l'association fictive *La Guilde du Dé* (Lyon). Gaiane joue ce rôle pendant les échanges client, mais il reste distinct de celui de PO (voir §7) |
| Méthode | Scrum, avec un tableau Kanban pour visualiser le flux (détail dans [methode.md](methode.md)) |
| Langue de travail | **Français** partout, à l'écrit et à l'oral ; code en anglais |

## 2. Composition (3 personnes)

| Persona | Rôle | Doubles casquettes | Profil | Lieu | Alloc. | Coût jour. fictif |
| - | - | - | - | - | - | - |
| **Gaiane Bielsa** (réelle) | **Product Owner et cheffe de projet** | **Développement** (React, Expo, environ 4 points par sprint), **recette** et **animation des rituels** | Vision produit, backlog, relation client, pilotage (planning, budget, staffing, compétences). Maquettes et wireframes réalisés pendant le cadrage. Premier contact des bêta-testeurs (support N1) | Lyon | 100 % | 600 € |
| **Karim Benali** | Tech Lead / Architecte, Dev Back senior | **DevOps** (CI/CD, Docker, environnements) | NestJS, PostgreSQL, 10 ans d'expérience. Garant de l'architecture et des ADR. En télétravail depuis Montréal | Montréal | 100 % | 650 € |
| **Sarah Lefèvre** | Dev Front (web et mobile) | **UI et design system**, tests de bout en bout | React et Expo, 5 ans d'expérience, **référente accessibilité**. Malentendante appareillée (RQTH) | Lyon | 100 % | 500 € |

Taille conforme au Scrum Guide (10 personnes au plus). Le support suit le principe « *you build
it, you run it* » : Gaiane assure le N1, Karim et Sarah assurent le N2 à tour de rôle (BC04.7).

**Capacité théorique d'un sprint** (2 semaines, 10 jours) : Sarah à plein temps, Karim à
environ 70 % sur le code (architecture, revues, DevOps) et Gaiane à environ 20 %, soit ≈ 19 jours
de développement.
**Vélocité** : mesurée à chaque revue de sprint (voir [sprints/](sprints/)).

## 3. Cartographie des compétences (grille de 1 à 4)

1 = notions · 2 = autonome sur des tâches simples · 3 = autonome · 4 = expert, peut former.

| Compétence | Gaiane | Karim | Sarah |
| - | - | - | - |
| NestJS / Node.js | 3 | 4 | 2 |
| PostgreSQL | 3 | 4 | 1 |
| Temps réel (WebSocket) | 2 | 2 | 2 |
| React (web) | 3 | 1 | 4 |
| React Native / Expo | 2 | – | **2** |
| Keycloak / OIDC | 2 | 3 | 1 |
| Tests automatisés (unitaires, BDD, Playwright) | 3 | 3 | 3 |
| CI/CD, Docker | 3 | **3** | 1 |
| Sécurité (OWASP) | 3 | 3 | 2 |
| Accessibilité (RGAA) | 2 | 1 | **4** |
| UX / UI, design system | 3 | – | 3 |
| Facilitation agile | 2 | 2 | 2 |
| Règles JDR / DRAGONS | 4 | 1 | 1 |

**Écarts identifiés**, qui alimentent le plan de compétences (§6) :

1. Personne n'atteint le niveau 3 en React Native / Expo, alors que Sarah porte le mobile.
2. Personne n'atteint le niveau 3 en temps réel, au cœur des parties.
3. L'architecture, le back et le DevOps reposent sur Karim seul (risque de personne unique).
4. Pas de testeur dédié : la recette repose sur la PO et sur l'automatisation.
5. La connaissance du domaine du JDR est faible chez tous, sauf la PO.

## 4. Responsabilités (RACI simplifié)

R = réalise · A = approuve (un seul par ligne) · C = consulté · I = informé.

| Activité | Cliente | PO (Gaiane) | Tech Lead (Karim) | Dev Front (Sarah) |
| - | - | - | - | - |
| Expression et validation du besoin | A | R | C | I |
| Priorisation du backlog | C | A/R | C | I |
| Rédaction des tickets | – | A/R | C | C |
| Planning, budget, reporting client | I | A/R | C | – |
| Choix d'architecture (ADR) | – | C | A/R | C |
| Design system et écrans | C | A | C | R |
| Développement d'un ticket | – | R (front) | A/R (back) | R (front) |
| Scénarios BDD et recette | C | A/R | C | C |
| Mise en production | I | A | R | C |
| Traitement d'une anomalie en production | I | A/R (N1) | R | R |
| Animation des rituels | – | A/R | C | C |

## 5. Management et communication

### Styles managériaux par situation (modèle situationnel de Hersey et Blanchard)

En tant que cheffe de projet, Gaiane adapte son style à la maturité de chacun **sur la mission
confiée** :

| Persona | Situation | Style | Concrètement |
| - | - | - | - |
| Sarah (mobile) | Experte en React web, débute avec Expo | **Persuasif** | Expliquer le pourquoi des choix, tickets mobile découpés finement, essais fréquents sur un vrai téléphone |
| Sarah (web, accessibilité) | Experte autonome | **Délégatif** | Ownership de l'accessibilité et du design system, objectifs fixés et moyens libres |
| Karim (DevOps) | Expert en architecture, nouveau périmètre DevOps | **Participatif** | Co-construction de la CI et des environnements ; délégatif sur l'architecture |

### Contexte international (Karim, Montréal)

- **Décalage de 6 heures** : rituels et points communs placés entre 14 h et 18 h, heure de Lyon ;
  le reste se fait à l'écrit, de façon asynchrone.
- **Écrit d'abord** : décisions dans les ADR, comptes rendus et tickets complets, pour que chacun
  avance sans attendre la réponse de l'autre.
- **Différences culturelles** : vocabulaire québécois et français (glossaire commun), jours fériés
  différents pris en compte en planification, accord de fonctionnement co-écrit au sprint 1.
- Venue à Lyon une semaine par trimestre (revue, rétrospective, atelier d'équipe).

### Aménagements (Sarah, RQTH, malentendante)

- Sous-titrage automatique sur toutes les visios ;
- compte rendu écrit systématique ;
- daily hybride (tour de table écrit sur le canal d'équipe, puis échange oral court) ;
- casque adapté financé dans le cadre de la RQTH.

### Outils

GitHub (issues, PR, Projects) comme source de vérité ; canal d'équipe asynchrone ; visio pour les
rituels ; comptes rendus dans `docs/agile/`.

## 6. Plan de compétences

| Besoin | Réponse | Échéance |
| - | - | - |
| React Native / Expo (niveau 3 visé pour Sarah) | Parcours de formation Expo, tickets mobile découpés finement | Sprints 1 à 3 |
| Temps réel (niveau 3 visé pour Karim) | Formation Socket.IO et prototype avant les tickets de séance | Avant le premier sprint temps réel |
| DevOps (risque de personne unique) | Montée en compétence de Karim ; documentation des environnements ; Gaiane en suppléante | Sprints 1 à 2 |
| Domaine du JDR | Atelier « découverte de DRAGONS » animé par la PO : une partie d'initiation | Sprint 1 |
| Accessibilité pour tous | Atelier RGAA animé par Sarah | Sprint 1 |
| Facilitation (Gaiane) | Formation Scrum Master courte | Sprint 1 |

## 7. Points de vigilance sur les rôles

- **PO ≠ cliente.** La PO représente la cliente dans l'équipe, mais ne valide pas à sa place.
  Les validations (cadrage, recettes, démonstrations) sont faites par le persona commanditaire et
  tracées dans un compte rendu.
- **PO et cheffe de projet.** En Scrum pur, le PO ne manage pas l'équipe, qui s'auto-organise. Le
  référentiel (BC03.4) demande pourtant de « piloter l'équipe ». D'où la double casquette PO et
  cheffe de projet, fréquente en entreprise : pilotage du planning, du budget, du staffing et des
  compétences. Les développeurs restent maîtres de la façon de réaliser.
- **PO et animatrice des rituels.** Le Scrum Guide sépare ces responsabilités ; une équipe de 3 les
  cumule. Parade : Karim ou Sarah anime la rétrospective quand le sujet porte sur le rôle de la PO.
- **PO, développeuse et recette.** Personne ne valide son propre ticket : il est d'abord vérifié par
  une personne qui ne l'a pas développé (Karim ou Sarah pour ceux de Gaiane), puis la PO fait la
  recette. La part de développement de la PO reste limitée, pour garder du temps au backlog et à la
  cliente.
- **Doubles casquettes.** Chaque cumul (Gaiane développement, recette et rituels, Karim DevOps, Sarah web et
  mobile) est un risque de surcharge, suivi dans la vélocité et dans la matrice des risques.

## 8. Lien entre l'équipe fictive et la réalisation réelle

Toute la réalisation est faite par Gaiane, **en décalé**, à son rythme. La simulation porte sur
l'**organisation**, pas sur le volume de travail.

- **On estime en points de complexité** (Fibonacci), une unité indépendante de qui réalise.
- **Scénario « équipe »** : la vélocité mesurée (voir les revues de sprint) convertit les
  points en jours-homme, puis en coûts. Elle sert au budget (BC01.9) et au planning présenté à la
  cliente (BC03.1).
- **Scénario « réel »** : les sprints sont réalisés en décalé ; un sprint se termine quand son
  contenu est fait ou arbitré. Les écarts servent au pilotage et aux arbitrages (BC03.2, BC03.3).
- Chaque issue est attribuée à un **persona porteur** (étiquette `persona:karim`, etc.).

## 9. Historique : de l'équipe de cadrage à l'équipe de réalisation

| Date | Événement | Motif |
| - | - | - |
| 2026-11-20 | Équipe de cadrage à 9 personnes (v3) | Besoins du cadrage : recherche utilisateur, facilitation des ateliers, étude de l'hébergement |
| 2026-12-15 | Équipe de réalisation à 3 personnes | Fin du cadrage : équipe à la taille du produit et de son budget. Les autres membres sont réaffectés à d'autres projets de l'agence ; leurs rôles sont repris en doubles casquettes (§2) |

**Correction du 31/12/2026** : la v4 de ce document prévoyait 5 personnes. La PO a ramené l'équipe à
3, plus simple à piloter et à présenter. Le choix est appliqué à toute la réalisation, depuis SP-01
(tickets, ADR et comptes rendus de sprint).

Les documents du cadrage (sprint SP-00.1, guides d'entretien, état de l'existant) gardent les
noms de l'équipe de l'époque.
