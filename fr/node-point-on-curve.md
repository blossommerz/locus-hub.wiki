<!-- breadcrumb -->
[Accueil](Home) › [Construire](nodes-construct) › Point sur courbe

‹ Précédent : [Diviser](node-divide) | Suivant : [Point sur ellipse](node-point-on-ellipse) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-point-on-curve.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-point-on-curve.png" width="60" alt="Icône du nœud Point sur courbe">&nbsp;&nbsp;&nbsp;Point sur courbe (nœud)</h1>

*Un point qui se déplace le long d'une courbe — `t` est une fraction (0–1) sur un segment, un angle (radians) sur un cercle ou un arc, une distance le long d'une demi-droite, ou une distance signée le long d'une ligne infinie.*

<p align="center"><img src="../images/fr/diagrams/node-point-on-curve.png" width="334" alt="Diagramme du nœud Point sur courbe"></p>

**Catégorie :** [Construire](nodes-construct) · **Menu Ajouter :** Construire ▸ Point sur courbe

## Entrées

- **Courbe** (curve) — l'hôte sur lequel le point se déplace : un segment, une demi-droite, une ligne infinie, un cercle, ou un arc.
- **t** (number, editable) — où sur l'hôte le point se trouve. Ce que `t` *signifie* suit l'hôte, correspondant exactement au point mobile de la vue de modélisation :
  - **Segment** — une **fraction** de 0 (début) à 1 (fin).
  - **Cercle** ou **arc** — un **angle** en radians.
  - **Demi-droite** — une **distance** depuis le début de la demi-droite.
  - **Ligne infinie** — une **distance signée** le long de la ligne depuis son ancrage (dans un sens ou l'autre).

## Sorties

- **Point** (point) — le point à `t` sur la courbe. Un point par courbe ; câbler une liste de courbes, ou piloter `t` depuis un [Curseur](node-slider), pour en balayer plusieurs.

## Voir aussi

- **Dans la vue de modélisation :** [Point sur objet](construct-point-on-object) — place le même point mobile directement sur le canevas.
- [Convertir en nœuds](convert-to-nodes) émet ce nœud lorsqu'il reconstruit un point mobile ; la valeur `t` ressort comme un **Curseur** externe, pour que le point reste ajustable.
- Pour un point se déplaçant sur une **ellipse**, voir [Point sur ellipse](node-point-on-ellipse) — une ellipse n'a pas de courbe analytique sur laquelle se déplacer, elle prend donc les trois points d'axe à la place.
