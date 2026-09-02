<!-- breadcrumb -->
[Accueil](Home) › [Primitives](nodes-primitives) › Arc

‹ Précédent : [Cercle : 3 points](node-circle-3-points) | Suivant : [Ellipse](node-ellipse) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-arc.png" width="60" alt="icône du nœud Arc">&nbsp;&nbsp;&nbsp;Arc (nœud)</h1>

*Un arc de cercle défini par un centre, un point de début et un point de fin.*

<p align="center"><a href="../images/fr/diagrams/node-arc-effect.png"><img src="../images/fr/diagrams/node-arc-effect.png" width="400" alt="Un arc produit à partir des points Centre, Début et Fin ; en couleur d'accent, avec des rayons en pointillés."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-arc.png"><img src="../images/fr/diagrams/node-arc.png" width="334" alt="Diagramme du nœud Arc"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Arc

L'arc est le morceau d'un cercle centré en **Centre** qui va du point **Début** jusqu'au point **Fin**. Le rayon est la distance centre-début ; le point de fin fixe où l'arc s'arrête. Il apparie les trois listes de points index par index, un arc par triplet. Contrairement aux nœuds de cercle fermé, sa sortie est une **courbe** ouverte.

## Entrées

- **Centre** (point) — le centre du cercle sous-jacent.
- **Début** (point) — où l'arc commence ; sa distance au centre est le rayon.
- **Fin** (point) — la direction vers laquelle l'arc balaie, où il se termine.

## Sorties

- **Arc** (courbe) — un arc ouvert par triplet de points.

## Voir aussi

- **Dans la vue de modélisation :** [Arc](draw-arc) — dessiner le même arc directement sur le canevas.
