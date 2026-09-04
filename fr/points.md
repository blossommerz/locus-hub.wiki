<!-- breadcrumb -->
[Accueil](Home) › Points

‹ Précédent : [Bases du canevas](canvas) | Suivant : [Saisie des coordonnées](coordinate-entry) ›

# Modélisation — Dessin

<!-- /breadcrumb -->

# Points

*Points libres, curseurs sur objets, intersections, milieux, division de segments, et déplacement fin avec les touches fléchées.*

<p align="center"><a href="../images/fr/diagrams/points-kinds.png"><img src="../images/fr/diagrams/points-kinds.png" width="100%" alt="Cinq types de points côte à côte : un point libre avec quatre flèches de glissement ; un point mobile sur un cercle avec un arc de trajet vert qui suit la courbe ; un point d'intersection où deux lignes se croisent, marqué d'un réticule ; un milieu entre les points A et B ; et un segment de A à B divisé en quatre parties égales par trois points intérieurs. Les points de définition sont dessinés en foncé ; les points calculés (intersection, milieu, diviser) sont en bleu."></a></p>

Les points sont les ancrages sur lesquels tout le reste se construit. Locus garde plusieurs types de points, et la différence entre eux tient à *la façon dont chacun est positionné* — certains se glissent librement, certains sont épinglés sur une courbe, certains sont calculés à partir d'autres objets et se mettent à jour d'eux-mêmes.

## Points libres

Un point libre est un point qu'on place n'importe où et qu'on glisse à volonté. C'est le bloc de construction le plus basique et il se comporte comme un paramètre de votre design : le déplacer, et tout ce qui est construit dessus suit.

Déplier la ligne d'un point libre dans le panneau Calques et on trouve des champs **X** et **Y** modifiables. Taper un nombre pour fixer une coordonnée exactement. Ces champs acceptent aussi de simples expressions `+` et `−`, donc on peut taper quelque chose comme `12 + 5` pour additionner, ou commencer par un moins pour soustraire — pratique pour ajuster une coordonnée d'une quantité connue sans faire le calcul soi-même. Les modifications se valident à la touche Entrée et forment une seule étape d'annulation.

> [!TIP]
> Pour **placer** un point à des coordonnées exactes en un seul geste — plutôt que d'en déposer un puis de l'éditer — taper les coordonnées directement dans la palette de commandes. Voir [Saisie des coordonnées](coordinate-entry).

> [!NOTE]
> Seuls les points libres faits à la main sont modifiables de cette façon. Les points qu'un nœud a créés, ou qui sont dérivés (curseurs, intersections, milieux), montrent leurs coordonnées en lecture seule — ils sont pilotés par leurs parents, donc on les change en changeant ce qui les définit.

### Choisir parmi des points empilés

Quand deux points réels et cliquables ou plus atterrissent au même endroit — un point placé à la main posé exactement sur un point de nœud réalisé, par exemple — cliquer là avec l'outil Point ne saisit pas silencieusement celui qui se trouve dessus par hasard. Un petit sélecteur apparaît, listant chaque candidat, pour que vous choisissiez celui que vous voulez vraiment — le même sélecteur de désambiguïsation utilisé ailleurs pour une sélection qui se chevauche (voir [Se déplacer dans le canevas](canvas#selecting-objects)). Un point unique, un simple croisement, ou un espace vide n'est pas affecté — le sélecteur n'apparaît qu'une fois qu'il y a une véritable pile parmi laquelle choisir.

## Points sur un objet (curseurs)

Déposer un point sur un segment, une demi-droite, une ligne, un cercle, un arc ou une ellipse et il se lie à cette courbe, libre de glisser **le long** d'elle mais jamais d'en sortir. On les appelle souvent des points mobiles. Quand on en glisse un, il reste projeté sur son hôte ; sur un arc ou un arc elliptique il se bloque au balayage, et sur un cercle ou une ellipse complète il en fait le tour.

On peut en créer un délibérément avec l'outil sur objet, ou simplement déposer un point sur une courbe en dessinant — l'indice d'aimantation en anneau vert (voir [le guide du canevas](canvas)) indique que la liaison va se faire.

## Points d'intersection

Cliquer là où deux objets se croisent et Locus crée un point d'intersection lié aux **deux**. Il se recalcule à chaque image, donc il suit le croisement quand l'un ou l'autre objet bouge — glisser le rayon d'un cercle et l'intersection suit. Cela fonctionne sur toute combinaison de segments, lignes, demi-droites, cercles et arcs.

Un point d'intersection se souvient de ses deux objets sources, et on peut échanger l'un ou l'autre depuis le panneau Calques : le point se replace sur le croisement le plus proche de la nouvelle paire.

## Milieux

L'outil milieu dépose un point exactement à mi-chemin entre deux points, en suivant les deux à mesure qu'ils bougent. Il existe aussi une **forme à segment unique** : cliquer sur un segment et on obtient directement son milieu, sans choisir séparément les deux extrémités.

Le milieu est une construction à **double forme** — il peut être défini soit par deux points isolés, soit par un segment, et on peut le redéfinir entre les deux plus tard. Double-cliquer sur sa ligne de référence et choisir un segment pour le faire passer en défini-par-segment, ou choisir des points pour revenir à l'autre forme. (La médiatrice fonctionne de la même façon — voir [Lignes, demi-droites et segments](lines).)

## Diviser : n parties égales

Diviser est le grand frère du milieu. Choisir deux points — ou un seul segment — puis entrer un nombre de parties, et Locus dépose les points intérieurs qui divisent le segment en autant de morceaux égaux. Demander quatre parties et on obtient les trois points entre les extrémités. Avec un compte de deux, Diviser donne exactement le milieu unique, ce qui en fait une généralisation propre de la même idée.

## Déplacement fin avec les touches fléchées

<p align="center"><a href="../images/fr/diagrams/points-nudge.png"><img src="../images/fr/diagrams/points-nudge.png" width="100%" alt="Déplacement fin aux touches fléchées. Un point libre se déplace en X et Y libres — les quatre touches fléchées le font avancer vers le haut, le bas, la gauche ou la droite. Un point mobile se déplace le long de sa courbe hôte à la place : la pression de touche le fait avancer le long de la courbe, en suivant la tangente, plutôt qu'en X/Y libres."></a></p>

Avec le panneau de modélisation actif (et sans saisie en cours dans un champ), les touches fléchées déplacent le point sélectionné d'un petit pas. Haut le déplace vers le haut, et les quatre touches correspondent aux directions évidentes. Maintenir Maj pour se déplacer dix fois plus loin pour un grand saut, ou Option pour un dixième du pas pour un ajustement fin. Déplacer plusieurs points sélectionnés à la fois forme une seule étape d'annulation.

La taille du pas se règle dans les Réglages et s'exprime dans votre unité de travail actuelle, donc la valeur par défaut est un dixième de millimètre et s'adapte naturellement si vous changez d'unité.

Les points mobiles se déplacent aussi finement, mais ils bougent **le long de leur hôte** plutôt qu'en X/Y libres. La flèche pressée fait avancer le point dans quelque direction que ce soit qui longe la courbe — donc sur une courbe peu prononcée les touches gauche/droite le déplacent et sur une courbe raide ce sont haut/bas. Une touche pressée perpendiculairement à la courbe déplace quand même le point plutôt que de ne rien faire. Quand un point mobile est poussé jusqu'à l'extrémité bloquée de son hôte, la pression de touche ne fait simplement rien (pas d'étape d'annulation gâchée).

> [!NOTE]
> Le déplacement fin aux touches fléchées s'applique aux points libres et aux points mobiles. Les points calculés — intersections, milieux, points de division — et les points verrouillés ne sont pas déplacés ainsi, parce que leur position vient de leurs parents.

## Voir aussi

- **Dans le graphe de nœuds :** [Point](node-point) — construire le même point sous forme de nœud.
