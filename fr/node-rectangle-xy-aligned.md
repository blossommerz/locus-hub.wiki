<!-- breadcrumb -->
[Accueil](Home) › [Primitives](nodes-primitives) › Rectangle : aligné XY

‹ Précédent : [Arc elliptique](node-elliptical-arc) | Suivant : [Rectangle : dirigé](node-rectangle-directed) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rectangle-xy-aligned.png" width="60" alt="Icône du nœud Rectangle : aligné XY">&nbsp;&nbsp;&nbsp;Rectangle : aligné XY (nœud)</h1>

*Un rectangle aligné sur les axes à partir de deux coins opposés.*

<p align="center"><a href="../images/fr/diagrams/node-rectangle-xy-aligned-effect.png"><img src="../images/fr/diagrams/node-rectangle-xy-aligned-effect.png" width="400" alt="Un rectangle aligné sur les axes à partir de deux points de coin opposés, dessiné en accent."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-rectangle-xy-aligned.png"><img src="../images/fr/diagrams/node-rectangle-xy-aligned.png" width="334" alt="Diagramme du nœud Rectangle : aligné XY"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Rectangle : aligné XY

Deux coins diagonalement opposés définissent un rectangle droit dont les côtés courent le long de X et Y — les coins fixent sa largeur et sa hauteur, et il ne s'incline jamais. Il apparie les deux listes de coins index par index, un rectangle par paire. Pour un rectangle pouvant être à n'importe quel angle, utiliser [Rectangle : dirigé](node-rectangle-directed).

## Entrées

- **Coin** (point) — un coin.
- **Opposé** (point) — le coin diagonalement opposé.

## Sorties

- **Géométrie** (region) — un rectangle par paire de coins.

## Voir aussi

- **Dans la vue de modélisation :** [Rectangle (aligné XY)](draw-rect-xy) — dessine le même rectangle directement sur le canevas.
