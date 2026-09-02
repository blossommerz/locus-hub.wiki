<!-- breadcrumb -->
[Accueil](Home) › Image et champs

‹ Précédent : [Déformation polaire](node-polar-warp) | Suivant : [Image](node-image) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-image-fields.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Nœuds Image et champs</h1>

*La catégorie Image et champs de la palette de nœuds.*

<p align="center"><a href="../images/fr/diagrams/image-fields-chain.png"><img src="../images/fr/diagrams/image-fields-chain.png" width="100%" alt="Les trois nœuds Image et champs connectés en séquence : un nœud Image montrant une vignette de dégradé alimente Échantillon d'image, dont la sortie Champ alimente l'entrée In du Mappeur de courbe ; le Mappeur de courbe la remappe avec Sortie min, Sortie max et Aperçu"></a></p>

Les ajouter depuis **Image et champs** dans le menu des nœuds. Chacun renvoie à sa propre page.

*Les trois nœuds en séquence : **Image** contient l'image, **Échantillon d'image** la transforme en un **champ** de valeurs, et **Mappeur de courbe** remappe ce champ. La sortie de champ pilote ensuite tout nœud sensible aux champs en aval.*

<img src="../images/icons/node-image.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Image](node-image)** — une image de référence fixée par deux entrées de point (en bas à gauche / en bas à droite) avec un Alpha ; double-cliquer sur le nœud pour charger une image, puis la connecter à Réaliser.

<img src="../images/icons/node-image-sample.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Échantillon d'image](node-image-sample)** — transformer une image en un CHAMP de valeurs (luminosité/R/V/B/alpha) pour piloter d'autres nœuds ; cliquer sur les pastilles pour régler le canal et l'habillage (mosaïque/miroir/étirement).

<img src="../images/icons/node-graph-mapper.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Mappeur de courbe](node-graph-mapper)** — remapper une valeur (ou un champ) à travers une courbe modifiable façon Courbes de Photoshop ; glisser les points sur le nœud, mettre à l'échelle dans Sortie min/max.
