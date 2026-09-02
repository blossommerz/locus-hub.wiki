<!-- breadcrumb -->
[Accueil](Home) › [Primitives](nodes-primitives) › Grille triangulaire

‹ Précédent : [Grille rectangulaire](node-grid) | Suivant : [Construire](nodes-construct) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-triangular-grid.png" width="60" alt="Icône du nœud Grille triangulaire">&nbsp;&nbsp;&nbsp;Grille triangulaire (nœud)</h1>

*Un réseau triangulaire équilatéral de points. (Affiché sous le nom **Grille triangulaire** sur le canevas.)*

<p align="center"><a href="../images/fr/diagrams/node-triangular-grid-effect.png"><img src="../images/fr/diagrams/node-triangular-grid-effect.png" width="500" alt="Le nœud Grille triangulaire produit un réseau triangulaire équilatéral : chaque rangée est décalée d'un demi-pas et placée à la hauteur équilatérale, si bien que chaque cellule est un triangle équilatéral. Un seul Espacement définit tout le réseau. La sortie Segments trace les arêtes du maillage dans les trois directions."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-triangular-grid.png"><img src="../images/fr/diagrams/node-triangular-grid.png" width="360" alt="Diagramme du nœud Grille triangulaire"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Grille triangulaire

Comme [Grille rectangulaire](node-grid), mais avec un espacement **unique** : chaque rangée est décalée d'un demi-pas et placée à la hauteur équilatérale, si bien que chaque cellule est un triangle équilatéral. Comme la Grille rectangulaire, elle a **deux sorties** : **Points**, le réseau nu, et **Segments**, les arêtes du maillage dans les trois directions.

## Entrées

- **Nombre X** (number) — points par rangée.
- **Nombre Y** (number) — nombre de rangées.
- **Espacement** (number) — le pas unique, en **mm** ; à la fois le pas horizontal et (via la hauteur équilatérale) l'espacement des rangées en dérivent.

## Sorties

- **Points** (point) — le réseau triangulaire nu.
- **Segments** (curve) — les arêtes du maillage, dans les trois directions.
