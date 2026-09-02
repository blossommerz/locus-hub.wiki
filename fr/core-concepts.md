<!-- breadcrumb -->
[Home](Home) › Concepts fondamentaux

‹ Précédent : [Licence et activation](licensing) | Suivant : [Visite de l'interface](interface-tour) ›

# Prise en main

<!-- /breadcrumb -->

# Concepts fondamentaux

*Les idées que suppose acquises le reste du manuel — construction contre graphe de nœuds, géométrie exacte, associativité, et la loi du compas et de la règle.*

Une poignée d'idées traversent tout Locus. Les comprendre une fois fait tomber en
place le reste du manuel.

## Construction contre graphe de nœuds

Locus a **deux façons de faire de la géométrie**, et elles sont complémentaires :

- **Construction** (fenêtre de Modélisation) — vous construisez des objets à la main,
  chacun défini par rapport aux autres : un milieu *de* deux points, une tangente *à*
  un cercle, une intersection *de* deux lignes. C'est direct et visuel.
- **Graphe de nœuds** (fenêtre de Nœuds) — vous décrivez la géométrie comme un flux de
  données à travers des nœuds. C'est paramétrique et reproductible : un seul curseur
  peut piloter cent copies.

Ni l'un ni l'autre ne remplace l'autre. Vous **dessinez généralement un motif par
construction**, puis vous le **répétez et le variez dans le graphe de nœuds**.

<p align="center"><a href="../images/fr/diagrams/two-ways.png"><img src="../images/fr/diagrams/two-ways.png" width="100%" alt="Deux panneaux côte à côte. À gauche, la fenêtre de Modélisation : une construction au compas et à la règle — les points A et B, le segment entre eux, deux arcs de compas qui se croisent, et la médiatrice passant par leur milieu, construite à la main. À droite, la fenêtre de Nœuds : un petit graphe de nœuds, un nœud Segment câblé à un nœud Rotation, décrivant la géométrie comme un flux de données."></a></p>

## La couleur indique le type

Locus colore chaque **type de donnée**, et la même couleur signifie le même type
*partout où vous regardez* — donc une fois que la palette est assimilée, vous pouvez
lire toute l'interface d'un coup d'œil.

Cela commence dans les **menus**. L'icône d'un outil est teintée selon ce qu'il
*produit* : les outils de point sont bleus, les outils de courbe (segments, lignes,
cercles) sont verts, et les outils de région (les booléens) sont orange.

<p align="center"><a href="../images/fr/diagrams/colour-menus.png"><img src="../images/fr/diagrams/colour-menus.png" width="80%" alt="Deux menus ouverts. Dans Dessiner, les outils Point et Milieu ont des icônes bleues (ils font des points) tandis que Segment, Cercle et Rectangle sont verts (ils font des courbes). Dans Combiner, Union, Intersecter, Différence et Remplissage sont tous orange (ils font des régions)."></a></p>

Choisissez un outil et cette couleur se transmet directement. Le **nœud** qu'il crée
porte la couleur sur son **en-tête** ; son **connecteur** de sortie est de la même
couleur ; et tout **câble** en sortant est dessiné dans cette couleur aussi.

<p align="center"><a href="../images/fr/diagrams/colour-headers.png"><img src="../images/fr/diagrams/colour-headers.png" width="88%" alt="Trois mini-nœuds. Un nœud Point a un en-tête bleu, un connecteur de sortie rond bleu, et un câble bleu ; un nœud Segment est vert avec un connecteur triangulaire vert et un câble vert ; un nœud Union est orange avec un connecteur carré et un câble orange — la même couleur sur l'en-tête, le connecteur et le câble dans chaque cas."></a></p>

Donc un en-tête vert, un connecteur vert et un câble vert disent tous la même chose :
*ceci est une courbe*. Les connecteurs ajoutent une **forme** par-dessus la couleur —
une sauvegarde adaptée au daltonisme — pour que vous puissiez toujours distinguer les
types sans vous fier uniquement à la couleur. Voir la palette complète sur
[Référence des types de données](data-types), et comment se lisent les câbles sur
[Connecteurs et câbles](sockets-and-wires).

## Tout est associatif

Les objets se souviennent de comment ils ont été définis. Une médiatrice *sait*
qu'elle coupe en deux un segment particulier ; déplacez le segment et la médiatrice se
déplace. Dans le graphe de nœuds, changer une valeur en amont réévalue tout ce qui est
en aval. Vous modifiez rarement la géométrie directement — vous modifiez les
**définitions**, et la géométrie suit.

## Lignes et arcs exacts

Toute la géométrie est **analytique** — de vraies lignes et arcs avec des
mathématiques exactes derrière, pas des polylignes qui font semblant d'être des
courbes. Le moteur booléen (union / intersection / différence) renvoie de **vrais
arcs**, donc les tracés restent lisses et les coins se rencontrent proprement à tout
zoom.

## La loi du compas et de la règle

Le canevas de Modélisation suit une seule loi de conception :

> Rien dans la construction qu'un **compas et une règle** ne pourraient faire.

Pas de saisie d'un angle au clavier, pas de rapporteur, pas de sommets placés
numériquement. C'est une contrainte délibérée qui garde les constructions honnêtes et,
pour le travail de motif, exactes.

> [!NOTE]
> **Le graphe de nœuds est une couche paramétrique**
> La loi du compas et de la règle régit le canevas de **construction**. Le **graphe
> de nœuds** est une couche paramétrique qui va délibérément plus loin — décalages,
> booléens, rotation et réseaux à angle arbitraire, grilles, champs pilotés par image.
> Pensez au canevas comme la construction pure et au graphe de nœuds comme la machine
> qui la répète et la fait varier.

## Unités

Locus travaille en interne en millimètres — la taille réelle de la pièce finie. Là où
les mesures apparaissent, elles sont à cette échelle réelle.

## Le pont

<p align="center"><a href="../images/fr/diagrams/realize-reference-bridge.png"><img src="../images/fr/diagrams/realize-reference-bridge.png" width="100%" alt="Flux de données à travers la frontière Modélisation | Nœuds : un objet dessiné dans la fenêtre de Modélisation est tiré dans le graphe de nœuds par un nœud Référence (un pointeur en direct, modèle → graphe de nœuds), traverse des opérations de nœuds, et atteint un nœud Réaliser dont la sortie est renvoyée dans le modèle comme une géométrie réalisée que le graphe de nœuds gère (graphe de nœuds → modèle). Référence et Réaliser sont les deux ponts de direction opposée entre les fenêtres."></a></p>

Les deux fenêtres échangent de la géométrie via deux nœuds :

- **Référence** prend un objet du modèle et l'alimente *dans* le graphe de nœuds.
- **Réaliser** prend la géométrie du graphe de nœuds et la rend *réelle* dans le
  modèle.

Tout ce que vous construisez finit par circuler sur ce pont. Voir
**[Relier Modélisation et Nœuds](realize)**.

## Voir aussi

- [Communauté et assistance](community) — poser des questions, partager votre travail et obtenir une licence.
