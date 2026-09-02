<!-- breadcrumb -->
[Accueil](Home) › Réaliser

‹ Précédent : [Sortie](node-cluster-output) | Suivant : [Référence](reference) ›

# Relier Modélisation et Nœuds

<!-- /breadcrumb -->

# Réaliser — du graphe de nœuds vers le modèle

*Le nœud Réaliser rend réelle la géométrie du graphe de nœuds dans la fenêtre de Modélisation.*

<p align="center"><a href="../images/fr/diagrams/realize-reference-bridge.png"><img src="../images/fr/diagrams/realize-reference-bridge.png" width="100%" alt="Flux de données à travers la frontière Modélisation | Nœuds : un objet dessiné dans la fenêtre de Modélisation est tiré dans le graphe de nœuds par un nœud Référence (un pointeur en direct, modèle → graphe de nœuds), traverse des opérations de nœuds, et atteint un nœud Réaliser dont la sortie est renvoyée dans le modèle comme géométrie réalisée que le graphe de nœuds gère (graphe de nœuds → modèle). Référence et Réaliser sont les deux ponts de direction opposée entre les fenêtres."></a></p>

**Réaliser** est l'un des deux nœuds-ponts. Il prend toute géométrie qu'une branche du
graphe de nœuds produit et la **matérialise en objets réels** dans la fenêtre de Modélisation — une
sortie en direct que vous pouvez voir, styliser et exporter.

## Comment ça marche

Câbler la géométrie voulue dans un nœud **Réaliser**. Son résultat apparaît dans le modèle comme
des objets gérés — « gérés » signifiant que le graphe de nœuds les possède : ils se mettent à jour quand le graphe de nœuds
se met à jour, et retirer le nœud Réaliser retire les objets qu'il a créés.

Donner un nom au nœud (double-cliquer sur son en-tête) ; les objets qu'il crée prennent ce nom
dans le panneau Calques, donc un Réaliser bien nommé garde le côté modèle bien rangé.

## Réaliser est le point de sortie habituel

La plupart des graphes de nœuds se terminent par un nœud Réaliser — c'est ainsi qu'un réseau paramétrique devient quelque chose
qu'on peut vraiment exporter et utiliser. Vous pouvez en avoir plusieurs, chacun réalisant une partie différente d'un
design.

## Quand on veut éditer le résultat à la main

Un objet réalisé est piloté par le graphe de nœuds, donc on ne peut pas l'éditer librement dans le modèle. Pour
le détacher en géométrie libre et modifiable, utiliser **[Cuire](bake)**.

## La direction inverse

Le pendant de Réaliser est **[Référence](reference)** — là où Réaliser rend
le graphe de nœuds réel, Référence pointe le graphe de nœuds *vers* quelque chose déjà réel.
