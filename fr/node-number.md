<!-- breadcrumb -->
[Accueil](Home) › [Entrée](nodes-input) › Nombre

‹ Précédent : [Curseur](node-slider) | Suivant : [Texte](node-text) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-number.png" width="60" alt="Icône du nœud Nombre">&nbsp;&nbsp;&nbsp;Nombre (nœud)</h1>

*Une constante numérique fixe — cliquer sur sa valeur pour en saisir une nouvelle.*

<p align="center"><a href="../images/fr/diagrams/node-number.png"><img src="../images/fr/diagrams/node-number.png" width="560" alt="Diagramme du nœud Nombre"></a></p>

<p align="center"><em>À gauche : le nœud au repos, montrant sa valeur. À droite : le même nœud avec sa valeur cliquée — un champ en ligne où l'on tape une nouvelle valeur.</em></p>

Le nœud **Nombre** est la source la plus simple du graphe de nœuds : une seule constante qu'on tape. Contrairement à un [Curseur](node-slider), il n'a ni plage ni pas — c'est juste la valeur unique, gardée jusqu'à ce qu'on la change. À privilégier quand une valeur est fixe et qu'on préfère ne pas occuper d'espace dans le graphe de nœuds avec un contrôle glissable.

**Catégorie :** Entrée · **Menu Ajouter :** Entrée ▸ Nombre

## Sorties

- **Valeur** (number) — la constante tapée.

## Utilisation

Cliquer sur la valeur du nœud pour la modifier et taper un nouveau nombre. Câbler la sortie vers n'importe quelle entrée numérique — un rayon, un nombre, un côté d'un nœud [Calcul](nodes-data).

> [!TIP]
> Si on se surprend à modifier souvent un Nombre, le remplacer par un [Curseur](node-slider) pour pouvoir le glisser et voir le résultat se mettre à jour en direct.
