<!-- breadcrumb -->
[Home](Home) › Contraindre avec Maj

‹ Précédent : [Rectangles et carrés](rectangles) | Suivant : [Sélectionner des objets](selection) ›

# Modélisation — Dessiner

<!-- /breadcrumb -->

# Contraindre la création avec Maj

*Maintenir Maj en plaçant un point le verrouille sur un axe ou force un vrai carré, avec un repère en pointillés montrant le verrouillage.*

Quand vous placez des points pour construire une forme, vous voulez souvent que le point suivant atterrisse bien droit — à l'horizontale, à la verticale, ou selon un angle droit net par rapport au précédent. Maintenir **Maj** pendant que vous placez ce point fait exactement cela : il aimante le point sur une position contrainte au lieu de le laisser tomber où que soit le curseur.

## Ce que Maj verrouille

La contrainte est toujours **relative au point en attente précédent** — le dernier point que vous avez posé dans la forme que vous êtes en train de dessiner. Maj mesure depuis là, pas depuis l'origine ni depuis la grille dans son ensemble.

Pour la plupart des outils, maintenir Maj verrouille le nouveau point sur un **axe** relatif à ce point précédent. Locus observe de combien vous avez bougé horizontalement par rapport à verticalement et ne garde que la direction la plus grande, ramenant la plus petite à zéro — donc le point atterrit sur une ligne horizontale ou verticale nette depuis là où vous avez commencé. C'est la version au moment du placement du verrouillage d'axe que vous obtenez en faisant glisser un point existant avec Maj maintenue.

Le **rectangle aligné XY** est le cas particulier. Maintenir Maj pendant que vous placez son deuxième coin force un **vrai carré** — cela rend la largeur et la hauteur égales (en gardant la direction dans laquelle vous avez glissé), donc vous obtenez un carré parfait depuis le premier coin sans changer d'outil. C'est le même carré que vous construiriez autrement avec l'outil carré dédié.

## Le repère en pointillés

Pendant que la contrainte est active, Locus dessine un doux **repère en pointillés** depuis le point d'ancrage jusqu'à votre position de curseur verrouillée. Il est là pour que vous puissiez voir le verrouillage se produire — et voir *quel* axe il a saisi — avant de valider le clic. L'aperçu élastique de la forme suit la même contrainte, donc ce que vous voyez en survolant est ce que vous obtiendrez en relâchant.

## Quels outils cela affecte

Le placement contraint par Maj s'applique aux outils multi-clics qui déposent un **point libre à un clic ultérieur** — ceux où le point suivant pourrait aller n'importe où et où un verrouillage a du sens. Cela inclut les segments, les lignes par des points, les demi-droites, les cercles, les cercles à trois points, les arcs, les ellipses et arcs elliptiques, le rectangle aligné (comme carré), les carrés, les milieux, la division, les médiatrices, et la bissectrice en mode point.

L'outil simple **Point** respecte Maj aussi, mais relativement au **point actuellement sélectionné** plutôt qu'à un point en attente : avec un point sélectionné, maintenez Maj pendant que vous déposez le point suivant et il se verrouille sur l'axe par rapport à cette sélection — le même repère en pointillés, dessiné par-dessus le réticule.

Le **rectangle dirigé** est un cas partiel : Maj ne verrouille que son **deuxième coin**. Son troisième clic fixe la largeur du rectangle — une distance perpendiculaire — qui est délibérément laissée libre pour que vous puissiez la dimensionner comme vous le souhaitez.

> [!NOTE]
> Les outils qui ne placent pas un point libre relativement à un autre — sélectionner, point mobile, le cercle à valeur de rayon, perpendiculaire, parallèle, tangente et intersection — ne répondent pas à Maj. Il n'y a rien pour la contrainte à verrouiller, donc maintenir Maj ne fait simplement rien avec eux.

Pour le raccourci carré associé et les outils auxquels il se rattache, voir [Rectangles et carrés](rectangles).
