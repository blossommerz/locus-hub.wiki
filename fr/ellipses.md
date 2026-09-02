<!-- breadcrumb -->
[Home](Home) › Ellipses

‹ Précédent : [Cercles et arcs](circles-arcs) | Suivant : [Compas et règle](compass-straightedge) ›

# Modélisation — Dessin

<!-- /breadcrumb -->

# Ellipses

*Dessiner des ellipses et des arcs elliptiques exacts à partir d'un centre et de deux points d'axe.*

<p align="center"><a href="../images/fr/diagrams/ellipse-tools.png"><img src="../images/fr/diagrams/ellipse-tools.png" width="72%" alt="À gauche : une ellipse à partir de trois points — un centre, un point de Grand axe (le rayon vers lui définit le grand rayon et l'inclinaison), et un point de Petit axe (le petit rayon). À droite : un arc elliptique sur la même ellipse, balayé d'un point de début à un point de fin avec une flèche d'enroulement ; le reste de l'ellipse est affiché en pointillés."></a></p>

Les ellipses sont des objets de construction de première classe dans Locus, aux côtés des cercles et des arcs. On les construit à partir de trois points, elles s'affichent exactement, et elles restent entièrement en direct — recibler l'un des points de définition et l'ellipse se redessine.

## L'outil Ellipse

Une ellipse est définie par trois points : un **centre**, un point du **grand axe** (qui définit le grand rayon et l'inclinaison), et un **point de petit axe** (dont la distance au grand axe définit le petit rayon). Cliquer sur ces trois points à tour de rôle et Locus dessine l'ellipse remplie.

Les trois points restent modifiables et reciblables, donc l'ellipse n'est jamais « figée » — glisser le centre pour la déplacer, glisser le point de grand axe pour l'allonger ou la faire pivoter, glisser le point de petit axe pour l'épaissir ou l'aplatir.

## L'outil Arc elliptique

Un arc elliptique est une tranche ouverte d'une ellipse. Il part des trois mêmes points de forme — centre, grand axe, petit axe — puis prend un point de **début** et un point de **fin** sur l'ellipse. Cliquer sur les trois points de forme, puis un point de début, puis enrouler le curseur pour balayer l'arc dans le sens court ou long, et cliquer pour valider. Il reproduit exactement l'outil Arc circulaire.

## Remplir une ellipse

Une ellipse fermée est un objet **remplissable** de première classe, tout comme un cercle : la sélectionner et utiliser l'outil **Région**, ou cliquer à l'intérieur avec l'outil **Remplissage**, et Locus remplit la courbe sur place — aucune boucle de région requise. Le remplissage apparaît dans la bande de style du panneau Calques et s'exporte en SVG. Voir [Remplir un cercle ou une ellipse](circles-arcs#filling-a-circle-or-ellipse).

## Rendu exact et intersections

Les ellipses se dessinent comme de vraies ellipses à l'écran, pas comme des chaînes de minuscules arêtes droites. Les croisements sont exacts aussi : là où une **ligne, une demi-droite ou un segment** rencontre une ellipse ou un arc elliptique, Locus calcule les points d'intersection précis, et le balayage de l'arc est respecté — un croisement en dehors de l'arc dessiné ne se lie correctement pas.

> [!CAUTION]
> **Confirmer par rapport à la version**
> Quelques limites à garder en tête. Là où une ellipse rencontre un **cercle, un arc ou une autre ellipse**, le croisement est résolu avec une très haute précision mais par une méthode numérique plutôt que par une forme fermée. Et les ellipses ne font pas encore partie de l'arrangement de remplissage par inondation, donc on ne peut pas remplir par inondation une région contre une limite d'ellipse. Confirmer ces points par rapport à sa version si un design s'appuie dessus.

## Voir aussi

- **Dans le graphe de nœuds :** [Ellipse](node-ellipse) · [Arc elliptique](node-elliptical-arc) — construire les mêmes ellipses sous forme de nœuds.
