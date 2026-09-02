<!-- breadcrumb -->
[Accueil](Home) › [Primitives](nodes-primitives) › Carré

‹ Précédent : [Rectangle : dirigé](node-rectangle-directed) | Suivant : [Polygone](node-polygon) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-square.png" width="60" alt="Icône du nœud Carré">&nbsp;&nbsp;&nbsp;Carré (nœud)</h1>

*Un carré à partir d'un côté — deux coins adjacents.*

<p align="center"><a href="../images/fr/diagrams/node-square-effect.png"><img src="../images/fr/diagrams/node-square-effect.png" width="400" alt="Un carré à partir de deux points de coin adjacents, en accent, avec une marque d'angle droit."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-square.png"><img src="../images/fr/diagrams/node-square.png" width="334" alt="Diagramme du nœud Carré"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Carré

Donnez-lui deux coins adjacents — un côté du carré — et il construit le carré complet sur cette arête. La longueur du côté est la distance entre les deux coins, et l'orientation du carré suit l'arête, donc incliner les coins incline le carré. Il apparie les deux listes de coins index par index, un carré par paire.

## Entrées

- **Coin 1** (point) — une extrémité d'un côté.
- **Coin 2** (point) — le coin adjacent ; la distance entre les deux est la longueur du côté.

## Sorties

- **Géométrie** (region) — un carré par paire de coins.

## Voir aussi

- **Dans la vue de modélisation :** [Carré](draw-square) — tracer le même carré directement sur le canevas.
