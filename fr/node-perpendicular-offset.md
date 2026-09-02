<!-- breadcrumb -->
[Accueil](Home) › [Construire](nodes-construct) › Décalage perpendiculaire

‹ Précédent : [Point le plus proche](node-nearest-point) | Suivant : [Marque](node-tick) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-perpendicular-offset.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-perpendicular-offset.png" width="60" alt="Icône du nœud Décalage perpendiculaire">&nbsp;&nbsp;&nbsp;Décalage perpendiculaire (nœud)</h1>

*Un point décalé perpendiculairement à l'arête a→b depuis un point de base, d'une distance.*

<p align="center"><img src="../images/fr/diagrams/node-perpendicular-offset.png" width="334" alt="Diagramme du nœud Décalage perpendiculaire"></p>

**Catégorie :** [Construire](nodes-construct) · **Menu Ajouter :** Construire ▸ Décalage perpendiculaire

## Entrées

- **De** (point) — le point de base d'où part le décalage.
- **Début de l'arête** (point) / **Fin de l'arête** (point) — l'arête **a→b** dont la perpendiculaire définit la *direction* du décalage.
- **Poignée** (point) — optionnel. Quand câblée, la distance de décalage est la distance perpendiculaire propre de cette poignée par rapport à la ligne a→b — le cas de la poignée de largeur glissable, pour dimensionner le décalage en glissant un point.
- **Distance** (number, editable) — la distance de décalage quand aucune Poignée n'est câblée.
- **Longueur d'arête** (boolean) — quand activé, la distance suit la longueur en direct de a→b (pour qu'un carré reste un carré en le redimensionnant) ; seul le **signe** de Distance choisit alors le côté.

## Sorties

- **Point** (point) — `De` plus la perpendiculaire unitaire de a→b multipliée par la distance.

## Comment la distance est déterminée

Le point est `De + perpUnit(a→b) · d`. La distance `d` est, dans l'ordre :

1. la distance perpendiculaire signée de la **Poignée** par rapport à la ligne a→b, si une Poignée est câblée ;
2. sinon, avec **Longueur d'arête** activé, la longueur signée de a→b (son signe pris depuis Distance) ;
3. sinon la **Distance** littérale.

## Voir aussi

- **Dans la vue de modélisation :** les coins éloignés d'un [Rectangle (dirigé)](draw-rect-directed) et d'un [Carré](draw-square) sont des décalages perpendiculaires depuis l'arête de base — ce nœud est leur jumeau.
- [Convertir en nœuds](convert-to-nodes) l'émet pour un coin de rectangle dirigé ou de carré. Distance y reste une valeur fixe, pas un curseur — la largeur d'un coin est celle du rectangle, pas un degré de liberté indépendant.
