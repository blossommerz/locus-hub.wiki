<!-- breadcrumb -->
[Home](Home) › Travailler avec les clusters

‹ Précédent : [Inspecter](node-data-box) | Suivant : [Entrée](node-cluster-input) ›

# Clusters

<!-- /breadcrumb -->

<h1><img src="../images/icons/clusters.png" width="60" alt="Icône Clusters">&nbsp;&nbsp;&nbsp;Clusters</h1>

*Repliez une recette en un seul nœud réutilisable que vous pouvez modifier, enregistrer et estampiller.*

Un **cluster** replie toute une sous-recette en un seul nœud. Au lieu d'un enchevêtrement d'une douzaine de nœuds, vous obtenez un nœud unique et bien rangé, avec seulement les connecteurs qui comptent — et vous pouvez le réutiliser d'un design à l'autre.

## Créer un cluster

<p align="center"><a href="../images/fr/diagrams/cluster-before.png"><img src="../images/fr/diagrams/cluster-before.png" width="100%" alt="Un graphe de nœuds construisant une médiatrice : un segment de référence s1 alimente Décomposer le segment, dont les points Début et Fin alimentent deux nœuds Cercle : centre + point ; les deux cercles alimentent Points d'intersection, dont les deux points sont extraits par deux nœuds Élément à l'index et joints par un nœud Ligne."></a></p>

<p align="center"><a href="../images/fr/diagrams/cluster-after.png"><img src="../images/fr/diagrams/cluster-after.png" width="100%" alt="Le même graphe après Grouper la sélection : les huit nœuds de construction sont remplacés par une seule carte de cluster empilée nommée Médiatrice avec une étiquette Cluster, exposant seulement une entrée Segment et une sortie Ligne, câblée de s1 vers un Aperçu."></a></p>

Sélectionnez les nœuds que vous voulez regrouper et lancez **Grouper la sélection** — depuis le **menu Cluster** (boutons en haut du menu, à la fois dans la barre de menu native et le menu intégré à la fenêtre) ou depuis la recherche de nœuds. Locus les enveloppe en un seul nœud de cluster, en gardant intacte chaque connexion vers le reste du graphe de nœuds. Pour le démonter à nouveau, sélectionnez le cluster et lancez **Dégrouper la sélection** — vous récupérez les nœuds d'origine, câblés exactement comme avant.

*Avant — une recette de médiatrice : huit nœuds transformant un segment en la ligne qui le coupe en deux.*

*Après **Grouper la sélection** — les huit nœuds se replient en un seul cluster **Médiatrice**, ne montrant que les connecteurs qui comptent : un **Segment** en entrée, une **Ligne** en sortie.*

## Modifier à l'intérieur d'un cluster

<p align="center"><a href="../images/fr/diagrams/cluster-inside.png"><img src="../images/fr/diagrams/cluster-inside.png" width="100%" alt="À l'intérieur du cluster Médiatrice. Un fil d'Ariane indiquant Racine puis Médiatrice se trouve en haut à gauche. La construction va de gauche à droite entre deux nœuds de bordure : un nœud Entrée Segment à gauche et un nœud Sortie Ligne à droite, qui déclarent les connecteurs Segment et Ligne du cluster."></a></p>

**Double-cliquez sur le corps d'un cluster** pour entrer et modifier ses nœuds enfants sur place. Un fil d'Ariane (Racine ▸ Cluster ▸ …) en haut montre à quelle profondeur vous êtes ; cliquez sur un maillon ou appuyez sur **Échap** pour revenir en arrière. Les clusters peuvent s'imbriquer, donc vous pouvez descendre à travers plusieurs niveaux.

*À l'intérieur du cluster — le fil d'Ariane (**Racine ▸ Médiatrice**) montre où vous êtes et vous ramène en arrière. Les nœuds **Entrée** et **Sortie** à chaque extrémité sont ce qui déclare les connecteurs du cluster.*

Les modifications à l'intérieur d'un cluster remontent immédiatement — votre motif dans la fenêtre du modèle continue de se mettre à jour pendant que vous travaillez, et l'enregistrement est toujours correct même en pleine modification.

## Connecteurs d'entrée et de sortie

Les connecteurs d'un cluster viennent de nœuds spéciaux **Entrée de cluster** et **Sortie de cluster** qui vivent à l'intérieur. Chaque Entrée tire une valeur du parent ; chaque Sortie repousse un résultat vers l'extérieur. Ajoutez-les depuis la catégorie Cluster pendant que vous êtes à l'intérieur d'un cluster, et leur ordre de haut en bas fixe l'ordre des connecteurs sur la face du cluster — faites glisser l'un vers le haut ou le bas pour le réordonner.

### Entrées modifiables en ligne

Si une entrée de cluster alimente un simple nombre à l'intérieur — un compte, ou l'option Redressé ci-dessous — son connecteur devient **modifiable en ligne** : double-cliquez dessus et tapez une valeur, aucun câblage requis. Les entrées qui portent de la géométrie restent câblage-seul, puisqu'il n'y a rien à taper pour une forme.

## Réutiliser d'un design à l'autre

Enregistrez un cluster terminé une fois et estampillez-le dans n'importe quel fichier. **Clic droit sur un cluster** pour l'enregistrer — **Enregistrer dans la bibliothèque** (le garder dans Locus pour réutilisation) ou **Enregistrer dans un fichier** (l'écrire pour le partager). Un cluster de bibliothèque apparaît à la fois dans la recherche de nœuds sous **Bibliothèque : &lt;nom&gt;** et dans le **panneau Bibliothèque du menu Cluster**, qui liste chaque cluster enregistré prêt à déposer. Sur l'application de bureau, la bibliothèque **persiste entre les sessions**, donc vos clusters enregistrés sont là la prochaine fois que vous ouvrez Locus.

Les instances déposées sont entièrement autonomes — la recette voyage à l'intérieur du cluster, donc un fichier enregistré transporte tout ce dont il a besoin sans dépendance extérieure.

## Redressé sur les clusters de groupes de papier peint

Les clusters de groupes de papier peint dont le réseau est oblique — p1, p2, cm, cmm, p3, p6, p3m1, p31m et p6m — exposent une entrée **Redressé**. Activez-la pour désincliner le bloc de répétition afin qu'il s'aligne carré sur la page plutôt que de suivre l'angle du réseau oblique ou hexagonal. Les huit groupes toujours rectangulaires ne l'offrent pas, car leur bloc est déjà droit.

## Les clusters de groupes de symétrie soudent leurs arêtes de tuile

Chaque cluster de groupe de papier peint (les 17 groupes, ordinaires et `rand`) **soude par défaut les arêtes de tuile coïncidentes** — les coutures où une copie répétée rejoint la suivante sont dissoutes en une seule arête plutôt que laissées comme deux arêtes superposées l'une sur l'autre. C'est ce qui garde un export en découpe laser ou basé sur des lignes propre : pas de lignes doublées à tracer deux fois, pas d'espace où l'arrondi en virgule flottante laisse une fissure capillaire entre les tuiles.

La soudure n'est pas exposée sur la face du cluster — elle est réglée sur le nœud de pavage interne. Si vous avez besoin des coutures non soudées (par exemple pour sélectionner et inspecter des arêtes de tuile individuelles), double-cliquez à l'intérieur du cluster et désactivez Souder directement sur ce nœud.

> [!CAUTION]
> **À confirmer avec la version**
> Quels groupes exposent Redressé, et l'ensemble exact de clusters de groupes de papier peint disponibles, peuvent différer dans votre version — vérifiez ce qui se trouve réellement sur le cluster devant vous.

## Cluster contre Groupe

Deux choses qui sonnent pareil mais font des travaux différents :

- Un **cluster** est fonctionnel : il emballe de vrais nœuds en un seul nœud réutilisable avec ses propres connecteurs, modifiable à l'intérieur et enregistrable dans la bibliothèque.
- Un **Groupe** est cosmétique : un fond coloré qui range le canevas sans rien replier. Voir [Garder le graphe de nœuds bien rangé](organizing).

## Les nœuds Entrée et Sortie de cluster

À l'intérieur d'un cluster, ces deux nœuds déclarent ses connecteurs — ils ne sont disponibles que pendant que vous modifiez un cluster.

<img src="../images/icons/node-cluster-input.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Entrée](node-cluster-input)** — déclare un connecteur d'entrée de cluster.

<img src="../images/icons/node-cluster-output.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Sortie](node-cluster-output)** — déclare un connecteur de sortie de cluster.
