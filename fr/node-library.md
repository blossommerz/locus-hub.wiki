<!-- breadcrumb -->
[Accueil](Home) › Présentation

‹ Précédent : [Constantes et conversions d'unités](constants) | Suivant : [Entrée](nodes-input) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

# La bibliothèque de nœuds

*Chaque nœud qu'on peut déposer dans le graphe de nœuds, groupé par la catégorie sous laquelle il vit dans le menu des nœuds.*

<p align="center"><a href="../images/fr/diagrams/node-library-map.png"><img src="../images/fr/diagrams/node-library-map.png" width="100%" alt="Les huit catégories de nœuds dans l'ordre du menu, allant des sources vers la sortie : Entrée (Curseur, Interrupteur, Couleur) → Primitives (point, ligne, cercle) → Construire (perpendiculaire, bissectrice, tangente) → Transformer (déplacer, réseau, décalage), puis se poursuivant avec Image et champs (image, échantillon, mappeur) → Combiner (booléens, intersections) → Données (calcul, mesure, liste) → Affichage (Style, Aperçu, Réaliser)."></a></p>

Le graphe de nœuds est construit à partir de **nœuds** — des boîtes avec des sockets d'entrée et de sortie typés qu'on relie entre eux. Les catégories ci-dessous ont chacune leur propre page ; chaque nœud a sa propre page avec ses entrées, ses sorties et ses paramètres.

## Catégories

<img src="../images/icons/nodes-input.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Entrée](nodes-input)** — sources : Curseur, Nombre, Interrupteur, Couleur, Aléatoire.

<img src="../images/icons/nodes-primitives.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Primitives](nodes-primitives)** — points, segments, lignes, cercles, arcs, rectangles, grilles.

<img src="../images/icons/nodes-construct.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Construire](nodes-construct)** — perpendiculaires, bissectrices, tangentes, milieux, divisions, points sur courbes, et cotes.

<img src="../images/icons/nodes-transform.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Transformer](nodes-transform)** — déplacer, faire pivoter, symétrie, échelle, réseau, décalage, congé, chanfrein, disperseurs.

<img src="../images/icons/nodes-image-fields.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Image et champs](nodes-image-fields)** — images de référence, échantillonnage d'image, le mappeur de courbe.

<img src="../images/icons/nodes-combine.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Combiner](nodes-combine)** — booléens et points d'intersection.

<img src="../images/icons/nodes-data.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Données](nodes-data)** — calcul, mesures, listes, outils de nettoyage.

<img src="../images/icons/nodes-display.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Affichage](nodes-display)** — Style, Aperçu, Réaliser, Inspecter.

## Clusters

<img src="../images/icons/clusters.png" width="44" align="middle" alt="">&nbsp;&nbsp;Les clusters regroupent un sous-graphe de nœuds derrière un seul nœud. Voir la section **[Clusters](clusters)**, y compris les nœuds de cluster **[Entrée](node-cluster-input)** et **[Sortie](node-cluster-output)**.

> [!NOTE]
> Les types de socket sont codés par couleur dans le graphe de nœuds. Voir [Comment fonctionne le graphe de nœuds](overview) et la [Référence des types de données](data-types).
