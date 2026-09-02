<!-- breadcrumb -->
[Accueil](Home) › Rectangles et carrés

‹ Précédent : [Compas et règle](compass-straightedge) | Suivant : [Contraindre avec Maj](constrain) ›

# Modélisation — Dessin

<!-- /breadcrumb -->

# Rectangles et carrés

*Construire des rectangles et des carrés dans Locus, et comment chaque outil place ses points.*

<p align="center"><a href="../images/fr/diagrams/rectangle-methods.png"><img src="../images/fr/diagrams/rectangle-methods.png" width="100%" alt="Trois méthodes de placement, numérotées par ordre de clic. Rectangle : aligné XY — cliquer sur deux coins opposés (1, 2) ; reste aligné sur les axes. Rectangle : dirigé — cliquer sur deux coins adjacents (1, 2) pour définir une arête inclinée, puis un troisième clic fixe la largeur. Carré — cliquer sur deux coins adjacents (1, 2) ; le côté égal se verrouille automatiquement à 90°, montré par un marqueur d'angle droit et des marques de longueur égale."></a></p>

Locus offre plusieurs façons de poser des formes à quatre côtés, chacune adaptée à une manière différente de penser la forme voulue. Cette page couvre les outils rectangle et carré.

## Rectangles

Il y a deux outils rectangle, et la différence tient à quels coins on clique.

Le **rectangle aligné XY** reste carré par rapport aux axes horizontal et vertical. On le place en cliquant sur **deux coins opposés** — un coin et le coin diagonalement à l'opposé. Quoi qu'on glisse, les côtés restent alignés sur la grille.

Le **rectangle dirigé** peut se placer à n'importe quel angle. On le place en cliquant sur **deux coins adjacents** — cette première arête fixe à la fois la longueur et l'inclinaison du rectangle — puis en réglant la largeur du côté opposé. On peut régler cette largeur de deux façons : en cliquant sur un **point de passage** par lequel l'arête lointaine doit passer, ou en tapant une **valeur de largeur** directement. C'est l'outil à privilégier quand on veut un rectangle tourné hors de la grille.

## Carrés

L'outil **carré** fonctionne comme les deux premiers clics du rectangle dirigé, mais la forme est verrouillée carrée. On clique sur **deux coins adjacents** pour fixer un côté, et l'autre côté est tourné d'un angle fixe de 90° à partir de lui — donc la largeur correspond toujours automatiquement à la longueur du côté. Pas besoin de troisième clic.

> [!TIP]
> On peut aussi obtenir un vrai carré directement depuis le rectangle aligné XY en maintenant **Maj** en plaçant le deuxième coin — cela force une largeur et une hauteur égales. Voir [Contraindre la création avec Maj](constrain).

## Rectangles et carrés sont des contours, pas des remplissages

Les rectangles et les carrés se dessinent comme un **groupe de contour**, pas comme un bloc de couleur rempli. Chacun est un paquet ordonné de ses quatre points de coin et quatre segments de limite, gardés ensemble comme un groupe. Cela correspond à l'approche « dessiner les courbes, remplir à la demande » de Locus — on obtient une géométrie de contour modifiable qu'on peut remplir plus tard si on veut, plutôt qu'une région pleine imposée d'emblée.

Comme les coins sont de vrais points, on peut glisser n'importe quel coin pour redimensionner, et la forme reste un vrai rectangle pendant qu'on le fait. Supprimer le rectangle retire tout son groupe proprement. Un rectangle de largeur ou de hauteur nulle est rejeté, donc on ne peut pas en créer un plat par accident.

## Voir aussi

- **Dans le graphe de nœuds :** [Rectangle : aligné XY](node-rectangle-xy-aligned) · [Rectangle : dirigé](node-rectangle-directed) · [Carré](node-square) — construire les mêmes rectangles sous forme de nœuds.
