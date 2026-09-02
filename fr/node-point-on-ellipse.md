<!-- breadcrumb -->
[Accueil](Home) › [Construire](nodes-construct) › Point sur ellipse

‹ Précédent : [Point sur courbe](node-point-on-curve) | Suivant : [Point le plus proche](node-nearest-point) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-point-on-ellipse.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-point-on-ellipse.png" width="60" alt="Icône du nœud Point sur ellipse">&nbsp;&nbsp;&nbsp;Point sur ellipse (nœud)</h1>

*Un point sur une ellipse à un angle paramétrique — à partir du centre de l'ellipse et de ses deux points d'axe.*

<p align="center"><img src="../images/fr/diagrams/node-point-on-ellipse.png" width="334" alt="Diagramme du nœud Point sur ellipse"></p>

**Catégorie :** [Construire](nodes-construct) · **Menu Ajouter :** Construire ▸ Point sur ellipse

## Entrées

- **Centre** (point) — le centre de l'ellipse.
- **Grand axe** (point) — l'extrémité du grand axe ; elle définit un rayon et la rotation de l'ellipse.
- **Petit axe** (point) — l'extrémité du petit axe ; elle définit l'autre rayon.
- **Angle** (number, editable) — l'angle paramétrique en radians.

## Sorties

- **Point** (point) — le point à cet angle sur l'ellipse. Les listes de points s'apparient index par index.

## Pourquoi trois points plutôt qu'une courbe

Une ellipse n'est pas portée comme une courbe analytique de la façon dont l'est un segment ou un cercle, donc un point ne peut pas simplement s'y *déplacer* comme [Point sur courbe](node-point-on-curve) le fait pour les autres. Ce nœud reconstruit plutôt l'ellipse à partir de son centre et de ses deux points d'axe et renvoie le point à `Angle` — le même calcul qu'utilise la vue de modélisation pour un point mobile sur une ellipse.

## Voir aussi

- **Dans la vue de modélisation :** [Point sur objet](construct-point-on-object) sur une ellipse ou un arc elliptique.
- [Ellipse](node-ellipse) — construit l'ellipse que décrivent ces points d'axe.
- [Convertir en nœuds](convert-to-nodes) émet ce nœud pour un point mobile sur une ellipse ou un arc elliptique ; `Angle` ressort comme un **Curseur** externe.
