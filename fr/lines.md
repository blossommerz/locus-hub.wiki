<!-- breadcrumb -->
[Accueil](Home) › Lignes, demi-droites et segments

‹ Précédent : [Saisir des coordonnées](coordinate-entry) | Suivant : [Cercles et arcs](circles-arcs) ›

# Modélisation — Dessin

<!-- /breadcrumb -->

# Lignes, demi-droites et segments

*Segments finis, lignes infinies et demi-droites, ainsi que les constructions bâties dessus — parallèles, perpendiculaires, bissectrices et tangentes.*

Locus garde trois objets rectilignes strictement distincts, car ils se comportent différemment dès que vous intersectez quelque chose avec eux.

## Segment, ligne et demi-droite

<p align="center"><a href="../images/fr/diagrams/line-kinds.png"><img src="../images/fr/diagrams/line-kinds.png" width="100%" alt="Les deux mêmes points définissants A et B et les trois mêmes murs de croisement dans chaque rangée. Segment : seul le mur entre A et B enregistre un croisement (point bleu) ; les murs au-delà de chaque extrémité n'en enregistrent pas (✕ gris), et l'étendue complète de l'objet est affichée en pointillés. Ligne : infinie dans les deux sens, donc les trois murs enregistrent, avec des pointes de flèche aux deux extrémités. Demi-droite : vers l'avant depuis A seulement, donc le mur derrière le départ n'enregistre pas mais ceux devant, oui."></a></p>

Un **segment** est fini — l'arête entre deux points, et rien au-delà. Une **ligne** est totalement infinie, courant indéfiniment dans les deux directions. Une **demi-droite** est une demi-ligne : elle commence *à* un point et file à l'infini à travers un second.

La distinction n'est pas cosmétique. Elle détermine où les croisements comptent :

- Un **segment** ne croise un autre objet qu'**entre ses deux extrémités** — là où il est réellement tracé.
- Une **ligne** croise sur toute son étendue infinie.
- Une **demi-droite** ne croise que sur la moitié **avant**, en avant de son point de départ, jamais derrière.

Donc si vous voulez que deux arêtes courtes enregistrent un croisement au-delà de leurs extrémités, construisez une **ligne** passant par ces points plutôt qu'un segment. Les trois portent des points définissants modifiables, donc vous pouvez recibler leurs extrémités plus tard et tout ce qui est construit dessus se met à jour en direct.

## Lignes parallèles et perpendiculaires

<p align="center"><a href="../images/fr/diagrams/line-constructions.png"><img src="../images/fr/diagrams/line-constructions.png" width="100%" alt="Cinq constructions de lignes. Parallèle : une ligne construite passant par un point extérieur P, parallèle à une ligne de base. Perpendiculaire : une ligne abaissée de P vers la base à angle droit. Médiatrice : une ligne passant par le milieu du segment A–B à angle droit, avec des marques de longueur égale sur les deux moitiés. Bissectrice : une ligne coupant l'angle au sommet V, avec deux arcs de sous-angle égaux. Tangentes depuis un point : les deux lignes tangentes depuis P touchant un cercle. Dans chaque cas, la géométrie d'entrée est sombre et la ligne construite est bleue."></a></p>

Donnez à l'outil parallèle une ligne de base (ou un segment) et un point, et il trace la ligne infinie passant par ce point, parallèle à la base. L'outil perpendiculaire fait de même à angle droit par rapport à la base. Les deux restent en direct — déplacez la base ou le point et le résultat se réoriente.

## Médiatrice

La médiatrice est la ligne à angle droit par rapport à un segment, passant par son milieu — l'ensemble des points équidistants des deux extrémités. Construisez-la à partir de deux points, ou d'un seul segment.

Comme le milieu, c'est une construction à **double forme** : elle peut être définie soit par deux points libres, soit par un segment, et vous pouvez redéfinir plus tard entre les deux en double-cliquant sur sa ligne de référence et en choisissant l'autre type. Construite à partir d'un segment, elle se souvient de ce segment et suit ses extrémités quand elles bougent.

## Bissectrice

La bissectrice coupe en deux l'angle entre deux branches. Chaque branche peut être un **point** ou un **objet** (un segment, une demi-droite ou une ligne), et vous pouvez les mélanger :

- Deux branches ponctuelles coupent en deux l'angle à un sommet choisi.
- Deux branches objets coupent en deux l'angle au point où ces deux objets se croisent — le sommet est trouvé pour vous.
- Une de chaque type coupe en deux entre la direction du point et la direction de l'objet au sommet.

Par défaut, le résultat est une ligne infinie. Activez **Demi-droite seule** et vous obtenez une demi-droite à la place, partant du sommet et filant dans la direction de la bissectrice — utile quand vous ne voulez la bissectrice que dans un sens.

## Tangente à un cercle

L'outil tangente trace une ligne depuis un point extérieur qui touche juste un cercle (ou un arc). Il y a toujours deux tangentes de ce type, une de chaque côté. Quand vous la tracez, cliquez sur le point extérieur puis sur le cercle, et Locus dépose un **point de tangence déplaçable** sur le cercle — faites-le glisser pour basculer entre les deux tangentes possibles ; il suit votre curseur et s'aimante au point de contact exact quand vous relâchez. Un point à l'intérieur du cercle n'a pas de tangente, donc ceux-là sont ignorés.

## Basculer une ligne en demi-droite

Tout objet de type ligne porte un petit interrupteur **LIGNE / DEMI-DROITE** sur sa ligne dans le panneau Calques. Cliquez dessus pour faire basculer cet objet entre un tracé en ligne infinie complète et un tracé en demi-droite depuis son ancrage. C'est l'équivalent, côté panneau, de l'option Demi-droite seule de la bissectrice — le même choix par objet, exposé comme une commande que vous pouvez basculer à volonté.

> [!TIP]
> Pour savoir où ces objets enregistrent des croisements avec les cercles et les ellipses, voir [Cercles et arcs](circles-arcs) et [Ellipses](ellipses).

## Voir aussi

- **Dans le graphe de nœuds :** [Ligne](node-line) · [Segment](node-segment) · [Demi-droite](node-ray) — construire les mêmes lignes en tant que nœuds.
