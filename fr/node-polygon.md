<!-- breadcrumb -->
[Accueil](Home) › [Primitives](nodes-primitives) › Polygone

‹ Précédent : [Carré](node-square) | Suivant : [Grille rectangulaire](node-grid) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-polygon.png, ../images/fr/diagrams/node-polygon.png -->
<h1><img src="../images/icons/node-polygon.png" width="60" alt="Icône du nœud Polygone">&nbsp;&nbsp;&nbsp;Polygone (nœud)</h1>

*Une région fermée et remplie à travers une liste ordonnée de points.*

<p align="center"><a href="../images/fr/diagrams/node-polygon-effect.png"><img src="../images/fr/diagrams/node-polygon-effect.png" width="440" alt="Le nœud Polygone relie une liste ordonnée de points — 1 à 5 — par des segments droits et referme le dernier vers le premier, produisant une région remplie. L'ordre des points détermine la forme."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-polygon.png"><img src="../images/fr/diagrams/node-polygon.png" width="334" alt="Diagramme du nœud Polygone"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Polygone

Polygone relie une liste ordonnée de **points** en une **région** fermée et remplie — chaque point au suivant par un segment droit, et le dernier de retour au premier. Câbler un ensemble de points directement, ou [Rassembler](node-collect) plusieurs points d'abord. Moins de trois points ne produit rien.

## Entrées

- **Points** (point) — les coins ordonnés du polygone, pris comme **une seule liste** sur un seul câble. L'ordre de la liste *est* l'ordre des coins : Polygone la parcourt 1 → 2 → 3 → … → dernier et referme le dernier vers le premier, donc réordonner les points reforme le polygone. Tout ce qui produit déjà une liste de points — une [Grille rectangulaire](node-grid), une Décomposition, un champ de points — se câble directement. Les nœuds [Point](node-point) individuels émettent chacun un *seul* point, donc pour construire un polygone à partir de points séparés, les faire passer d'abord par [Rassembler](node-collect) pour les réunir en une liste ordonnée, puis câbler celle-ci. Moins de trois points ne produit rien.

## Sorties

- **Région** (region) — la forme fermée et remplie.

## Voir aussi

- [Région](node-region) — ferme des courbes existantes au lieu de points.
- [Nœuds Primitives](nodes-primitives)
