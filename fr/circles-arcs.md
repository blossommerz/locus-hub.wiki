<!-- breadcrumb -->
[Home](Home) › Cercles et arcs

‹ Précédent : [Lignes, demi-droites et segments](lines) | Suivant : [Ellipses](ellipses) ›

# Modélisation — Dessiner

<!-- /breadcrumb -->

# Cercles et arcs

*Dessinez des cercles par centre et point, par rayon au compas, ou par trois points, et balayez des arcs exacts.*

<p align="center"><a href="../images/fr/diagrams/circle-methods.png"><img src="../images/fr/diagrams/circle-methods.png" width="100%" alt="Trois façons de construire un cercle. Cercle : centre + point — un centre et un point sur le cercle, reliés par un rayon. Cercle : centre + rayon — le rayon pris d'un autre objet : un cercle source transmet son rayon au nouveau cercle. Cercle : 3 points — le cercle circonscrit passant par trois points. Le cercle produit est bleu ; les points définissants et la géométrie source sont foncés."></a></p>

Les cercles et les arcs dans Locus sont exacts — ils restent une véritable géométrie circulaire de bout en bout, plutôt que d'être approximés par de nombreuses arêtes courtes. Cette précision est ce qui permet aux booléens, décalages et exports de sortir propres.

## Cercle par centre et point

Le cercle le plus direct : cliquez sur un centre, puis cliquez sur un deuxième point qui se trouve sur le cercle. La distance entre les deux est le rayon. Comme les deux sont des points en direct, faire glisser l'un ou l'autre redimensionne ou déplace le cercle, et tout ce qui est construit dessus suit.

## Cercle par centre et rayon (le compas)

Le cercle au compas fixe son rayon à partir d'une **valeur** plutôt que d'un point sur le cercle. Cliquez sur un centre, puis fournissez le rayon de l'une des deux façons :

- Tapez un **nombre**.
- Tirez le rayon d'un objet existant — cliquez sur un segment (sa longueur devient le rayon) ou sur un autre cercle ou arc (son rayon devient le rayon).

Quand vous tirez le rayon d'un autre objet, le lien reste en direct : redimensionnez cette source et chaque cercle au compas construit à partir d'elle se redimensionne aussi. C'est la façon de garder une famille de cercles verrouillés sur une taille commune et modifiable.

## Cercle par trois points (cercle circonscrit)

Cliquez sur trois points et Locus dessine l'unique cercle qui passe par tous les trois — le cercle circonscrit. Son centre et son rayon sont dérivés des trois points, donc il reste en direct pendant que vous les faites glisser. Si les trois points tombent en ligne droite, il n'y a pas de cercle à dessiner, et ce cas est simplement ignoré.

## L'outil Arc

<p align="center"><a href="../images/fr/diagrams/arc-winding.png"><img src="../images/fr/diagrams/arc-winding.png" width="70%" alt="Les mêmes points centre, début et fin dans les deux panneaux. Arc mineur : orienter le curseur dans le sens court valide l'arc le plus court (l'arc alternatif, plus long, est montré en pointillés). Arc majeur : orienter dans le sens long valide l'arc le plus long (le plus court en pointillés). Une flèche montre le sens de balayage le long de l'arc validé."></a></p>

Un arc est un cercle partiel. Cliquez sur un centre, puis un point de départ, puis **orientez le curseur** pour balayer l'arc jusqu'à sa fin — l'arc se prévisualise en direct pendant que vous bougez, et le clic le valide. Le rayon vient de la distance centre-début.

L'orientation est ce qui vous donne le contrôle sur le sens que prend l'arc. Balayez dans le sens court pour l'arc mineur, ou emmenez le curseur dans le sens long pour valider l'arc majeur. (Quand un arc est plutôt construit à partir d'un ensemble fixe de trois points, il prend le chemin court entre eux.)

## Remplir un cercle ou une ellipse

Un cercle entier (ou une [ellipse](ellipses)) est un objet **remplissable** à part entière — vous n'avez pas besoin de l'envelopper dans une boucle de région pour lui donner un remplissage. Deux façons de le faire :

- Sélectionnez le cercle et utilisez l'outil **Région**, ou
- Choisissez l'outil **Remplissage** et cliquez **à l'intérieur** du cercle.

Dans les deux cas, Locus remplit la courbe fermée sur place. Son échantillon de Remplissage s'affiche alors dans la bande de style des Calques, son intérieur devient sélectionnable au clic, et le remplissage **s'exporte en SVG** (voir [Exporter en SVG](export-svg)). Quand des cercles sont imbriqués, cliquer avec l'outil Remplissage remplit le **plus petit** cercle englobant le clic.

> [!TIP]
> Comme les cercles et les arcs restent exacts, un booléen entre eux ressort sous forme d'arcs — pas comme une approximation polygonale — et les décalages et l'export SVG restent exacts eux aussi. Préférez de vrais arcs à des polygones à nombreux côtés dès que la précision compte.

## Voir aussi

- **Dans le graphe de nœuds :** [Cercle : centre + point](node-circle-center-point) · [Cercle : centre + rayon](node-circle-center-radius) · [Cercle : 3 points](node-circle-3-points) · [Arc](node-arc) — construisez les mêmes cercles et arcs sous forme de nœuds.
