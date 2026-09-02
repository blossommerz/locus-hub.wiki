<!-- breadcrumb -->
[Accueil](Home) › Connecteurs et câbles

‹ Précédent : [Comment fonctionne le graphe de nœuds](overview) | Suivant : [Ajouter et connecter des nœuds](adding-nodes) ›

# La fenêtre de Nœuds

<!-- /breadcrumb -->

# Connecteurs et câbles

*Comment le graphe de nœuds encode les types de données — les couleurs et formes des connecteurs, et ce que la couleur et l'épaisseur d'un câble vous disent.*

Chaque connexion dans le graphe de nœuds transporte des données **typées**, et Locus encode ce type dans l'apparence du connecteur et de son câble. Une fois qu'on sait lire les couleurs et les formes, on peut suivre ce que transporte n'importe quel câble sans rien cliquer.

## Types de connecteurs — couleur et forme

<p align="center"><a href="../images/fr/diagrams/socket-types-legend.png"><img src="../images/fr/diagrams/socket-types-legend.png" width="640" alt="Les dix types de connecteurs, chacun montré avec sa forme et sa couleur"></a></p>

Chaque type de donnée a sa propre **couleur** et sa propre **forme**, pour qu'on puisse distinguer les types même d'un coup d'œil (et même si la couleur est difficile à distinguer). Un **câble se dessine dans la couleur du type qu'il transporte**, donc les deux extrémités et la ligne entre elles correspondent.

| Type | Couleur | Forme | Ce qu'il transporte |
|---|---|---|---|
| **Nombre** | `#cc5de8` raisin | anneau ouvert | une valeur simple |
| **Point** | `#4dabf7` bleu | cercle plein | une position |
| **Courbe** | `#40c057` vert | triangle | une ligne ou un contour |
| **Région** | `#ff922b` orange | carré plein | une zone remplie |
| **Booléen** | `#f06595` rose | triangle pointant à droite | un indicateur activé/désactivé |
| **Couleur** | `#fcc419` jaune | hexagone plein | une couleur RGBA |
| **Image** | `#22b8cf` cyan | carré contour | une image matricielle |
| **Texte** | `#aeb6bf` gris ardoise | pentagone | du texte |
| **Déclencheur** | `#845ef7` violet | losange creux | une impulsion (exécution) qui lance un nœud manuel |
| **Quelconque** | `#7c8a86` gris neutre | cercle plein (identique à point) | un connecteur flexible qui adopte ce qu'on lui donne |

## La couleur du câble suit la valeur

Comme un câble prend sa couleur du type qu'il transporte, le code couleur indique le *flux* d'un coup d'œil. Le connecteur **Quelconque** est le cas intéressant : il **adopte le type de ce qui le traverse**. Câbler une région dans un connecteur `quelconque` et ce connecteur et son câble se lisent comme une région (orange) ; câbler des points et ils se lisent bleu. La couleur que vous voyez est le type *en direct* — donc un câble `quelconque` dit quand même exactement ce qu'il transporte.

## Épaisseur du câble — une valeur ou une liste

<p align="center"><a href="../images/fr/diagrams/wire-thickness-legend.png"><img src="../images/fr/diagrams/wire-thickness-legend.png" width="260" alt="Un câble fin (une valeur unique) au-dessus d'un câble épais (une liste — enveloppe translucide autour d'un noyau plein)"></a></p>

La couleur dit *quel type* un câble transporte ; **l'épaisseur dit *combien*.** Un câble transportant une **valeur unique** est un trait fin. Un câble transportant **plus d'une chose** — plusieurs points, tout un ensemble de tuiles — se dessine **épais**, comme une enveloppe translucide autour d'un noyau plein.

Un câble épais est votre indice qu'une **liste** circule sur cette connexion, pas un seul élément — ce qui compte parce qu'une opération placée sur une liste s'applique à chaque élément qu'elle contient.

> [!TIP]
> Si un câble paraît plus épais que ses voisins, il transporte une liste. Des câbles épais en aval d'un nœud comme [Rassembler](node-collect) ou un [Réseau](node-array) indiquent que la liste a survécu à l'opération.

## Voir aussi

- [Comment fonctionne le graphe de nœuds](overview) — nœuds, connecteurs, câbles et évaluation en direct
- [Ajouter et connecter des nœuds](adding-nodes)
- [Référence des types de données](data-types)
