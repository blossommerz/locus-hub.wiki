<!-- breadcrumb -->
[Home](Home) › Notions de base du canevas

‹ Précédent : [Votre premier motif](first-pattern) | Suivant : [Points](points) ›

# Modélisation — Dessiner

<!-- /breadcrumb -->

# Se déplacer dans le canevas

*Faire un panoramique, zoomer, afficher/masquer la grille et les axes, aimanter en dessinant, et sélectionner des objets dans la fenêtre de modélisation.*

La fenêtre de modélisation est l'endroit où vous dessinez et modifiez la géométrie. Elle affiche une surface de dessin en direct avec une grille de fond et une paire d'axes passant par l'origine. Tout ce que vous construisez reste modifiable, donc apprendre à se déplacer et à sélectionner proprement est le fondement de tout le reste.

## Panoramique et zoom

Pour déplacer la vue, faites glisser avec le bouton central de la souris. Cela fait un panoramique du canevas sans perturber votre dessin ni votre sélection, donc vous pouvez y recourir à tout moment — même en plein placement d'un point.

La molette de défilement zoome, et elle zoome **vers le curseur** : pointez le détail que vous voulez inspecter et défilez vers l'avant, et cet endroit reste sous votre pointeur à mesure que la vue s'agrandit. Défilez dans l'autre sens pour reculer. Comme le zoom suit le curseur, vous avez rarement besoin de faire un panoramique et un zoom comme des étapes séparées — visez, puis zoomez. Le zoom va loin — jusqu'à 800× — donc vous pouvez travailler dans le détail fin sans que la géométrie ne perde en précision.

La fenêtre est divisée en deux au milieu, avec la surface de modélisation à gauche et l'éditeur de nœuds à droite. La ligne de séparation entre les deux se fait glisser : saisissez-la et faites-la coulisser pour donner plus de place à l'un ou l'autre côté. Les deux canevas réajustent leur contenu en direct pendant que vous faites glisser, ce qui est pratique pour cadrer un design en vue d'une capture d'écran.

## La grille et les axes

Le fond affiche une grille en espace monde avec des lignes secondaires claires et des lignes principales accentuées, plus les deux axes passant par l'origine — l'axe X est un rouge atténué, l'axe Y un vert atténué. La grille est **adaptative et sensible à l'unité** : son espacement suit les mêmes paliers nets 1 / 2 / 5 que les règles, dans votre unité d'affichage actuelle (mm, po, pi ou m), donc une ligne de grille tombe toujours sur un nombre rond. En zoomant, elle se subdivise en un pas plus fin, et en dézoomant elle s'élargit ; les lignes de grille s'alignent exactement avec les graduations des règles — la grille sert donc aussi de règle en taille réelle à n'importe quel zoom.

> [!NOTE]
> La grille et les axes ne sont que des repères de référence. Ils n'apparaissent jamais dans les exports et n'affectent jamais votre géométrie.

## Le mode schématique

<p align="center"><a href="../images/fr/diagrams/schematic-mode.png"><img src="../images/fr/diagrams/schematic-mode.png" width="72%" alt="La même rosace montrée deux fois. À gauche, en mode normal : régions remplies, traits colorés d'épaisseur variable, et un cercle repère en pointillés. À droite, en mode schématique : chaque forme remplie lavée d'un gris clair uni, chaque arête réduite à un simple trait fin noir d'une épaisseur constante, les pointillés disparus — le dessin se lit comme de simples marqueurs gris aux contours nets."></a></p>

Le **mode schématique** (Affichage ▸ Schématique, **⌘Y**) réduit le dessin à un schéma simplifié — les formes remplies deviennent des marqueurs gris plats aux arêtes fines nettes, pour que vous lisiez la *structure* plutôt que le style. Tant qu'il est activé :

- **Remplissages gris marqueurs.** Chaque forme remplie est lavée d'un gris neutre clair et uni — son propre remplissage et sa couleur mis de côté — pour que les solides se lisent comme de simples blocs remplis, pas comme une illustration stylisée.
- **Un trait fin constant.** Chaque arête devient une simple ligne fine de la même épaisseur, ignorant l'épaisseur enregistrée de chaque objet *et* le niveau de zoom — donc une plume de 0,13 mm et une plume de 2 mm se lisent identiquement, et rien ne s'épaissit en zoomant.
- **Pas de pointillés.** Les styles en pointillés se dessinent pleins ; le mode schématique concerne la forme, pas sa décoration.
- **Se lit sur le thème.** Le trait fin est noir sur un canevas clair et blanc sur un canevas sombre, et les fantômes d'aperçu deviennent gris uni — pour toujours ressortir.

La sélection recolore toujours une ligne, donc vous pouvez choisir et modifier normalement avec le mode schématique activé. C'est une *vue* — cela ne change rien à votre géométrie ni à vos styles, et le désactiver restaure exactement chaque remplissage, épaisseur et pointillé tels qu'ils étaient.

## Aimantation pendant le dessin

<p align="center"><a href="../images/fr/diagrams/node-edit-snap-points-effect.png"><img src="../images/fr/diagrams/node-edit-snap-points-effect.png" width="33%" alt="Aimanter aux points : un point orange marque où le nouveau point va atterrir sur un point existant"></a><a href="../images/fr/diagrams/node-edit-snap-intersections-effect.png"><img src="../images/fr/diagrams/node-edit-snap-intersections-effect.png" width="33%" alt="Aimanter aux intersections : un réticule bleu là où deux objets se croisent"></a><a href="../images/fr/diagrams/node-edit-snap-objects-effect.png"><img src="../images/fr/diagrams/node-edit-snap-objects-effect.png" width="33%" alt="Aimanter aux objets : un anneau vert liant le point à l'objet en dessous comme un point mobile"></a></p>

Pendant qu'un outil de placement de point est actif, le canevas surveille où atterrit votre curseur et prévisualise l'endroit le plus intelligent pour déposer le point. Vous verrez l'un de trois indices, dans l'ordre de préférence du clic :

- Un **point orange** signifie que le point va s'aimanter sur un point existant.
- Un **réticule bleu** signifie que le point va atterrir exactement sur un croisement de deux objets, et il se lie aux deux — donc il reste sur l'intersection quel que soit l'objet qui bouge.
- Un **anneau vert** signifie que le point va se lier à l'objet en dessous comme un point mobile, libre de se déplacer uniquement le long de cet objet.

Si rien de cela ne s'applique, vous obtenez un simple point libre. L'intersection est toujours préférée à un point mobile, donc un croisement vous donne toujours de façon fiable un point d'intersection à deux parents plutôt qu'un point collé à un seul objet.

## Sélectionner des objets

Un simple clic sélectionne un objet. Cliquer dans l'espace vide désélectionne. La sélection est **ordonnée** et prend en charge plusieurs objets, ce qui compte pour les outils où l'ordre dans lequel vous choisissez les choses change le résultat (les booléens, par exemple).

Pour construire une sélection, maintenez Maj et cliquez pour en ajouter d'autres, ou maintenez Commande (Contrôle sous Windows) pour basculer un seul élément dans ou hors de la sélection. Quand plusieurs objets se chevauchent sous le curseur, un petit sélecteur apparaît listant chaque candidat — les points d'abord, puis les autres objets du plus au-dessus vers le bas — pour que vous puissiez choisir exactement celui que vous voulez au lieu de deviner.

### Sélection au lasso

<p align="center"><a href="../images/fr/diagrams/node-draw-select-effect.png"><img src="../images/fr/diagrams/node-draw-select-effect.png" width="100%" alt="Sélection au lasso : une boîte bleue pleine (fenêtre) qui ne saisit que les objets entièrement enfermés, contre une boîte verte en pointillés (croisement) qui saisit tout ce qu'elle touche"></a></p>

Faites glisser sur l'espace vide pour tracer une boîte élastique, et la direction dans laquelle vous glissez fixe la règle :

- **De gauche à droite** est une sélection *fenêtre* (dessinée comme une boîte bleue pleine) — elle ne saisit que les objets qui tombent entièrement à l'intérieur.
- **De droite à gauche** est une sélection *croisement* (dessinée comme une boîte verte en pointillés) — elle saisit tout ce que la boîte touche, même partiellement.

Maintenez Maj pendant que vous glissez pour ajouter la prise du lasso à votre sélection actuelle au lieu de la remplacer.

> [!TIP]
> Tout ce que vous sélectionnez reste surligné, et un objet masqué que vous avez sélectionné s'affiche quand même pour que vous puissiez voir ce que vous avez choisi. Sélectionner les mêmes objets est aussi le point de départ de la plupart des outils de construction — voir [Points](points) et [Lignes, demi-droites et segments](lines).
