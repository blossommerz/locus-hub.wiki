<!-- breadcrumb -->
[Accueil](Home) › [Données](nodes-data) › Séparer par type

‹ Précédent : [Points de contrôle](node-control-points) | Suivant : [Garder par aire](node-filter-by-area) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1>Séparer par type (nœud)</h1>
<!-- icon pending: ../images/icons/node-separate-by-type.png — Blossom to design + upload -->

*Divise la géométrie en points isolés, courbes ouvertes et régions fermées.*

<p align="center"><a href="../images/fr/diagrams/node-separate-by-type-effect.png"><img src="../images/fr/diagrams/node-separate-by-type-effect.png" width="560" alt="Un lot mixte (un point, une courbe ouverte, une région fermée) séparé en trois flux en accent étiquetés Points, Courbes, Régions."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-separate-by-type.png"><img src="../images/fr/diagrams/node-separate-by-type.png" width="334" alt="Diagramme du nœud Séparer par type"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Séparer par type


Trie un lot mixte de géométrie en trois flux propres par nature — pour router chacun vers un nœud différent en aval (remplir seulement les régions, disons, ou ne supprimer les doublons que sur les points).

## Entrées

- **Géométrie** (any) — la géométrie mixte à séparer.

## Sorties

- **Points** (point) — les points isolés.
- **Courbes** (curve) — les contours ouverts (non fermés)
- **Régions** (region) — les contours fermés
