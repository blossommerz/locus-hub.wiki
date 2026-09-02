<!-- breadcrumb -->
[Accueil](Home) › Comment fonctionne le graphe de nœuds

‹ Précédent : [Notions de base de la programmation visuelle](visual-programming) | Suivant : [Connecteurs et câbles](sockets-and-wires) ›

# La fenêtre des nœuds

<!-- /breadcrumb -->

# Comment fonctionne le graphe de nœuds

*Comprendre les nœuds, les connecteurs, les câbles et l'évaluation en direct dans Locus Studio.*

Dans Locus Studio, vous construisez un motif en câblant ensemble de petits blocs de construction appelés **nœuds**. Chaque nœud fait un travail — produit un nombre, fait pivoter une forme, rassemble des éléments en une liste — et vous les connectez pour que le résultat de l'un alimente le suivant. L'arrangement entier est votre recette, et il reste en direct : changer une valeur et tout ce qui en dépend se met à jour.

## Nœuds et connecteurs

Chaque nœud a des **connecteurs d'entrée** sur sa gauche et des **connecteurs de sortie** sur sa droite. Les câbles portent une valeur depuis la sortie d'un nœud vers l'entrée d'un autre. Une entrée ne tient qu'un seul câble — en connecter un nouveau remplace ce qui s'y trouvait avant. Quand une entrée n'a pas de câble, elle se rabat sur la valeur que vous y tapez directement, donc de nombreux nœuds sont utilisables sans rien câbler.

Les connexions ne peuvent pas boucler sur elles-mêmes. Le graphe de nœuds circule toujours vers l'avant, des sources vers les résultats.

## Connecteurs et câbles typés

Les connecteurs sont **typés** de sorte que seules des choses compatibles se connectent, et Locus encode le type dans l'*apparence* du connecteur et du câble : chaque type a sa propre couleur et sa propre forme, un **câble est dessiné dans la couleur du type qu'il porte**, et l'**épaisseur** d'un câble indique combien de choses il porte — fin pour une valeur unique, épais (une gaine translucide autour d'un cœur plein) pour une liste entière. Un connecteur **any** adopte le type *en direct* de ce qui y circule, donc vous pouvez retracer ce que porte n'importe quel câble d'un simple coup d'œil.

La légende complète — chaque couleur et forme de connecteur, et le câble fin contre épais — se trouve sur la page **[Connecteurs et câbles](sockets-and-wires)**.

## Faire entrer et sortir la géométrie

Les nœuds travaillent avec des valeurs abstraites, donc votre géométrie dessinée doit traverser vers le graphe de nœuds et en revenir. Un nœud **Référence** tire une forme de votre modèle dans le graphe de nœuds comme quelque chose que les nœuds peuvent manipuler, et une étape **Réaliser** renvoie le résultat du graphe de nœuds dans votre modèle sous forme de géométrie finie. Voir [Réaliser et Référence](realize) pour comprendre comment fonctionne ce transfert.
