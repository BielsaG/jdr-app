# Équipe projet Rolliste (fictive)

> **Statut : v4, 2026-12-15.** Équipe de **réalisation** resserrée à 5 personnes à la sortie du
> cadrage (voir §9). La v3 (équipe de cadrage à 9 personnes) est archivée dans
> [docs/archives/cadrage-initial-2026-11/agile/equipe-v3.md](../archives/cadrage-initial-2026-11/agile/equipe-v3.md).
> Compétences visées : BC03.1, BC03.4, BC03.5 (et BC01.9 via les coûts journaliers).
> Tous les personas sont **fictifs**, à l'exception de Gaiane Bielsa. Toute ressemblance avec des
> personnes réelles serait fortuite.

## 1. Cadre organisationnel

| Élément | Choix |
| - | - |
| Structure | **Forge & Pixel** (fictive), agence de développement, Lyon |
| Équipe | **Autonome et pluridisciplinaire**, 5 personnes : produit, développement (back, web, mobile), qualité et exploitation sont couverts dans l'équipe, au prix de **doubles casquettes** (§2) |
| Commanditaire | Persona fictif externe : **Marion Leclerc**, présidente de l'association fictive *La Guilde du Dé* (Lyon). Gaiane joue ce rôle pendant les échanges client, mais il reste distinct de celui de PO (voir §7) |
| Méthode | Scrum, avec un tableau Kanban pour visualiser le flux (détail dans [methode.md](methode.md)) |
| Langue de travail | **Français** partout (documentation, issues, PR, commits) ; **anglais** pour les rituels oraux avec Jonas (voir §5) |

## 2. Composition (5 personnes)

| Persona | Rôle | Doubles casquettes | Profil | Lieu | Alloc. | Coût jour. fictif |
| - | - | - | - | - | - | - |
| **Gaiane Bielsa** (réelle) | **Product Owner et cheffe de projet** | — | Vision produit, backlog, relation client, pilotage (planning, budget, staffing, compétences). Maquettes et wireframes réalisés pendant le cadrage | Lyon | 100 % | 600 € |
| **Karim Benali** | Tech Lead / Architecte, Dev Back senior | **DevOps** (CI/CD, Docker, environnements) | NestJS, PostgreSQL, 10 ans d'expérience. Garant de l'architecture et des ADR | Lyon | 100 % | 650 € |
| **Jonas Weber** | Dev full-stack confirmé | **Mobile** (Expo) | Node.js et temps réel, 5 ans d'expérience. Germanophone, anglais courant ; **lit le français (B1), ne le parle pas**. Télétravail depuis Berlin | Berlin | 100 % | 550 € |
| **Sarah Lefèvre** | Dev Front Web (React) | **UI et design system** | 5 ans d'expérience, **référente accessibilité**. Malentendante appareillée (RQTH) | Lyon | 100 % | 500 € |
| **Paul Martin** | QA et support N1 | **Facilitateur Scrum** (Scrum Master à temps partiel) | Scénarios BDD, Playwright, cahier de recettes ; premier contact des bêta-testeurs | Lyon | 100 % | 450 € |

Taille conforme au Scrum Guide (10 personnes au plus). Le support suit le principe « *you build
it, you run it* » : Paul assure le N1 et les développeurs assurent le N2 par rotation
hebdomadaire (BC04.7).

**Capacité théorique d'un sprint** (2 semaines, 10 jours) : trois développeurs, dont Karim à
environ 70 % sur le code (architecture, revues, DevOps), soit ≈ 27 jours de développement, plus
la QA. **Vélocité de départ estimée : 20 points**, corrigée après chaque sprint.

## 3. Cartographie des compétences (grille de 1 à 4)

1 = notions · 2 = autonome sur des tâches simples · 3 = autonome · 4 = expert, peut former.

| Compétence | Gaiane | Karim | Jonas | Sarah | Paul |
| - | - | - | - | - | - |
| NestJS / Node.js | 3 | 4 | 3 | 2 | 1 |
| PostgreSQL | 3 | 4 | 3 | 1 | 2 |
| Temps réel (WebSocket) | 2 | 2 | 4 | 2 | 1 |
| React (web) | 3 | 1 | 2 | 4 | 1 |
| React Native / Expo | 2 | – | **2** | 2 | 1 |
| Keycloak / OIDC | 2 | 3 | 2 | 1 | 1 |
| Tests automatisés (unitaires, BDD, Playwright) | 3 | 3 | 3 | 3 | 4 |
| CI/CD, Docker | 3 | **3** | 2 | 1 | 2 |
| Sécurité (OWASP) | 3 | 3 | 2 | 2 | 2 |
| Accessibilité (RGAA) | 2 | 1 | 1 | **4** | 3 |
| UX / UI, design system | 3 | – | – | 3 | 1 |
| Facilitation agile | 2 | 2 | 1 | 2 | 3 |
| Règles JDR / DRAGONS | 4 | 1 | 1 | 1 | 1 |
| Français | 4 | 4 | **2 (écrit)** | 4 | 4 |
| Anglais | **1** | 3 | 4 | 2 | 2 |

**Écarts identifiés**, qui alimentent le plan de compétences (§6) :

1. Personne n'atteint le niveau 3 en React Native / Expo, alors que Jonas porte le mobile.
2. Le DevOps repose sur Karim seul, qui n'est pas expert (risque de personne unique).
3. Plus de designer dans l'équipe : l'UI repose sur Sarah et sur les maquettes de la PO.
4. La connaissance du domaine du JDR est faible chez tous, sauf la PO.
5. Jonas ne parle pas français, alors que la cliente communique en français.
6. La PO a un niveau d'anglais basique, alors que les rituels oraux avec Jonas sont en anglais.

## 4. Responsabilités (RACI simplifié)

R = réalise · A = approuve (un seul par ligne) · C = consulté · I = informé.

| Activité | Cliente | PO (Gaiane) | Tech Lead (Karim) | Devs (Jonas, Sarah) | QA (Paul) |
| - | - | - | - | - | - |
| Expression et validation du besoin | A | R | C | I | I |
| Priorisation du backlog | C | A/R | C | I | I |
| Rédaction des tickets | – | A/R | C | C | C |
| Planning, budget, reporting client | I | A/R | C | – | – |
| Choix d'architecture (ADR) | – | C | A/R | C | C |
| Design system et écrans | C | A | C | R (Sarah) | C |
| Développement d'un ticket | – | C | A | R | C |
| Scénarios BDD et recette | C | A | C | C | R |
| Mise en production | I | A | R | C | C |
| Traitement d'une anomalie en production | I | A | R | R | R (N1) |
| Animation des rituels | – | C | C | C | A/R |

## 5. Management et communication

### Styles managériaux par situation (modèle situationnel de Hersey et Blanchard)

En tant que cheffe de projet, Gaiane adapte son style à la maturité de chacun **sur la mission
confiée** :

| Persona | Situation | Style | Concrètement |
| - | - | - | - |
| Jonas (mobile) | Compétent en back, débute avec Expo, à distance, étranger au domaine du JDR | **Persuasif** | Expliquer le pourquoi des règles métier, tickets mobile découpés finement, binôme avec Sarah sur React, points individuels réguliers |
| Karim (DevOps) | Expert en architecture, nouveau périmètre DevOps | **Participatif** | Co-construction de la CI et des environnements ; délégatif sur l'architecture |
| Paul (facilitation) | Expert QA, nouveau rôle de facilitateur | **Participatif** | Préparer ensemble les premiers rituels, puis le laisser animer |
| Sarah | Experte autonome (front, accessibilité) | **Délégatif** | Ownership de l'accessibilité et du design system, objectifs fixés et moyens libres |

### Contexte international (Jonas, Berlin)

| Support | Langue | Justification |
| - | - | - |
| Code (identifiants) | Anglais | Standard du métier |
| Issues, PR, commits, revues de code | **Français** simple, avec des modèles d'issue et de PR | Jonas lit le français écrit (B1) ; la PO, la cliente et le jury sont francophones |
| Rituels oraux avec Jonas | Anglais | Jonas ne parle pas français |
| Commentaires de code, OpenAPI | Français | Relecture facilitée pour la cliente, la PO et le jury |
| Documentation, échanges client | Français | La cliente et le jury sont francophones |

- Même fuseau horaire (CET) ; venue à Lyon une semaine par trimestre (revue, rétrospective,
  atelier d'équipe).
- Attention aux différences culturelles : communication allemande plus directe ; accord de
  fonctionnement d'équipe co-écrit au sprint 1.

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
| React Native / Expo (niveau 3 visé pour Jonas) | Parcours de formation Expo, binôme avec Sarah (React), tickets mobile découpés finement | Sprints 1 à 3 |
| DevOps (risque de personne unique) | Montée en compétence de Karim ; documentation des environnements ; Jonas en suppléant | Sprints 1 à 2 |
| UI sans designer | Sarah s'appuie sur les maquettes et la direction artistique validées ; Amara (UX, autre projet de l'agence) sollicitée ponctuellement pour les tests utilisateurs | Continu |
| Domaine du JDR | Atelier « découverte de DRAGONS » animé par la PO : une partie d'initiation | Sprint 1 |
| Accessibilité pour tous | Atelier RGAA animé par Sarah | Sprint 1 |
| Facilitation (Paul) | Formation Scrum Master courte, accompagnement de la PO sur les premiers rituels | Sprint 1 |
| Français pour Jonas (facultatif) | Cours financés par l'agence, à son initiative | Continu |
| Anglais pour la PO | Glossaire technique FR/EN, cours d'anglais professionnel (CPF), pratique dans les rituels avec Jonas | Continu |

## 7. Points de vigilance sur les rôles

- **PO ≠ cliente.** La PO représente la cliente dans l'équipe, mais ne valide pas à sa place.
  Les validations (cadrage, recettes, démonstrations) sont faites par le persona commanditaire et
  tracées dans un compte rendu.
- **PO et cheffe de projet.** En Scrum pur, le PO ne manage pas l'équipe, qui s'auto-organise. Le
  référentiel (BC03.4) demande pourtant de « piloter l'équipe ». D'où la double casquette PO et
  cheffe de projet, fréquente en entreprise : pilotage du planning, du budget, du staffing et des
  compétences. Les développeurs restent maîtres de la façon de réaliser.
- **QA et facilitateur.** Paul anime les rituels sans arbitrer le contenu (rôle de la PO) ni la
  technique (rôle de l'équipe). Le cumul est surveillé en rétrospective : si la recette prend du
  retard, la facilitation passe en rotation.
- **Doubles casquettes.** Chaque cumul (Karim DevOps, Jonas mobile, Sarah UI) est un risque de
  surcharge, suivi dans la vélocité et dans la matrice des risques.

## 8. Lien entre l'équipe fictive et la réalisation réelle

Toute la réalisation est faite par Gaiane, **en décalé**, à son rythme. La simulation porte sur
l'**organisation**, pas sur le volume de travail.

- **On estime en points de complexité** (Fibonacci), une unité indépendante de qui réalise.
- **Scénario « équipe »** : la vélocité théorique (20 points par sprint au départ) convertit les
  points en jours-homme, puis en coûts. Elle sert au budget (BC01.9) et au planning présenté à la
  cliente (BC03.1).
- **Scénario « réel »** : les sprints sont réalisés en décalé ; un sprint se termine quand son
  contenu est fait ou arbitré. Les écarts servent au pilotage et aux arbitrages (BC03.2, BC03.3).
- Chaque issue est attribuée à un **persona porteur** (étiquette `persona:karim`, etc.).

## 9. Historique : de l'équipe de cadrage à l'équipe de réalisation

| Date | Événement | Motif |
| - | - | - |
| 2026-11-20 | Équipe de cadrage à 9 personnes (v3) | Besoins du cadrage : recherche utilisateur, facilitation des ateliers, étude de l'hébergement |
| 2026-12-15 | Équipe de réalisation à 5 personnes (v4) | Fin du cadrage ; équipe plus crédible pour la taille du produit et son budget. Thomas (Scrum Master), Amara (UX/UI), Yuki (DevOps) et Hugo (alternant mobile) sont réaffectés à d'autres projets de l'agence ; leurs rôles sont repris en doubles casquettes (§2) |

Les documents du cadrage (sprint SP-00.1, guides d'entretien, état de l'existant) gardent les
noms de l'équipe de l'époque.
