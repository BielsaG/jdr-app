# 0009 — Barrières de qualité avant fusion

- **Statut** : Acceptée (décision de la PO le 2026-12-19)
- **Date** : 2026-12-19
- **Décideurs** : Gaiane (PO), Karim (Tech Lead), Sarah (front web), Paul (QA)
- **Issues** : BielsaG/rolliste#4 (CI), #23 (SonarQube Cloud), #24 (Lighthouse)

## Contexte

- Le code est dans un dépôt **public** et une seule développeuse y travaille : la qualité doit être
  vérifiée par des machines à chaque PR, pas de mémoire.
- La Definition of Done vise l'accessibilité **RGAA / WCAG 2.1 AA**.
- Demande de la PO : aucune fusion possible avec un score inférieur à 80.
- Décision rattrapée : la CI et SonarQube Cloud tournent déjà depuis SP-01 (RL-004, RL-023) ;
  Lighthouse arrive en SP-02 (RL-024).

## Options envisagées

| Option | Avantages | Inconvénients |
| - | - | - |
| A. CI simple (lint, tests), sans seuil bloquant | Rapide à mettre en place | Rien n'empêche de fusionner du code fragile ou inaccessible |
| B. CI + SonarQube Cloud bloquant | Bugs, failles, couverture et duplication vérifiés à chaque PR | Ne voit que le code : ni la page affichée ni l'accessibilité |
| **C. B + Lighthouse CI bloquant** | Vérifie aussi la page construite : performance, accessibilité, bonnes pratiques | Environ 2 minutes de plus par PR ; ne couvre qu'une partie du RGAA |
| D. C + tests d'accessibilité axe-core dans les tests de bout en bout | Vérifie l'accessibilité sur les vrais parcours, après connexion | Demande des tests Playwright, qui n'existent pas encore |

## Décision

**Option C maintenant, puis D avec le premier test Playwright.**

Une PR ne peut être fusionnée dans une branche de sprint ou dans `main` que si tous les contrôles
obligatoires passent (règles du dépôt GitHub) :

| Contrôle | Outil | Seuil |
| - | - | - |
| Secrets | gitleaks | Aucun secret détecté |
| Qualité | ESLint, Prettier, TypeScript | Aucune erreur |
| Build | Nx | Toutes les applications touchées se construisent |
| Tests | Vitest, Jest (mobile) | Tous les tests passent |
| Analyse du code | SonarQube Cloud, barrière « Sonar way » | Sur le nouveau code : couverture ≥ 80 %, duplication ≤ 3 %, notes A en fiabilité, sécurité et maintenabilité, points sensibles tous relus |
| Pages web | Lighthouse CI (site MJ et version web de l'application joueur) | Performance ≥ 80, accessibilité ≥ 90, bonnes pratiques ≥ 90 ; SEO non mesuré (pages derrière une connexion) |

## Conséquences

- **Coût en argent : aucun.** GitHub Actions est gratuit pour un dépôt public avec les machines
  standard ; SonarQube Cloud aussi.
- **Coût en temps** : environ 2 minutes de plus par PR pour Lighthouse.
- **Limites** :
  - un score Lighthouse de 100 ne garantit pas l'accessibilité : clavier, ordre de tabulation et
    lecteur d'écran restent à vérifier à la main lors de la recette ;
  - l'application native n'est pas auditée, seulement sa version web ;
  - SonarQube Cloud ignore la couverture et la duplication tant qu'une PR ajoute moins de 20 lignes.
- **Faux positif** : il bloque la fusion. On corrige le code, ou Karim marque l'alerte dans
  SonarQube Cloud avec une justification écrite. Un seuil ne baisse jamais sans nouvelle ADR.
- Les rapports Lighthouse sont gardés en artefacts de la CI.

## Sources

- SonarQube Cloud, barrières de qualité et « Sonar way » :
  <https://docs.sonarsource.com/sonarqube-cloud/standards/managing-quality-gates/introduction-to-quality-gates>
- Lighthouse CI, configuration des seuils (`assert`, `minScore`) :
  <https://googlechrome.github.io/lighthouse-ci/docs/configuration.html>
- Calcul du score d'accessibilité Lighthouse (basé sur axe-core) :
  <https://developer.chrome.com/docs/lighthouse/accessibility/scoring>
- Limites d'un score de 100 (Lighthouse 11) : <https://developer.chrome.com/blog/lighthouse-11-0>
- Facturation de GitHub Actions (gratuit pour un dépôt public) :
  <https://docs.github.com/billing/managing-billing-for-github-actions/about-billing-for-github-actions>
- Règles du dépôt GitHub (rulesets) :
  <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets>
