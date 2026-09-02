<!-- breadcrumb -->
[Accueil](Home) › Phyllotaxie — une dispersion façon tournesol

‹ Précédent : [Le système de pavage aléatoire](random-tiler) | Suivant : [Le pipeline de demi-teintes](pipeline) ›

# Motifs et symétrie

<!-- /breadcrumb -->

# Phyllotaxie — une dispersion façon tournesol

*Une courte recette pratique — placer des centaines de points sur une spirale entièrement pilotée par le graphe de nœuds.*

<p align="center"><a href="../images/fr/diagrams/const-golden-angle.png"><img src="../images/fr/diagrams/const-golden-angle.png" width="100%" alt="Une dispersion phyllotaxique façon tournesol : des points placés à des tours successifs de 137,5° avec un rayon qui croît comme la racine carrée de l'index"></a></p>

<p align="center"><a href="../images/fr/diagrams/phyllotaxis-graph.png"><img src="../images/fr/diagrams/phyllotaxis-graph.png" width="100%" alt="Le graphe de nœuds de la phyllotaxie : Série alimente deux branches — l'une, Multiplier par goldenAngle, donne les angles ; une Puissance de 0,5 puis Multiplier par spacing donne les rayons — les deux vers Point : polaire, dont les points alimentent Placer, qui appose un motif à chacun."></a></p>

C'est la spirale que fait une tête de tournesol — des centaines de fleurons empaquetés si régulièrement qu'aucun vide ni aucune couture n'apparaît nulle part dans le disque. On ne les place pas à la main. On décrit la règle une seule fois dans le graphe de nœuds et on laisse tout le champ en découler.

## La règle derrière la spirale

Numéroter les points `0, 1, 2, 3, …` et placer le point `i` à partir de deux valeurs calculées à partir de son index :

- **Angle** — `i × goldenAngle`, où `goldenAngle` vaut **137,50776°**. Chaque point se trouve un tour doré plus loin que le précédent. Cet angle est la raison pour laquelle les fleurons ne s'alignent jamais en rayons : aucun nombre entier de tours ne se répète, donc chaque nouveau point atterrit dans le plus grand vide restant.
- **Rayon** — `spacing × √i`. La racine carrée est ce qui fait que le disque s'empaquette **uniformément**. L'aire croît avec le carré du rayon, donc faire progresser le rayon en √i donne à chaque point successif la même part d'aire — les fleurons gardent la même taille du centre jusqu'au périmètre.

`goldenAngle` est une constante nommée de la palette : on ne tape pas les chiffres, on tape son nom et on le dépose comme un Nombre. Voir [Constantes et conversions d'unités](constants) pour la palette complète.

## Le construire dans le graphe de nœuds

Tout ce qui suit se passe dans la fenêtre de Nœuds. Le nœud [Calcul](node-math) est **conscient des listes** — on lui donne une liste entière et il applique son opération à chaque élément — donc on construit toute la dispersion sans une seule boucle.

1. **[Série](node-series)** — régler **Nombre 400, Début 0, Pas 1**. C'est la liste d'index `i` : les nombres `0, 1, 2, … 399` sur un câble épais.
2. **[Calcul](node-math)** réglé sur **×**, avec **A = i** et **B = goldenAngle**. Chaque index est multiplié par l'angle doré, donnant la liste des **angles**.
3. Construire les rayons en deux étapes :
   - **[Calcul](node-math)** réglé sur **^ (puissance)**, avec **A = i** et **B = 0,5** — c'est √i pour chaque index.
   - **[Calcul](node-math)** réglé sur **×**, avec **B = spacing** (commencer autour de **8**). Cela met √i à l'échelle en la liste des **rayons**. Comme Calcul mappe sur la liste, les deux opérations s'exécutent sur les 400 index à la fois.
4. **[Point : polaire](node-point-polar)** — câbler **Angle = angles**, **Rayon = rayons**, et laisser **Centre** à l'origine. Il lit les deux listes index par index et renvoie la **liste de points** — la spirale elle-même.
5. **[Placer](node-place)** un petit motif sur ces points pour faire pousser un fleuron à chacun — ou câbler la liste des **rayons** dans un **[Cercle : centre + rayon](node-circle-center-radius)** (son entrée Rayon est consciente des listes) pour que chaque cercle grandisse vers le périmètre.
6. **Réaliser** pour cuire les fantômes en géométrie réelle qu'on peut sélectionner et sur laquelle continuer à construire.

## Jouer avec

Changer une seule entrée et tout le champ répond en direct :

- **Nombre** fixe à quel point le disque est rempli — pousser [Série](node-series) jusqu'à 800 pour une tête plus dense, descendre à 100 pour une tête clairsemée.
- **spacing** fixe à quel point les fleurons s'empaquettent serré — une valeur plus petite tire toute la spirale vers l'intérieur.
- **goldenAngle** est le nombre magique. L'éloigner ne serait-ce que d'une fraction de degré de 137,50776° et l'empaquetage régulier s'effondre en bras courbes visibles — un bon moyen de voir exactement ce que fait l'angle doré.

## Voir aussi

- [Série](node-series) — la liste d'index qui pilote toute la dispersion.
- [Point : polaire](node-point-polar) — transforme des paires angle-rayon en points.
- [Calcul](node-math) — arithmétique consciente des listes pour les angles et les rayons.
- [Constantes et conversions d'unités](constants) — où vivent `goldenAngle` et le reste de la palette.
- [Listes et collections](lists-collections) — comment le câble épais transporte une liste entière à travers un seul nœud.
