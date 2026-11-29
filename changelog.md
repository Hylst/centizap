# Centizap : Changelog

## 2026-11-29 - Cadrage responsive

- La page utilise jusqu'a 1680 px et le plateau suit la hauteur disponible (max 700 px) au lieu de rester a 576 px.
- La colonne de droite ne s'etire plus : les cartes Niveaux, Bonus et Astuces gardent leur hauteur naturelle.
- En immersion, le HUD et les commandes deviennent de vraies marges laterales en desktop et ne recouvrent plus le plateau ; en mobile, ils restent au-dessus et en dessous.
- Le plateau occupe 1016 x 1440 en 2560 x 1440, avec le rapport 576 / 816 preserve.
- Accessibilite mobile : le zoom par pincement est de nouveau autorise, les commandes du plein ecran mesurent 44 px, et le focus entre dans la zone de jeu puis revient au bouton Plein ecran (ou au bouton Reprendre en pause).
- En 1024 x 768, le rail droit recoit un pave directionnel tactile : les quatre fleches et Tirer restent accessibles sans clavier, sans reduire le plateau.

## 2026-11-29 - Mode immersion

- La zone de jeu occupe le viewport ; le HUD et les commandes se placent dans les marges en desktop et restent visibles au doigt en mobile.
- P met en pause et rend l'interface complete, puis P reprend en immersion. Les commandes tactiles de deplacement et de tir sont conservees.
- La touche F bascule le mode et le bouton Quitter rend la page.

## v1.1.0 (2026-08-03)

### Ajoute
- Bouton Infos dans la barre de controles, ouvrant une modale avec la stack, les
  graphismes, la musique, les interactions et les algorithmes notables (division du
  mille-pattes en deux groupes independants au contact). Etape 15 du chantier de retrofit
  decrit dans `todo.md` racine du monorepo.

### Corrige
- 14 tirets longs (messages de statut en jeu, libelles d'interface, titre de ce changelog)
  remplaces par des deux-points ou des virgules, en conformite avec la regle du depot.

### Verifie
- Build propre, modale testee a l'ouverture/fermeture, aucune erreur console, aucun 404
  (favicon hashe recopie avec le nouveau `index.html`), aucun debordement horizontal en
  390x844.

## v1.0.0 (2026-07-24)

- Version initiale
- Gameplay complet : mille-pattes, champignons, araignées
- 5 thèmes visuels (Néon, Forêt Toxique, Désert Aride, Abysses Glacés, Cœur Stellaire)
- 3 power-ups (éventail, tir rapide, bouclier)
- Système de combo et score
- Audio procédural (musique + 10 SFX)
- Contrôles clavier et tactiles
- Plein écran, pause, mode muet
- Sauvegarde du meilleur score (localStorage)
- Interface React + Canvas 2D
- Intégration plateforme Hylst.Games (URL: /centizap/)

## Créateur

Geoffroy Streit (alias Hylst) — Création assistée par IA.
