<!-- breadcrumb -->
[Accueil](Home) › Notions de base de la programmation visuelle

‹ Précédent : [Fenêtre](menu-window) | Suivant : [Comment fonctionne le graphe de nœuds](overview) ›

# La fenêtre de Nœuds

<!-- /breadcrumb -->

# Notions de base de la programmation visuelle

*Nouveau aux graphes de nœuds ? Commencer ici — ce qu'est la programmation visuelle, et pourquoi Locus l'utilise pour le design de motifs.*

La moitié de Locus est un **graphe de nœuds** : un espace de travail où on construit un design en connectant de petites boîtes avec des câbles plutôt qu'en écrivant du code. Si vous n'en avez jamais utilisé un auparavant, cette page est l'introduction en douceur. Rien ici ne suppose que vous savez programmer.

## L'idée en une phrase

**On fabrique un résultat en câblant ensemble de petites étapes** — chaque boîte fait un travail, et un câble transporte le résultat d'une boîte vers la suivante.

C'est tout. Il n'y a pas de code à taper et pas de syntaxe à mémoriser. On place les pièces voulues et on trace des connexions entre elles, et la chaîne finie *est* votre programme.

## Nœuds, câbles et flux

<p align="center"><a href="../images/fr/diagrams/visual-programming-graph.png"><img src="../images/fr/diagrams/visual-programming-graph.png" width="100%" alt="Un petit graphe de nœuds lu de gauche à droite : un curseur Répéter réglé à 5 alimente les entrées Nombre X et Nombre Y d'un nœud Réseau ; un Carré alimente l'entrée Géométrie du Réseau ; le Réseau sort vers un aperçu Motif"></a></p>

Trois mots couvrent presque tout :

- Un **nœud** est une boîte qui fait un travail — créer un nombre, dessiner un cercle, faire pivoter une forme, rassembler des choses en une liste. Il a des **entrées** à gauche et des **sorties** à droite.
- Un **câble** transporte une valeur de la sortie d'un nœud vers l'entrée d'un autre. Les données circulent de **gauche à droite**, des sources qu'on met en place vers le résultat fini.
- L'arrangement complet est un **graphe de nœuds** — votre recette. Il se lit comme une petite chaîne de montage : les valeurs brutes entrent à gauche, et chaque nœud le long du chemin les transforme jusqu'à ce que la géométrie finie sorte à droite.

Parce que le flux ne va jamais que vers l'avant — rien ne boucle sur soi-même — on peut toujours suivre un design en le lisant de ses sources vers son résultat.

*Un design entier en quatre boîtes, lu de gauche à droite : le curseur **Répéter** fixe le nombre de copies, le **Carré** est le motif, **Réseau** le répète en une grille, et **Motif** montre le résultat. Changer le curseur et la grille se redessine.*

## Ça se met à jour en direct

Le graphe de nœuds est **toujours en marche**. Il n'y a pas de bouton « exécuter » ni d'attente : changer une valeur n'importe où et tout ce qui en dépend se recalcule instantanément. Glisser un curseur et le motif qu'il pilote se redessine sous vos yeux.

> [!TIP]
> Si vous avez utilisé un **tableur**, vous connaissez déjà l'idée centrale. Une cellule qui additionne d'autres cellules se met à jour au moment où on en change une — on édite les *entrées*, et les résultats suivent. Un graphe de nœuds est le même principe, dessiné avec des boîtes et des câbles plutôt qu'une grille.

## Pourquoi les motifs sont construits ainsi

Le design de motifs, c'est de la répétition avec variation, et c'est exactement ce dans quoi un graphe de nœuds excelle. Câbler un motif dans un nœud de symétrie et on obtient tout le champ répétitif ; mettre un curseur sur le compte et on peut passer de quatre copies à quatre cents, en regardant la mise à jour tout du long. On décrit la *règle*, et le graphe de nœuds produit chaque instance de celle-ci — donc explorer un design devient une question d'ajuster quelques valeurs plutôt que de tout redessiner.

C'est pourquoi Locus associe le graphe de nœuds au côté dessin à la main. On **dessine typiquement un motif par construction** puis on le **répète et le varie dans le graphe de nœuds** — le dessin est la forme pure, le graphe de nœuds est la machine qui la multiplie. Voir [Concepts fondamentaux](core-concepts) pour comment les deux moitiés s'assemblent.

## Où aller ensuite

- **[Comment fonctionne le graphe de nœuds](overview)** — nœuds, connecteurs, câbles et évaluation en direct plus en détail
- **[Connecteurs et câbles](sockets-and-wires)** — comment la couleur et l'épaisseur indiquent ce que transporte un câble
- **[Ajouter et connecter des nœuds](adding-nodes)** — placer des nœuds et les câbler rapidement
- **[Votre premier motif](first-pattern)** — un court parcours de bout en bout
