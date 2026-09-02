<!-- breadcrumb -->
[Accueil](Home) › Bienvenue

Suivant : [Comment Locus est né](history) ›

# Prise en main

<!-- /breadcrumb -->

# Bienvenue dans Locus Studio

*Ce qu'est Locus Studio, à qui il s'adresse, et comment ses deux fenêtres s'assemblent.*

<a href="../images/welcome/two-windows.png"><img src="../images/welcome/two-windows.png" width="100%" alt="L'interface complète de Locus Studio : la fenêtre de Modélisation à gauche montrant un motif de tuile ogive bleu en construction, le panneau Calques au milieu listant les objets de construction groupés, et la fenêtre de Nœuds à droite avec le graphe de nœuds Tuile → Décalage → cluster p1 qui répète le motif"></a>

Locus Studio est une application pour concevoir des **motifs géométriques** paramétriquement.
Elle a été construite depuis zéro pour remplacer un patchwork d'outils de design généralistes par
une seule application qui parle directement le langage de la géométrie - construction exacte, symétrie et sortie vectorielle propre.

## L'idée des deux fenêtres

<a href="../images/welcome/finished-pattern.png"><img src="../images/welcome/finished-pattern.png" width="100%" alt="Un motif Locus fini : un tissage en tuiles os-de-chien/H entrelacées en gris avec des contours blancs sur un fond sombre, pavé à travers le plan"></a>

Tout dans Locus vit dans l'un de deux espaces de travail, et ils sont liés en direct :

- **La fenêtre de Modélisation** est un canevas de géométrie dynamique. Vous placez des points et construisez avec
  des segments, des lignes, des demi-droites, des cercles, des arcs, des bissectrices, des tangentes et des booléens — chacun
  une vraie construction qui reste modifiable. Glisser un point de définition et tout ce qui est construit
  dessus se met à jour.

- **La fenêtre de Nœuds** est un graphe de flux de données visuel, bâti à la main sur un canevas. Des connecteurs typés
  transportent des données le long de câbles de nœud en nœud — un curseur dans un rayon de cercle, une grille dans
  un réseau — et le résultat se matérialise de retour dans la fenêtre de Modélisation.

Vous vous déplacerez constamment entre les deux. Un bon modèle mental : **la fenêtre de Modélisation est
là où vous dessinez et décidez ; la fenêtre de Nœuds est là où vous paramétrez et répétez.**

## À quoi ça sert

Le but final est un **motif fini, utilisable**. Locus connaît les 17 groupes de
symétrie de papier peint, peut disperser des tuiles sous hasard contrôlé, et peut piloter la
géométrie à partir d'une image pour créer des champs façon demi-teinte. Les designs finis s'exportent en
**SVG** — des chemins vectoriels propres et exacts, prêts à utiliser dans tout outil qui lit les vecteurs.

## À quoi ressemble la géométrie ici

Locus garde la géométrie comme des **lignes et des arcs exacts**, pas des polylignes approximant
des courbes. Son noyau booléen renvoie de vrais arcs depuis l'union, l'intersection et la différence.
En pratique, cela signifie que les coins se rejoignent où ils devraient et que les courbes restent lisses à n'importe quel
zoom — ce qui compte pour toute sortie précise.

## Où aller ensuite

- **[Installation et lancement](install)** — faire tourner l'application.
- **[Visite de l'interface](interface-tour)** — ce qui est à l'écran.
- **[Votre premier motif](first-pattern)** — un parcours complet.
- **[Concepts fondamentaux](core-concepts)** — les idées que suppose le reste du manuel.

## Voir aussi

- [Communauté et assistance](community) — poser des questions, partager votre travail, et obtenir une licence.
