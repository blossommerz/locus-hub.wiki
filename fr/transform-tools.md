<!-- breadcrumb -->
[Accueil](Home) › Outils de transformation

‹ Précédent : [Sélectionner des objets](selection) | Suivant : [Duplication, détachement et appartenance](duplicate-detach) ›

# Modélisation — Édition

<!-- /breadcrumb -->

# Outils de transformation

*Déplacer, faire pivoter, mettre à l'échelle et refléter des objets entiers comme des constructions en direct — pour qu'éditer la source mette à jour le résultat.*

## Le menu Transformer

<p align="center"><a href="../images/fr/diagrams/transform-tools.png"><img src="../images/fr/diagrams/transform-tools.png" width="100%" alt="Les quatre outils de transformation du canevas, chacun sur un motif en forme de L. Déplacer : la source glissée le long d'un vecteur en une copie déplacée. Échelle : une copie redimensionnée grandie depuis un centre le long de rayons de projection. Rotation : l'original à 9 heures balayé dans le sens horaire autour d'un centre en une copie pivotée. Symétrie : une copie reflétée à travers une ligne de miroir, sa chiralité inversée. Dans chacun, la source est neutre, le résultat en accent, et le contrôle de l'outil (vecteur, centre, arc, axe) en gris."></a></p>

Le menu Transformer contient quatre façons de reformer un objet directement sur le canevas :
**Déplacer**, **Échelle**, **Rotation**, et **Symétrie** (refléter). Chacun prend un objet
existant — ou un groupe entier — et produit un résultat en direct, du même type.

Avant de transformer, sélectionner les points sur lesquels agir. Lancer **Sélectionner
les racines** d'abord est la préparation habituelle : cela saisit les points fondamentaux pour
que toute la construction se déplace ensemble tandis que tout ce qui est bâti dessus reste connecté. Voir
[Sélectionner des objets](selection).

### Déplacer, Échelle, Rotation

Ces trois-là partagent une interaction. On choisit un **centre** autour duquel travailler, puis une
**référence**, puis on glisse une **poignée** :

- **Déplacer** — glisse la sélection de la quantité qu'on glisse, sans redimensionner ni tourner.
- **Échelle** — redimensionne autour du centre ; la distance de la poignée au centre
  par rapport à la référence fixe le facteur.
- **Rotation** — tourne autour du centre selon l'angle entre la référence et la
  poignée.

On peut aussi taper des valeurs exactes. Presser une touche numérique pendant le flux ouvre une
boîte de valeur — un facteur pour l'échelle, des degrés pour la rotation, ou un décalage pour le déplacement — et
l'appliquer précisément.

> [!NOTE]
> La rotation compte les **degrés positifs comme le sens horaire** à l'écran.

Pendant qu'on glisse, Locus dessine un retour visuel pour l'opération : un cercle et une ligne pour
l'échelle, des rayons et un arc pour la rotation, un vecteur pour le déplacement. Les clics de référence et de poignée
s'aimantent aux intersections et aux courbes proches.

### Symétrie (reflet)

Symétrie reflète un objet entier par rapport à un axe en une **image miroir en direct** du
même type — les segments restent des segments, les arcs restent des arcs, les cercles gardent leur rayon,
et les groupes reflètent leurs membres. C'est une commande de sélection : sélectionner le ou les objets
à refléter plus une ligne, un segment ou une demi-droite à utiliser comme axe de symétrie, puis lancer
Symétrie. Si une seule ligne infinie est sélectionnée, c'est l'axe ; sinon la
dernière ligne sélectionnée est utilisée.

## Ce sont des constructions associatives

<p align="center"><a href="../images/fr/diagrams/transform-assoc.png"><img src="../images/fr/diagrams/transform-assoc.png" width="90%" alt="Une symétrie comme construction en direct. Avant : un L original et sa copie miroir de l'autre côté de l'axe. Après édition de l'original — sa branche verticale dessinée deux fois plus haute — la copie miroir se met à jour pour correspondre automatiquement. La copie suit la source."></a></p>

Le point clé du menu Transformer : chaque résultat reste **lié à sa
source**. Si vous revenez déplacer, redimensionner ou éditer l'original, la copie transformée
se met à jour pour correspondre automatiquement. Supprimer la source (ou l'axe, pour une
symétrie) et le résultat disparaît avec elle. C'est ce qui fait de ces outils de vraies
constructions plutôt que des éditions ponctuelles.

> [!TIP]
> Comme le lien est en direct, vous pouvez ébaucher un motif, le symétriser ou le répartir en réseau, puis
> continuer à peaufiner l'original — tout l'arrangement suit.

## Différent des réseaux du graphe de nœuds

Ne pas confondre ces transformations de construction avec les nœuds de réseau du graphe de
nœuds, qui produisent de nombreuses copies sur une grille :

- **Réseau** — une simple grille orthogonale : un compte et un espacement en X et Y.
- **Réseau : dirigé** — pave le long de deux directions arbitraires plutôt que des
  rangées et colonnes droites, pour les réseaux cisaillés, obliques, hexagonaux ou centrés. Il
  offre aussi une option **Redressé** pour empêcher un réseau incliné de pencher, pour
  que le bloc global tende vers un rectangle tandis que chaque cellule atterrit toujours exactement sur
  le réseau.

Recourir au menu Transformer quand on veut déplacer ou refléter un objet précis
et que les modifications suivent ; recourir aux nœuds de réseau quand on veut un champ de
répétitions. Voir la [bibliothèque de nœuds](node-library) pour les réseaux.
