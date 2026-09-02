<!-- breadcrumb -->
[Accueil](Home) › [Construire](nodes-construct) › Style de flèche

‹ Précédent : [Cote : radiale](node-dimension-radial) | Suivant : [Transformer](nodes-transform) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-arrow-style.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-arrow-style.png" width="60" alt="Icône du nœud Style de flèche">&nbsp;&nbsp;&nbsp;Style de flèche (nœud)</h1>

*Pose des têtes de flèche sur tout ce qui passe — le jumeau cote du nœud [Style](node-style).*

<p align="center"><img src="../images/fr/diagrams/node-arrow-style.png" width="334" alt="Diagramme du nœud Style de flèche"></p>

**Catégorie :** [Construire](nodes-construct) · **Menu Ajouter :** Construire ▸ Style de flèche

## Entrées

- **Géométrie** (any) — ce sur quoi poser des têtes. Une **cote** voit sa tête de flèche définie ; **toute courbe ouverte** voit des têtes **cuites** sur ses extrémités. Les formes fermées (régions, cercles) et les points n'ont pas d'extrémités, donc ils passent tels quels.
- **Tête** — le style de tête : **Triangle** (plein), **Ouverte** (un simple V), ou **Marque** (une barre architecturale). Un entier connecté remplace par index.
- **Début** (boolean) / **Fin** (boolean) — active ou désactive la tête à chaque extrémité.
- **Longueur** (number, editable) / **Largeur** (number, editable) — la taille de la tête, en **millimètres**. Ce que vous réglez est ce qui se dessine et s'exporte.

## Sorties

- **Géométrie** (any) — la même géométrie, transmise avec ses têtes définies (sur une cote) ou cuites (sur une courbe ouverte). C'est un modificateur en ligne — il ne modifie jamais la géométrie source elle-même.

## Comment ça marche

Comme [Style](node-style), Style de flèche se place **en ligne** dans le câble. Pour une cote, il appose la tête sur la cote, que le dessin et l'export propres de la cote respectent ensuite. Pour toute autre courbe ouverte, il cuit la tête comme un contour rempli réel sur l'extrémité, orienté le long de la tangente de l'extrémité — pour que les flèches exportées survivent au trajet vers Illustrator, DXF et les outils laser.

## Voir aussi

- [Style](node-style) — le jumeau contour/remplissage que celui-ci reflète.
- [Cote : linéaire](node-dimension-linear) · [Cote : angle](node-dimension-angle) · [Cote : radiale](node-dimension-radial) — les cotes qu'il coiffe.
- [Cotes](dimensions) — styles de têtes de flèche et export fidèle.
