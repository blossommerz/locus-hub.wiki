<!-- breadcrumb -->
[Home](Home) › [Construire](nodes-construct) › Cote : angle

‹ Précédent : [Cote : linéaire](node-dimension-linear) | Suivant : [Cote : radiale](node-dimension-radial) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-dimension-angle.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-dimension-angle.png" width="60" alt="Icône du nœud Cote : angle">&nbsp;&nbsp;&nbsp;Cote : angle (nœud)</h1>

*Une cote angulaire à partir de trois points — un sommet plus deux branches.*

<p align="center"><img src="../images/fr/diagrams/node-dimension-angle.png" width="334" alt="Diagramme du nœud Cote : angle"></p>

**Catégorie :** [Construire](nodes-construct) · **Menu Ajouter :** Construire ▸ Cote : angle

## Entrées

- **Sommet** (point) — le coin depuis lequel l'angle s'ouvre.
- **Branche 1** (point) / **Branche 2** (point) — un point sur chaque branche.
- **Rayon** (any, modifiable) — le rayon de l'arc (jusqu'où l'arc de cote se trace). Connecter un **point** et le rayon est sa distance au sommet, ou donner un **nombre** ou un **champ** de valeurs.
- **Réflexe** (boolean) — connecter un [Interrupteur](node-toggle) pour mesurer l'angle **réflexe** (> 180°) au lieu de l'angle mineur.

## Sorties

- **Cote** (any) — une charge utile de **cote**, matérialisée par [Réaliser](node-realize). C'est une **liste**, donc [Rassembler](node-collect) en réunit plusieurs.

## Voir aussi

- **Dans la fenêtre de modélisation :** [Cote : angle](draw-dimension-angle) — tracer la même cote à la main.
- [Style de flèche](node-arrow-style) — définir les têtes de flèche de l'arc.
- [Cotes](dimensions) — mesurer, styliser et exporter.
