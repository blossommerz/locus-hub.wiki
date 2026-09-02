<!-- breadcrumb -->
[Accueil](Home) › Primitives

‹ Précédent : [Bouton](node-button) | Suivant : [Point](node-point) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-primitives.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Nœuds Primitives</h1>

*La catégorie Primitives de la palette de nœuds.*

Les ajouter depuis **Primitives** dans le menu des nœuds. Chacun renvoie à sa propre page.

<img src="../images/icons/node-point.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Point](node-point)** — un point unique à partir d'un X et d'un Y.

<img src="../images/icons/node-segment.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Segment](node-segment)** — une arête finie entre deux points.

<img src="../images/icons/node-line.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Ligne](node-line)** — la ligne infinie passant par deux points (une longue ligne, pas un segment fini).

<img src="../images/icons/node-ray.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Demi-droite](node-ray)** — une demi-droite depuis chaque point de départ, à travers un deuxième point, prolongée à l'infini.

<img src="../images/icons/node-circle-center-point.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Cercle : centre + point](node-circle-center-point)** — un cercle à chaque centre passant par un deuxième point dessus (rayon = la distance entre eux).

<img src="../images/icons/node-circle-center-radius.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Cercle : centre + rayon](node-circle-center-radius)** — un cercle à chaque centre ; rayon à partir d'un nombre, du rayon d'un arc/cercle, ou de la longueur d'un segment ; ou connecter un Champ de valeurs à Rayon pour des demi-teintes par cercle pilotées par image.

<img src="../images/icons/node-circle-3-points.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Cercle : 3 points](node-circle-3-points)** — le cercle passant par trois points (cercle circonscrit) ; apparie les listes de points index par index.

<img src="../images/icons/node-arc.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Arc](node-arc)** — un arc de cercle à partir des points centre + début + fin ; apparie les listes de points index par index.

<img src="../images/icons/node-ellipse.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Ellipse](node-ellipse)** — une ellipse remplie à partir du centre + un point du grand axe + un point du petit axe ; apparie les listes de points index par index.

<img src="../images/icons/node-elliptical-arc.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Arc elliptique](node-elliptical-arc)** — un arc d'ellipse (centre + grand + petit) d'un point de début à un point de fin ; apparie les listes de points index par index.

<img src="../images/icons/node-rectangle-xy-aligned.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Rectangle : aligné XY](node-rectangle-xy-aligned)** — un rectangle aligné sur les axes à partir de deux coins opposés ; apparie les listes de points index par index.

<img src="../images/icons/node-rectangle-directed.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Rectangle : dirigé](node-rectangle-directed)** — un rectangle à partir de deux coins adjacents (une arête) ; largeur à partir d'un point Par (l'arête opposée passe par lui) ou d'une Largeur perpendiculaire signée ; apparie les listes de points index par index ; ou connecter un Champ de valeurs à Largeur pour des hauteurs de barres pilotées par image (échantillonnées au milieu de chaque arête de base).

<img src="../images/icons/node-square.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Carré](node-square)** — un carré à partir de deux coins adjacents (un côté) ; largeur = la longueur du côté ; apparie les listes de points index par index.

<img src="../images/icons/node-polygon.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Polygone](node-polygon)** — une région fermée et remplie à travers une liste ordonnée de points.

<img src="../images/icons/node-grid.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Grille rectangulaire](node-grid)** — sorties points + segments.

<img src="../images/icons/node-triangular-grid.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Grille triangulaire](node-triangular-grid)** — un réseau triangulaire équilatéral ; comme la Grille rectangulaire mais avec un espacement unique (sorties points + segments).
