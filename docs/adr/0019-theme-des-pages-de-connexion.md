# 0019 — Pages de connexion aux couleurs de Rolliste : thème Keycloak en CSS

- **Statut** : Acceptée (2027-01-01)
- **Date** : 2027-01-01
- **Décideurs** : Gaiane (PO), Sarah (front web et mobile), Karim (Tech Lead)
- **Issue** : BielsaG/rolliste#43 (RL-043) ; complète l'ADR 0012

## Contexte

- Les pages de connexion et d'inscription sont affichées par Keycloak (ADR 0012), pour le joueur comme
  pour le MJ. Elles ont encore l'apparence de Keycloak, ce qui peut faire douter l'utilisateur au moment
  de saisir son mot de passe.
- Elles doivent suivre la direction artistique de Rolliste, en thème sombre et clair, rester en français
  et être accessibles (RGAA).
- Les boutons de connexion par un autre compte (Google, Discord…) arriveront après la V1.
- Keycloak est mis à jour souvent, y compris pour des raisons de sécurité : le thème ne doit pas
  compliquer ces mises à jour.

## Options envisagées

| Option | Avantages | Inconvénients |
| - | - | - |
| **A. Thème qui étend `keycloak.v2`, en CSS** | Aucune dépendance ni étape de build ; les pages, leur sécurité et leur accessibilité restent celles de Keycloak ; toutes les pages sont couvertes, même les erreurs ; emplacement des autres comptes déjà prévu ; méthode recommandée par Keycloak | Structure des pages imposée ; le CSS dépend de classes (PatternFly) qui peuvent changer à une version majeure |
| B. Thème avec nos propres gabarits (FreeMarker) | Liberté totale sur la structure | Gabarits à comparer et à corriger à chaque mise à jour de Keycloak ; un langage de plus ; risque d'oublier un correctif de sécurité |
| C. Keycloakify (pages en React) | Liberté totale, en React, que l'équipe connaît ; licence MIT, projet actif | Une dépendance et un build de plus pour trois écrans ; les pages à maintenir nous reviennent ; JavaScript nécessaire pour afficher le formulaire |

## Décision

**Option A**, un thème `rolliste` qui étend `keycloak.v2` :

- **CSS, logo et textes** seulement. Un gabarit n'est remplacé que si un besoin est impossible en CSS, et
  ce choix est alors noté ici.
- **Un gabarit remplacé : `footer.ftl`.** Keycloak le fournit vide pour cet usage : aucun code de
  connexion n'est donc copié. Il contient le panneau d'ambiance de la maquette (texte différent pour le
  MJ et le joueur) et les boutons Google, Steam, Discord, Facebook et X, **inactifs et annoncés
  « Bientôt disponible »**. Un vrai bouton viendra de Keycloak quand le fournisseur sera configuré.
  Steam n'utilise pas OpenID Connect : il demandera une extension de Keycloak.
- **Couleurs** : celles de la maquette, déjà utilisées par l'application joueur et le site MJ. Le thème
  clair ou sombre suit le réglage de l'appareil, comme Keycloak le permet.
- **Polices** : Cinzel (titres) et Atkinson Hyperlegible (texte), servies par Keycloak lui-même. Aucun
  appel à Google Fonts : l'adresse IP de l'utilisateur ne part pas chez un tiers (RGPD).
- **Valeurs regroupées** : la charte graphique va encore évoluer. Toutes les valeurs (couleurs, polices,
  tailles, espaces, arrondis, logo) sont des variables dans un seul fichier, `tokens.css` ; l'autre
  feuille, `rolliste.css`, les applique aux composants de Keycloak sans contenir de valeur de la charte.
- **CSS simple, sans Sass** : les variables CSS changent à l'affichage (thème clair ou sombre) et
  Keycloak utilise déjà les siennes, que le thème remplace. Celles de Sass disparaissent à la
  compilation, et Sass ajouterait une étape de build.
- **Emplacement** : `docker/keycloak-theme/rolliste/login/` dans le dépôt rolliste, monté dans le
  conteneur local. En production, il sera ajouté à l'image de Keycloak.
- **Activation** : `loginTheme` dans `realm-rolliste.json`.

## Conséquences

- **Coût** : aucun en argent.
- À chaque mise à jour **majeure** de Keycloak, regarder les pages de connexion et d'inscription.
- La structure des pages peut différer légèrement de la maquette : elle reste celle de Keycloak.
- Restent hors de ce ticket, car ils demandent autre chose qu'un habillage : « Mot de passe oublié »
  (serveur d'e-mails), « Rester connecté » et l'acceptation des conditions d'utilisation (RL-061).
- Si l'apparence voulue devenait impossible en CSS, Keycloakify resterait possible sans toucher aux
  applications.

## Sources

- Keycloak, personnaliser les thèmes : <https://www.keycloak.org/ui-customization/themes>
- Keycloakify : <https://docs.keycloakify.dev/>
