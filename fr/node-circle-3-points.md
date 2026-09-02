<!-- breadcrumb -->
[Accueil](Home) › [Primitives](nodes-primitives) › Cercle : 3 points

‹ Précédent : [Cercle : centre + rayon](node-circle-center-radius) | Suivant : [Arc](node-arc) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-circle-3-points.png" width="60" alt="Icône du nœud Cercle : 3 points">&nbsp;&nbsp;&nbsp;Cercle : 3 points (nœud)</h1>

*Le cercle passant par trois points — le cercle circonscrit.*

<p align="center"><a href="../images/fr/diagrams/node-circle-3-points-effect.png"><img src="../images/fr/diagrams/node-circle-3-points-effect.png" width="340" alt="L'unique cercle passant par trois points d'entrée, tracé en accent."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-circle-3-points.png"><img src="../images/fr/diagrams/node-circle-3-points.png" width="334" alt="Diagramme du nœud Cercle : 3 points"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Cercle : 3 points

Lui fournir trois points et il trouve l'unique cercle qui passe par tous les trois — le cercle circonscrit du triangle qu'ils forment. Il apparie les trois listes de points index par index, donc un triplet de listes de points donne un cercle par index. Trois points alignés n'ont aucun cercle passant par eux, donc un triplet colinéaire ne produit rien à cet index.

## Entrées

- **Point 1** (point) — le premier point par lequel passe le cercle.
- **Point 2** (point) — le deuxième point par lequel passe le cercle.
- **Point 3** (point) — le troisième point par lequel passe le cercle.

## Sorties

- **Géométrie** (region) — le cercle passant par chaque triplet de points.

## Voir aussi

- **Dans la vue de modélisation :** [Cercle : par 3 points](draw-circle-3) — dessine le même cercle directement sur le canevas.
