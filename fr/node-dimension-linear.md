<!-- breadcrumb -->
[Home](Home) › [Construire](nodes-construct) › Cote : linéaire

‹ Précédent : [Marque](node-tick) | Suivant : [Cote : angle](node-dimension-angle) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-dimension-linear.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-dimension-linear.png" width="60" alt="Icône du nœud Cote : linéaire">&nbsp;&nbsp;&nbsp;Cote : linéaire (nœud)</h1>

*Une cote linéaire entre deux points — construire une annotation de mesure directement dans le graphe.*

<p align="center"><img src="../images/fr/diagrams/node-dimension-linear.png" width="334" alt="Diagramme du nœud Cote : linéaire"></p>

**Catégorie :** [Construire](nodes-construct) · **Menu Ajouter :** Construire ▸ Cote : linéaire

## Entrées

- **Point 1** (point) / **Point 2** (point) — l'intervalle à mesurer.
- **Distance** (any, modifiable) — à quelle distance la ligne de cote flotte au-dessus de l'intervalle. Connecter un **point** et la ligne passe par lui (le connecteur distance, comme la Largeur du [Rectangle dirigé](node-rectangle-directed)), ou donner un **nombre** ou un **champ** de valeurs.
- **Type** — un menu déroulant : **Alignée** (distance le long de a→b), **Horizontale** (|Δx|), ou **Verticale** (|Δy|). Un entier connecté le remplace par index (0/1/2).

## Sorties

- **Cote** (any) — une charge utile de **cote**, matérialisée en une véritable cote du modèle par [Réaliser](node-realize). La sortie est une **liste** (chaque entrée indexe ses propres points), donc la connecter à travers [Rassembler](node-collect) pour réunir plusieurs cotes à la fois.

## Voir aussi

- **Dans la fenêtre de modélisation :** [Cote : linéaire](draw-dimension) — tracer la même cote à la main.
- [Style de flèche](node-arrow-style) — définir les têtes de flèche avant de la réaliser.
- [Cotes](dimensions) — ce que mesurent les cotes, comment elles sont stylées, et comment elles s'exportent.
- Une cote créée par un nœud se comporte et s'**exporte** exactement comme une cote tracée à la main, sur le même calque Annotations.
