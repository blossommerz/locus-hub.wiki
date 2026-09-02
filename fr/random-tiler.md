<!-- breadcrumb -->
[Accueil](Home) › Le système de pavage aléatoire

‹ Précédent : [Lire la notation de symétrie](symmetry-notation) | Suivant : [Phyllotaxie](phyllotaxis) ›

# Motifs et symétrie

<!-- /breadcrumb -->

# Le système de pavage aléatoire

*Un hasard contrôlé à l'intérieur d'un groupe de papier peint — disperser un mélange de tuiles par cellule tout en gardant une symétrie stricte.*

Parfois on ne veut pas le même motif dans chaque cellule — on veut de la variété. Un champ où chaque cellule porte l'une de plusieurs tuiles, mélangées pour qu'il se lise comme vivant plutôt que mécanique, mais toujours verrouillé sur un vrai groupe de symétrie pour qu'il se répète et se lise comme un *motif*, pas comme du bruit. C'est le système de pavage aléatoire, et les designs qui l'utilisent portent `_rand` dans leur nom.

L'astuce est un hasard **contrôlé**. La dispersion est aléatoire quant à quelle tuile atterrit où, mais la symétrie de papier peint sous-jacente est stricte — chaque règle du groupe tient toujours. On obtient variété et structure en même temps.

## Les briques de base

Les clusters de pavage aléatoire sont assemblés à partir de quelques petites pièces en langage clair. On les câble rarement à la main — les clusters `_rand` le font pour vous — mais savoir ce que chacune fait rend le tout prévisible.

### Longueur de liste + Aléatoire

**Longueur de liste** compte combien de tuiles se trouvent dans votre collection. Lui donner un groupe de six tuiles et il rapporte six.

**Aléatoire** est un lancer de dé à graine. Lui donner une plage et une graine, et il produit un nombre — mais la *même* graine produit toujours le *même* résultat, donc votre motif est reproductible. Câbler Longueur de liste dans la borne supérieure d'Aléatoire et le dé lance automatiquement sur exactement autant de tuiles que vous en avez fournies. Ajouter ou retirer une tuile et la plage se redimensionne d'elle-même.

Aléatoire produit aussi une version **par point** : au lieu d'un seul nombre, il tire un choix indépendant à chaque position interrogée. C'est ce qui permet à un seul Aléatoire de donner une tuile différente à chaque cellule du réseau.

### PlaceVariant — choisir une tuile par site

**PlaceVariant** est le nœud qui fait la dispersion proprement dite. Il appose une copie sur chaque site du réseau, et à chaque site il choisit **quel** membre de votre collection déposer, selon un index. Câbler les tirages par point d'Aléatoire dans cet index et chaque cellule reçoit sa propre tuile — un vrai mélange, stable jusqu'à ce que vous changiez la graine. Lui donner à la place un nombre fixe simple et chaque cellule montre la même tuile, ce qui est pratique pour prévisualiser une seule option.

### Aléatoire par point — graine stable par index

Au début, le tirage par point était lié à la *position* de chaque cellule. Cela causait une bizarrerie frustrante : déplacer ou mettre à l'échelle tout le motif et chaque cellule était retirée au sort, brouillant votre arrangement soigneux. La correction ancre chaque tirage sur l'**index** de la cellule — sa place dans l'ordre d'émission — plutôt que sur sa position dans l'espace. Maintenant le mélange reste en place quand on transforme le motif ; une cellule garde sa tuile en déplaçant, mettant à l'échelle ou faisant pivoter le réseau.

> [!TIP]
> Si un motif `_rand` se remélange sans que vous ayez touché la graine, c'était autrefois le problème position-contre-index. Sur une version actuelle, le mélange devrait rester stable à travers les transformations — seul un changement de graine le remélange.

## Garder les tuiles entières intactes

Une tuile est souvent plus qu'une seule forme — plusieurs régions qui forment ensemble une unité. La dispersion doit déplacer une tuile comme un *tout*, pas éparpiller ses morceaux. Le système fait cela avec **un niveau d'imbrication de liste** : une collection de tuiles où chaque tuile peut porter ses propres plusieurs régions. Longueur de liste compte des *tuiles*, pas des formes isolées, et PlaceVariant appose une tuile entière — toutes ses régions ensemble — par cellule. Voir [Listes et collections](lists-collections) pour comment fonctionne cette imbrication.

## Un cluster `_rand` pour chaque groupe

Tout comme chaque groupe de papier peint est livré sous forme de cluster prédéfini, **chacun des 17 groupes est aussi livré avec un jumeau `_rand`** — `p1_rand`, `pm_rand`, `pgg_rand`, jusqu'à la famille hexagonale `p3m1`, `p31m`, `p6`, et `p6m`. Chaque jumeau réutilise exactement le domaine et les repères de son groupe, et ne change que l'étape de motif : au lieu de répartir un seul motif, il disperse une tuile aléatoire par cellule. On le dépose et on lui donne une **collection** de tuiles plus une **graine** au lieu d'un seul motif. Chaque cluster `_rand` vient avec son propre fichier d'exemple pour qu'on le voie fonctionner.

## Randomisation par copie

À l'intérieur d'une seule cellule, certains groupes font plusieurs copies d'une tuile — une cellule `p6` fait tourner six copies autour d'un point, par exemple. Par défaut, toute la rosette de six montre la *même* tuile choisie aléatoirement. Si vous préférez que chacune des six soit choisie indépendamment — six tuiles différentes dans une rosette — les nœuds **variante-symétrie** s'en chargent : ils apposent l'ensemble complet de rotations ou de symétries du groupe à chaque site et prennent un tirage aléatoire frais pour **chaque copie**, pas seulement chaque cellule. Cela déplace la variété du niveau cellule vers le niveau copie, pour un mélange plus riche.

> [!NOTE]
> Les pavages apériodiques — les pavages de Penrose et similaires, qui ne se répètent jamais exactement — sont **hors périmètre**. Le pavage aléatoire reste strictement à l'intérieur des 17 groupes de papier peint répétitifs : l'arrangement des tuiles varie, mais le motif pave toujours le plan de façon périodique.

## Voir aussi

- [Listes et collections](lists-collections) — l'imbrication qui garde les tuiles entières intactes.
- [Les 17 groupes de papier peint](wallpaper-groups) — les groupes sur lesquels chaque jumeau `_rand` est construit.
