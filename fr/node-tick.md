<!-- breadcrumb -->
[Accueil](Home) › [Construire](nodes-construct) › Marque

‹ Précédent : [Décalage perpendiculaire](node-perpendicular-offset) | Suivant : [Cote : linéaire](node-dimension-linear) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-tick.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-tick.png" width="60" alt="Icône du nœud Marque">&nbsp;&nbsp;&nbsp;Marque (nœud)</h1>

*Une marque centrée sur un point qui repose sur une ligne ou un cercle — un court segment sur une ligne, un court arc sur un cercle.*

<p align="center"><img src="../images/fr/diagrams/node-tick.png" width="334" alt="Diagramme du nœud Marque"></p>

**Catégorie :** [Construire](nodes-construct) · **Menu Ajouter :** Construire ▸ Marque

## Entrées

- **Ancrage** (point) — le point de base sur l'hôte où la marque est centrée.
- **Hôte** (any) — la ligne ou le cercle sur lequel la marque repose.
- **Longueur** (number, modifiable) — la longueur totale de la marque.

## Sorties

- **Marque** (curve) — la marque :
  - sur un hôte **ligne**, un court **segment** le long de la direction de la ligne, centré sur l'ancrage ;
  - sur un hôte **cercle**, un court **arc** de ce cercle centré sur l'angle de l'ancrage (son demi-empan angulaire est Longueur ÷ 2 ÷ rayon).

## Voir aussi

- **Dans la vue de modélisation :** les marques faites avec [Règle](draw-straightedge) et [Compas](draw-compass).
- [Convertir en nœuds](convert-to-nodes) émet ceci pour une marque convertie ; **Longueur** ressort comme un **Curseur** extérieur — la même taille que déplacent les touches fléchées sur le canevas.
