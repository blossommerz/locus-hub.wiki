<!-- breadcrumb -->
[Accueil](Home) › [Construire](nodes-construct) › Point le plus proche

‹ Précédent : [Point sur ellipse](node-point-on-ellipse) | Suivant : [Décalage perpendiculaire](node-perpendicular-offset) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-nearest-point.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-nearest-point.png" width="60" alt="Icône du nœud Point le plus proche">&nbsp;&nbsp;&nbsp;Point le plus proche (nœud)</h1>

*Le seul point, parmi un ensemble, qui se trouve le plus proche d'un emplacement cible.*

<p align="center"><img src="../images/fr/diagrams/node-nearest-point.png" width="334" alt="Diagramme du nœud Point le plus proche"></p>

**Catégorie :** [Construire](nodes-construct) · **Menu Ajouter :** Construire ▸ Point le plus proche

## Entrées

- **Points** (point) — un ensemble de points parmi lesquels choisir.
- **X** (number, editable) / **Y** (number, editable) — l'emplacement cible.

## Sorties

- **Point** (point) — le seul point de l'ensemble le plus proche de (X, Y). Vide si l'ensemble est vide.

## À quoi il sert

Quand plusieurs points sortent d'un même nœud, Point le plus proche choisit celui qu'on veut réellement en indiquant *où* il devrait se trouver. Son usage principal est de désambiguïser un croisement : [Points d'intersection](node-intersection-points) renvoie **chaque** endroit où deux objets se croisent, et un emplacement cible isole le croisement voulu — de la même façon que la vue de modélisation se souvient du croisement choisi par une intersection.

## Voir aussi

- [Points d'intersection](node-intersection-points) — la source habituelle de l'ensemble.
- [Convertir en nœuds](convert-to-nodes) l'utilise pour reproduire le croisement choisi d'une construction : la cible est la graine que l'original a stockée, donc le point reconstruit atterrit sur le même croisement.
