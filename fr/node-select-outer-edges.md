<!-- breadcrumb -->
[Accueil](Home) › [Données](nodes-data) › Sélectionner les arêtes extérieures

‹ Précédent : [Nettoyer](node-cleanup) | Suivant : [Marquer comme couture](node-mark-as-seam) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-select-outer-edges.png" width="60" alt="Icône du nœud Sélectionner les arêtes extérieures">&nbsp;&nbsp;&nbsp;Sélectionner les arêtes extérieures (nœud)</h1>

*Le périmètre de l'entrée : chaque arête avec un seul voisin (les arêtes intérieures/partagées en ont deux).*

<p align="center"><a href="../images/fr/diagrams/node-select-outer-edges-effect.png"><img src="../images/fr/diagrams/node-select-outer-edges-effect.png" width="420" alt="Un rectangle divisé en quatre cellules ; les arêtes du périmètre extérieur sont en accent, les arêtes intérieures partagées en grisé."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-select-outer-edges.png"><img src="../images/fr/diagrams/node-select-outer-edges.png" width="334" alt="Diagramme du nœud Sélectionner les arêtes extérieures"></a></p>

Sort les arêtes de contour ; les alimenter dans Marquer comme couture.

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Sélectionner les arêtes extérieures


## Entrées

- **Géométrie** (any) — l'entrée pavée dont on veut trouver le périmètre.

## Sorties

- **Arêtes** (curve) — les arêtes de contour, chacune avec un seul voisin.
