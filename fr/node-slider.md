<!-- breadcrumb -->
[Accueil](Home) › [Entrée](nodes-input) › Curseur

‹ Précédent : [Entrée](nodes-input) | Suivant : [Nombre](node-number) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-slider.png" width="60" alt="Icône du nœud Curseur">&nbsp;&nbsp;&nbsp;Curseur (nœud)</h1>

*Une source de nombre déplaçable que vous pouvez brancher dans de nombreuses entrées à la fois.*

<p align="center"><a href="../images/fr/diagrams/node-slider.png"><img src="../images/fr/diagrams/node-slider.png" width="282" alt="Diagramme du nœud Curseur"></a></p>

Le **Curseur** est l'entrée de référence du graphe de nœuds : un nombre que vous réglez en glissant, connecté à autant d'entrées en aval que vous le souhaitez. Comme tout le graphe de nœuds est en direct, glisser le curseur met à jour en temps réel tout ce qu'il alimente — un nombre de répétitions, un angle, un rayon, un espacement.

Un curseur ne se pose jamais que sur des valeurs de sa propre série — en partant de son **Min** et en augmentant par **Pas** (Min, Min + Pas, Min + 2·Pas, …) jusqu'à **Max**. Que vous le glissiez, tapiez une valeur, ou la régliez dans la boîte de dialogue de configuration, le résultat s'aligne sur un vrai membre de cette série.

**Catégorie :** Entrée · **Menu Ajouter :** Entrée ▸ Curseur

## Sorties

- **Valeur** (number) — la valeur actuelle du curseur.

## Configuration

Double-cliquer sur le nombre du curseur pour ouvrir sa configuration et régler :

- **Valeur** — la valeur actuelle (alignée sur la série).
- **Min** / **Max** — les extrémités de la plage.
- **Pas** — l'incrément entre les valeurs autorisées.

> [!TIP]
> Préférer un nœud **Nombre** quand vous voulez une constante fixe que vous changez rarement, et un nœud **Aléatoire** quand vous voulez qu'une valeur soit tirée d'une série pour vous. Voir [Nœuds d'entrée](nodes-input).
