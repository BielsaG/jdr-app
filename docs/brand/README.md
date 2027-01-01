# Identité visuelle — Rolliste

## Logo

| Fichier | Usage |
| - | - |
| [logo-rolliste.svg](logo-rolliste.svg) | Logo complet : README, écrans de connexion, supports de présentation |
| [icone-rolliste.svg](icone-rolliste.svg) | d20 seul : favicon, icône d'application, avatar |

Le nom mêle *roll* (lancer de dés) et *rôliste* (joueur de jeu de rôle). Le « O » est remplacé par
un **d20 vu de face**, le dé emblématique des règles 5e. Le premier « L » et le « E » sont volontairement
sans ornement ; seuls le « R » et le second « L » gardent le jambage décoratif de Cinzel Decorative.

Les SVG s'adaptent au **thème sombre** du système (`prefers-color-scheme`).

## Typographie

| Usage | Police | Licence |
| - | - | - |
| Logo et titres | **Cinzel Decorative**, graisse Bold (700) | SIL Open Font License 1.1 (© 2012 Natanael Gama) |
| Titres de section, noms de personnage | **Cinzel**, graisse SemiBold (600), petites capitales espacées | SIL Open Font License 1.1 |
| Texte courant et chiffres des applications | **Atkinson Hyperlegible**, Regular (400) et Bold (700) : conçue pour la lisibilité (RGAA) | SIL Open Font License 1.1 |

Dans le logo, les lettres sont **vectorisées** : la police n'a pas besoin d'être installée pour
l'afficher. Dans l'application mobile, elle sera chargée via `@expo-google-fonts/cinzel-decorative`.
Le mode de chargement côté web (React, Vite) reste à choisir.

## Direction artistique : « Grimoire nocturne »

Validée par la PO le 27/11/2026. La fantasy passe par des **détails** (typographie, filets dorés,
motif du d20) ; la structure reste **moderne** (espace, cartes, aucune texture lourde). Deux thèmes
validés : l'application suit la **préférence de l'utilisateur** (réglage du système, modifiable
dans l'application). Sans préférence, le thème **sombre** s'applique, pour les salles peu éclairées
(besoin B-18).

Aperçu de référence : [apercu-direction-artistique.html](apercu-direction-artistique.html), à
ouvrir dans un navigateur. Sa capture sert de référence visuelle aux prompts Figma.

### Couleurs

Palette de la **maquette V1**, utilisée par l'application joueur, le site MJ et les pages de connexion.
Elle remplace celle du 27/11/2026, encore visible dans l'aperçu. La charte va encore évoluer : dans le
code, ces valeurs sont toujours des variables, jamais écrites dans un composant.

| Rôle | Thème sombre (défaut) | Thème clair |
| - | - | - |
| Fond | `#1A1216` | `#F4ECD8` |
| Surface (cartes) | `#261B22` | `#FBF6EA` |
| Surface surélevée | `#32242C` | `#EADFC6` |
| Bordures | `#45333D` | `#D4C4A0` |
| Texte | `#F0E6EC` | `#241A26` |
| Texte secondaire | `#BFAEB8` | `#5B4E5E` |
| Accent d'action | `#C77DE6` | `#8A2B9E` |
| Bouton principal : fond | `#43195A` | `#6E2382` |
| Bouton principal : bordure | `#C9A55C` | `#7E5A1A` |
| Bouton principal : texte | `#F6EAD0` | `#FBF3E0` |
| Or (liens, niveau, ornements, « modifié par le MJ ») | `#C9A55C` | `#7E5A1A` |
| Erreur, danger | `#F07A7A` | `#B0302E` |
| Réussite, santé | `#8FCB6B` | `#3F6E22` |
| MJ, avertissement | `#F2A65A` | `#9A4F12` |
| Dé du logo | `#E5534B` | `#B3261E` |

Logo : lettres en `#EDE6F2` (sombre) ou `#1F1A24` (clair), dé en couleur « Dé du logo », face du dé
dans la même couleur à 16 % d'opacité (sombre) ou 10 % (clair).

Contrastes vérifiés au niveau AA (WCAG 2.1) sur les pages de connexion (axe, 01/01/2027). Une
information n'est jamais portée par la couleur seule : toujours une icône ou un libellé en plus.

### Formes et ornements

- **Coins arrondis : 6 px** pour les cartes, tuiles et badges. Seuls les avatars sont ronds.
  Valeur paire, pour un rendu net sur les écrans à densité 1,5× et 3× (5 px donnerait des demi-pixels).
- **Boutons principaux en forme de lame** (extrémités en pointe), **sans aucun arrondi** : jamais de
  forme de pilule (décision de la PO du 12/12/2026, confirmée le 22/12/2026).
- Filets dorés fins (1 px, opacité 50 %) avec un petit losange au centre pour séparer les sections.
- d20 du logo en filigrane (opacité ~6 %) et léger dégradé violet dans l'en-tête de fiche.
- Ombres très douces ; aucune texture (parchemin, bois) : plus élégant et plus léger (écoconception).
- Courte animation de dé au lancer.

### Icônes et illustrations

- Icônes d'interface : **Lucide**, en contour ([ADR 0007](../adr/0007-icones-lucide.md)).
- Emblèmes de classe : illustrations simples réalisées à part (artistes bénévoles ou images libres
  de droits), remplaçables par une image choisie par le joueur.

## Régénérer le logo

```bash
pip install fonttools
python docs/brand/source/generate-logo.py CinzelDecorative-Bold.ttf \
  docs/brand/logo-rolliste.svg docs/brand/icone-rolliste.svg
```

Le fichier de police n'est pas versionné. Il se télécharge depuis
[Google Fonts](https://github.com/google/fonts/tree/main/ofl/cinzeldecorative).
