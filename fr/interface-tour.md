<!-- breadcrumb -->
[Accueil](Home) › Découverte de l'interface

‹ Précédent : [Concepts de base](core-concepts) | Suivant : [Votre premier motif](first-pattern) ›

# Prise en main

<!-- /breadcrumb -->

# Découverte de l'interface

*La barre de menus, la fenêtre de Modélisation, le panneau Calques, la fenêtre des Nœuds et la palette de commandes.*

Quand Locus s'ouvre, vous obtenez un **document vierge** — aucune scène de démonstration — réparti entre les deux espaces de travail. Voici ce qui apparaît à l'écran.

## La barre de menus

Dans l'application de bureau, Locus pilote une **véritable barre de menus native** — en haut de l'écran sur macOS, ou en haut de la fenêtre sur Windows. Quand la fenêtre de modèle a le focus, les menus s'enchaînent ainsi : **Fichier · Édition · Affichage · Dessiner · Construire · Combiner · Transformer · Sélectionner · Fenêtre · Aide** (plus le menu App sur macOS). La barre est **contextuelle** : elle affiche les menus de Modélisation quand la fenêtre de modèle a le focus, et les menus de Nœuds quand c'est la fenêtre de nœuds.

<p align="center"><a href="../images/interface-tour/menubar-mac.png"><img src="../images/interface-tour/menubar-mac.png" width="100%" alt="La barre de menus macOS : le menu Apple, puis Locus Studio, Fichier, Édition, Affichage, Dessiner, Construire, Combiner, Transformer, Sélectionner, Fenêtre, Aide"></a></p>

<p align="center"><a href="../images/interface-tour/menubar-win.png"><img src="../images/interface-tour/menubar-win.png" width="100%" alt="La barre de menus Windows dans la barre de titre de la fenêtre : Fichier, Édition, Affichage, Dessiner, Construire, Combiner, Transformer, Sélectionner, Fenêtre, Aide, chacun avec sa lettre d'accès rapide soulignée"></a></p>

Dans la fenêtre de modèle se trouve aussi une **barre de menus en icônes** — les mêmes menus dessinés en icônes indépendantes de la langue, pour que les outils se lisent de la même façon quelle que soit la langue de travail. Survolez une icône et une info-bulle donne son nom et une description d'une ligne.

<p align="center"><a href="../images/interface-tour/icon-menubar.png"><img src="../images/interface-tour/icon-menubar.png" width="100%" alt="La barre de menus en icônes de la fenêtre de modèle — Fichier, Édition, Affichage, Dessiner, Construire, Combiner, Transformer, Sélectionner, Fenêtre, et un disque Aide, tous en icônes — avec le menu Dessiner ouvert montrant sa liste complète d'outils (Sélectionner, Point, Segment, Ligne, Demi-droite, Cercle : centre + point, Cercle : centre + rayon, Cercle : par 3 points, Règle, Compas, Compas : rayon, Arc, Ellipse, Arc elliptique, Rectangle : aligné XY, Rectangle : dirigé, Carré, Cote) et une info-bulle au survol nommant Cercle : centre + point"></a></p>

> [!NOTE]
> **Fichier se trouve du côté Modélisation**
> Le menu **Fichier** (nouveau / ouvrir / enregistrer / exporter) appartient à la fenêtre de Modélisation — c'est elle qui possède le document. Si vous utilisez deux fenêtres, la fenêtre de nœuds n'a pas de menu Fichier.

## La fenêtre de Modélisation

<a href="../images/interface-tour/modeling-and-layers.png"><img src="../images/interface-tour/modeling-and-layers.png" width="100%" alt="La fenêtre de Modélisation à gauche — un cercle passant par les points A et B sur les axes d'origine — à côté du panneau Calques à droite, qui liste la hiérarchie de la construction : une ligne perpendiculaire L2, le cercle c1 (sélectionné) avec son CENTRE A et son RAYON B, la ligne L1, et les points B et A"></a>

Le canevas de construction, généralement à gauche. Vous y dessinez avec des outils : choisissez un outil (depuis une barre d'outils, un menu ou la palette de commandes), puis cliquez sur le canevas pour placer des points et construire des objets. Le canevas dispose en option d'une **grille** et d'**axes d'origine** (activables depuis le menu Affichage). Faites défiler pour zoomer, faites glisser l'arrière-plan vide pour vous déplacer.

## Le panneau Calques

<a href="../images/interface-tour/layers-panel.png"><img src="../images/interface-tour/layers-panel.png" width="360" alt="Le panneau Calques listant une construction : une ligne perpendiculaire et ses sources, un cercle avec ses points CENTRE et RAYON, et les points libres A et B, avec la bande de style en bas"></a>

À côté du canevas, le panneau Calques liste tout ce qui compose votre construction, avec sa hiérarchie. Depuis là, vous pouvez sélectionner des objets, les **grouper**, les **renommer**, les restyler (contour, remplissage, opacité), les **masquer/afficher**, et — pour les objets définis par d'autres objets — **redéfinir leurs sources**. La sélection fonctionne dans les deux sens : sélectionner dans le panneau surligne sur le canevas, et inversement.

Chaque icône, puce et option de style est détaillée sur la page complète **[Le panneau Calques](layers-panel)**.

> [!TIP]
> Le canevas et le panneau Calques sont deux vues de la même construction. Le cercle **c1** sur le canevas est la ligne **c1** surlignée dans le panneau, et le **CENTRE** et le **RAYON** en dessous sont les points **A** et **B** à partir desquels il a été construit — sélectionnez à un endroit et cela s'illumine à l'autre.

## La fenêtre des Nœuds

<a href="../images/interface-tour/nodes-window.png"><img src="../images/interface-tour/nodes-window.png" width="100%" alt="La fenêtre des Nœuds : un nœud Tile et un curseur Offset Distance alimentent un nœud Décalage, dont la sortie va dans un Cluster p1 (un nœud cluster empilé), puis dans un nœud Style, et enfin dans un nœud Aperçu (Géométrie, Visible, Nombres). Deux nœuds Couleur se branchent sur les entrées Remplissage et Contour du nœud Style. Les fils sont codés par couleur : orange pour la géométrie (régions), raisin pour les nombres, et jaune pour la couleur."></a>

Le graphe de nœuds à flux de données, généralement à droite. Les nœuds sont des blocs avec des **sockets d'entrée** d'un côté et des **sockets de sortie** de l'autre ; vous tirez un **fil** d'une sortie vers une entrée pour y faire circuler une donnée. Le graphe de nœuds s'évalue en direct — changez une valeur en amont et tout ce qui est en aval se recalcule.

Les sockets et leurs fils sont **codés par couleur selon le type de donnée** — géométrie, nombres, couleur — pour que vous puissiez lire d'un coup d'œil ce que transporte chaque connexion.

## La palette de commandes

<a href="../images/interface-tour/command-palette.png"><img src="../images/interface-tour/command-palette.png" width="480" alt="La palette de commandes avec « ci » saisi, correspondance floue de commandes : Cercle : centre + point (en surbrillance), Cercle : centre + rayon, Cercle : par 3 points, Ligne : tangente au cercle, Nettoyer : fusionner les points coïncidents, Centrer dans la vue, et d'autres"></a>

Une liste consultable de toutes les commandes et de tous les nœuds, chacun avec une courte description. Elle **apprend aussi votre façon de travailler**, en faisant remonter vers le haut les commandes que vous utilisez le plus. Une fois que vous avez appris quelques commandes et que la palette a appris comment vous travaillez, vous pouvez les lancer presque instantanément — il suffit de taper quelques lettres et d'appuyer sur Entrée. Et quand vous ne vous souvenez plus dans quel menu se trouve quelque chose, la palette est le moyen le plus rapide d'y accéder.

## La barre d'état

Épinglée en bas de la vue de Modélisation se trouve une **barre d'état** à trois zones :

<p align="center"><a href="../images/interface-tour/statusbar.png"><img src="../images/interface-tour/statusbar.png" width="100%" alt="La barre d'état : une zone de gauche remplie de la couleur d'accent du thème indiquant « Cercle : centre + point — cliquer sur un centre », une zone centrale indiquant « Enregistré », et une zone de droite affichant « Locus Studio v0.1.335 »"></a></p>

- **Gauche — la commande active.** Quand un outil ou une commande est en cours, cette zone se remplit de la couleur d'accent du thème et affiche la commande ainsi que sa prochaine invite de saisie (« cliquer sur un centre », « cliquer sur le deuxième point »). Au repos, elle affiche un discret **Prêt**. C'est la réponse en un coup d'œil à « une commande est-elle en cours, et qu'attend-elle ensuite ? »
- **Centre — messages.** Des avis passagers — enregistré, exporté, avertissements — apparaissent ici puis s'estompent.
- **Droite — la version.** La version de Locus Studio que vous utilisez.

## Suite

Prêt à construire quelque chose ? Direction **[Votre premier motif](first-pattern)**.

## Voir aussi

- [Communauté et assistance](community) — posez des questions, partagez votre travail et obtenez une licence.
