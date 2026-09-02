<!-- breadcrumb -->
[Accueil](Home) › Sélectionner des objets

‹ Précédent : [Contraindre avec Maj](constrain) | Suivant : [Outils de transformation](transform-tools) ›

# Modélisation — Édition

<!-- /breadcrumb -->

# Sélectionner des objets

*Cliquer, Maj-cliquer et glisser un cadre de sélection pour sélectionner de la géométrie, plus des commandes intelligentes qui choisissent points libres, racines et arêtes extérieures pour vous.*

## Sélection de base

Cliquer sur n'importe quel point, arête ou forme pour le sélectionner. Ce que vous choisissez
s'illumine pour que vous voyiez exactement sur quoi la prochaine commande va agir.

- **Clic** — sélectionner un seul objet, remplaçant ce qui était sélectionné avant.
- **Maj-clic** — ajouter à (ou retirer de) la sélection actuelle, pour pouvoir
  construire un ensemble d'objets un par un.
- **Glisser un cadre** — appuyer sur un espace vide et glisser une boîte pour sélectionner plusieurs
  objets à la fois.

Le cadre de sélection se comporte différemment selon le sens dans lequel vous glissez :

- **Glisser vers la droite** (sélection fenêtre, montrée comme une boîte pleine) — sélectionne seulement
  les objets qui tombent **entièrement à l'intérieur** de la boîte.
- **Glisser vers la gauche** (sélection croisée, montrée comme une boîte en pointillés) — sélectionne tout
  objet que la boîte **touche**, même partiellement.

<p align="center"><a href="../images/fr/diagrams/node-draw-select-effect.png"><img src="../images/fr/diagrams/node-draw-select-effect.png" width="100%" alt="Sélection au cadre : une boîte fenêtre bleue pleine (glissée de gauche à droite) ne saisit que les objets entièrement enfermés, contre une boîte croisée verte en pointillés (glissée de droite à gauche) qui saisit tout ce qu'elle touche."></a></p>

> [!TIP]
> Utiliser un glissement fenêtre vers la droite quand vous voulez juste les objets entièrement enfermés, et un
> glissement croisé vers la gauche quand vous voulez balayer tout ce qu'un cadre lâche
> effleure.

### Les objets verrouillés sont ignorés

Un objet verrouillé ne peut pas être sélectionné sur le canevas. Cliquer dessus, glisser un cadre
dessus, et Tout sélectionner l'ignorent tous, donc un fond ou une forme de référence
verrouillé n'est jamais balayé dans une sélection que vous ne vouliez pas. Pour le récupérer, le déverrouiller
depuis sa ligne dans le [panneau Calques](layers-panel#locking-objects).

## Commandes de sélection intelligentes

Au-delà du clic, Locus peut déterminer une sélection sensée pour vous. Elles se trouvent dans
le menu Sélectionner et la palette de commandes.

### Sélectionner les points libres

Sélectionne tous les points libres de votre construction — les points de contrôle placés
à la main qu'on peut vraiment glisser. Elle ignore délibérément les points bloqués par leur
rôle : les points gérés par un nœud, les points dérivés (comme une intersection ou un point
qui glisse sur une courbe), et les points appartenant à un autre objet (sommets SVG importés,
poignées d'image de référence, et similaires). Les points libres masqués sont inclus aussi.

La raison habituelle de la lancer : saisir tous vos points libres d'un coup, puis mettre à l'échelle, pour
redimensionner toute une construction en un seul geste.

<p align="center"><a href="../images/fr/diagrams/node-select-free-points-effect.png"><img src="../images/fr/diagrams/node-select-free-points-effect.png" width="60%" alt="Un triangle construit à partir de trois points libres, que Sélectionner les points libres saisit (bleu) ; un point dérivé à l'intérieur reste gris et est ignoré, parce que sa position est pilotée par d'autres objets."></a></p>

### Sélectionner les racines

Partir d'une sélection, et cette commande remonte l'historique de chaque objet pour trouver
ses **racines** — les pièces fondamentales sur lesquelles tout le reste est construit. Deux types
comptent comme racines : vos points libres placés à la main, et tout objet reposant directement sur
une géométrie SVG importée (les pièces qu'on ciblerait pour détacher une construction de
son SVG). Les sommets SVG eux-mêmes sont traités comme le plancher et ne sont jamais
sélectionnés.

Là où Sélectionner les points libres saisit tout point libre pour mettre à l'échelle, Sélectionner les racines saisit
seulement les racines accessibles depuis le sous-arbre avec lequel vous avez commencé.

<p align="center"><a href="../images/fr/diagrams/selection-roots.png"><img src="../images/fr/diagrams/selection-roots.png" width="80%" alt="Une construction qui bâtit un carré à partir de deux points libres A et B — un grand cercle et des lignes perpendiculaires donnent les points calculés C, D et E (bleu). Un cercle plus petit c2 (or, la sélection) se trouve au bout de cette chaîne. Sélectionner les racines remonte toute l'histoire et sélectionne les seuls points libres sur lesquels il repose, A et B (or) ; les points calculés sont ignorés."></a></p>

### Sélectionner les arêtes extérieures

Un opérateur de graphe de nœuds qui trouve le **périmètre** d'un champ pavé ou réparti en réseau —
les arêtes de contour tout autour, en ignorant chaque arête intérieure partagée. Il
fonctionne après tout réplicateur, donc on peut prévisualiser le contour ou l'alimenter directement
dans une commande de couture. Voir [Marquer comme couture](weld-seams) pour cette étape suivante.

<p align="center"><a href="../images/fr/diagrams/node-select-outer-edges-effect.png"><img src="../images/fr/diagrams/node-select-outer-edges-effect.png" width="60%" alt="Un champ pavé 2×2 : seules les arêtes du périmètre extérieur sont surlignées en vert, tandis que les arêtes intérieures partagées entre tuiles voisines restent grises et ignorées."></a></p>

> [!NOTE]
> La sélection reste synchronisée partout. Ce que vous choisissez sur le canevas se reflète
> dans le panneau Calques et dans le graphe de nœuds, donc vous voyez toujours la même sélection
> à travers toute l'application.
