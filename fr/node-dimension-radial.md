<!-- breadcrumb -->
[Home](Home) › [Construire](nodes-construct) › Cote : radiale

‹ Précédent : [Cote : angle](node-dimension-angle) | Suivant : [Style de flèche](node-arrow-style) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-dimension-radial.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-dimension-radial.png" width="60" alt="Icône du nœud Cote : radiale">&nbsp;&nbsp;&nbsp;Cote : radiale (nœud)</h1>

*Une cote de rayon (ou de diamètre) à partir d'un point central et d'un point de bord.*

<p align="center"><img src="../images/fr/diagrams/node-dimension-radial.png" width="334" alt="Diagramme du nœud Cote : radiale"></p>

**Catégorie :** [Construire](nodes-construct) · **Menu Ajouter :** Construire ▸ Cote : radiale

## Entrées

- **Centre** (point) — le centre du cercle.
- **Bord** (point) — un point sur le cercle ; le rayon est `|Bord − Centre|` et la ligne de repère pointe vers lui. Aucun cercle cible n'est nécessaire — les deux points le définissent.
- **Distance** (any, modifiable) — la distance de l'étiquette au centre, qui choisit le placement **intérieur** (< rayon) ou **extérieur**. Connecter un **point** (distance au centre), ou donner un **nombre** ou un **champ** ; par défaut, l'étiquette se pose au bord.
- **Diamètre** (boolean) — connecter un [Interrupteur](node-toggle) pour étiqueter le **diamètre** (⌀) au lieu du rayon.

## Sorties

- **Cote** (any) — une charge utile de **cote**, matérialisée par [Réaliser](node-realize). Une **liste**, donc [Rassembler](node-collect) en réunit plusieurs.

## Voir aussi

- **Dans la fenêtre de modélisation :** [Cote : radiale](draw-dimension-radial) — tracer la même cote à la main, avec le même placement intérieur/extérieur.
- [Style de flèche](node-arrow-style) — définir la tête de flèche de la ligne de repère.
- [Cotes](dimensions) — mesurer, styliser et exporter.
