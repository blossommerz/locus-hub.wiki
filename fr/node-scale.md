<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › Échelle

‹ Précédent : [Rotation](node-rotate) | Suivant : [Symétrie](node-mirror) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-scale.png" width="60" alt="Icône du nœud Échelle">&nbsp;&nbsp;&nbsp;Échelle (nœud)</h1>

*Redimensionne la géométrie par un facteur uniforme autour d'un centre (son propre centroïde si aucun Centre n'est connecté) ; connecter un Champ de valeurs à Échelle pour des demi-teintes par élément pilotées par image.*

<p align="center"><a href="../images/fr/diagrams/node-scale-effect.png"><img src="../images/fr/diagrams/node-scale-effect.png" width="500" alt="Effet Échelle : une forme en L agrandie depuis un point central, avec des rayons de projection allant du centre à travers ses coins jusqu'à la copie mise à l'échelle."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-scale.png"><img src="../images/fr/diagrams/node-scale.png" width="334" alt="Diagramme du nœud Échelle"></a></p>

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ Échelle


## Entrées

- **Géométrie** (any) — la forme à redimensionner.
- **Centre** (point) — le pivot autour duquel mettre à l'échelle ; par défaut le propre centroïde de la géométrie.
- **Échelle** (any) — le facteur ; un nombre pour toute la géométrie, un champ de valeurs pour redimensionner chaque élément sur place, ou une **liste** (un facteur par élément).

## Sorties

- **Géométrie** (any) — la géométrie redimensionnée.

## L'entrée Échelle — nombre ou champ

- **Un nombre** — toute la géométrie est mise à l'échelle par ce facteur autour du point **Centre**, ou autour de son propre centroïde quand Centre n'est pas connecté.
- **Un champ de valeurs** — chaque élément est mis à l'échelle **sur place**, autour de son propre centroïde, par la valeur du champ à cet endroit (Centre est ignoré). C'est la demi-teinte pilotée par image canonique : les formes grandissent et rétrécissent selon le ton.

## Voir aussi

- **Dans la vue de modélisation :** [Échelle](transform-scale) — appliquer la même mise à l'échelle directement sur le canevas.
