<!-- breadcrumb -->
[Home](Home) › [Primitives](nodes-primitives) › Ellipse

‹ Précédent : [Arc](node-arc) | Suivant : [Arc elliptique](node-elliptical-arc) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-ellipse.png" width="60" alt="Icône du nœud Ellipse">&nbsp;&nbsp;&nbsp;Ellipse (nœud)</h1>

*Une ellipse remplie à partir d'un centre et de deux points d'axe.*

<p align="center"><a href="../images/fr/diagrams/node-ellipse-effect.png"><img src="../images/fr/diagrams/node-ellipse-effect.png" width="420" alt="Une ellipse à partir des points Centre, Grand axe et Petit axe ; en accent, avec des axes en pointillé."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-ellipse.png"><img src="../images/fr/diagrams/node-ellipse.png" width="334" alt="Diagramme du nœud Ellipse"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Ellipse

Un centre plus un point sur le grand axe et un point sur le petit axe définissent l'ellipse — les deux points d'axe donnent ses deux rayons, et la direction du point du grand axe définit l'inclinaison, si bien qu'une ellipse peut pencher à n'importe quel angle. Il apparie les trois listes de points index par index, une ellipse par triplet. Pour un morceau ouvert d'ellipse plutôt que la forme fermée entière, utiliser [Arc elliptique](node-elliptical-arc).

## Entrées

- **Centre** (point) — le centre de l'ellipse.
- **Grand axe** (point) — un point sur le grand axe ; sa distance au centre est le grand rayon, et sa direction définit l'inclinaison.
- **Petit axe** (point) — un point sur le petit axe ; sa distance au centre est le petit rayon.

## Sorties

- **Géométrie** (region) — une ellipse par triplet de points.

## Voir aussi

- **Dans la fenêtre de modélisation :** [Ellipse](draw-ellipse) — tracer la même ellipse directement sur le canevas.
