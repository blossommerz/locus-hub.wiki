<!-- breadcrumb -->
[Accueil](Home) › Listes et collections

‹ Précédent : [Garder le graphe de nœuds bien rangé](organizing) | Suivant : [Constantes et conversions d'unités](constants) ›

# La fenêtre des Nœuds

<!-- /breadcrumb -->

# Listes et collections

*Comment le graphe de nœuds transporte les listes, et les nœuds qui les rassemblent, les comptent et les indexent.*

Les fils ne transportent pas seulement des éléments uniques — ils transportent des **listes**. Une liste peut être un ensemble de points, un lot de courbes, ou un groupe de tuiles. Comprendre comment les listes circulent dans le graphe de nœuds est ce qui permet à une petite recette de générer tout un motif.

## Une opération, toute une liste

<p align="center"><a href="../images/fr/diagrams/lists-collect-trio.png"><img src="../images/fr/diagrams/lists-collect-trio.png" width="100%" alt="Trois formes câblées dans les entrées Élément, Élément 2 et Élément 3 d'un nœud Rassembler ; la sortie Liste de Rassembler alimente un nœud Élément à l'index (Index 1, renvoyant un Élément) et un nœud Longueur de liste (renvoyant un Nombre)"></a></p>

Quand une liste arrive dans un nœud, celui-ci s'applique à **chaque élément qu'elle contient**. Faites pivoter une liste de tuiles et chaque tuile pivote ; décalez une liste de régions et chaque région se décale. Vous ne bouclez ni ne répétez rien à la main — placer l'opération une fois suffit, parce que la liste la traverse.

L'indice visuel est le **fil épais** : dès qu'une connexion transporte plus d'un élément, elle est dessinée épaisse, pour que vous puissiez voir d'un coup d'œil où circule une liste. Voir [Comment fonctionne le graphe de nœuds](overview) pour les bases des sockets et des fils.

*Les trois nœuds de liste ensemble : **Rassembler** regroupe des flux séparés en une liste, puis **Élément à l'index** en ressort un élément et **Longueur de liste** les compte.*

## Nœuds sensibles aux listes

Une liste voyage sur un **fil épais**. De nombreuses entrées de nœud sont désormais **sensibles aux listes** : au lieu de prendre une seule valeur, elles s'appliquent sur une liste, s'exécutant une fois pour chaque élément.

<img src="../images/icons/node-series.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Série](node-series)** est la source d'une liste de nombres nue — une suite de nombres sur un seul fil. **[Calcul](node-math)** applique son opération sur une liste : une liste face à un scalaire **diffuse** — la valeur unique s'applique à chaque élément — tandis que deux listes **s'apparient index par index**, faisant correspondre l'élément 0 à l'élément 0, l'élément 1 à l'élément 1, et ainsi de suite, jusqu'à la longueur de la liste la plus courte.

Les entrées par élément des transformations et des formes sont elles aussi sensibles aux listes. La quantité de Rotation, d'Échelle et de Décalage ; la Rotation, l'Échelle et l'Index de Placer et de PlaceVariant ; le Rayon de **[Cercle : centre + rayon](node-circle-center-radius)** ; la Largeur de **[Rectangle : dirigé](node-rectangle-directed)** — chacun accepte désormais une **liste** aussi facilement qu'un simple nombre ou un champ. Alimentez un cercle avec une liste de rayons et vous obtenez un cercle par rayon ; alimentez une rotation avec une liste d'angles et chaque copie tourne de sa propre quantité.

Il vaut la peine de mettre en contraste une **liste** et un **champ**. Un champ — échantillonné depuis une image — se lit par **position** dans l'espace : déplacez un objet et il capte ce que le champ contient à cet endroit. Une liste se lit par **ordre des éléments** : le troisième élément reçoit la troisième valeur, où qu'il se trouve. Les deux permettent à une seule entrée de piloter de nombreuses sorties — l'une est pilotée par la position, l'autre par l'index.

Les affichages du panneau nomment ce que transporte un fil : une liste de nombres se lit `values · N`, une liste de points se lit `points · N` — le nombre `N` vous indique d'un coup d'œil combien d'éléments se trouvent sur le fil.

## Rassembler

**Rassembler** regroupe plusieurs entrées en une seule liste. Il commence avec un seul socket d'élément et en fait pousser un nouveau chaque fois que vous remplissez le dernier, pour que vous puissiez continuer à ajouter autant de flux que nécessaire. Rassembler garde les éléments de chaque entrée séparés — il ne les fusionne ni ne les soude ensemble — il les regroupe simplement en une liste à transporter en aval.

## Élément à l'index

**Élément à l'index** ressort un seul élément d'une liste. Donnez-lui la liste et un numéro d'index, et il renvoie exactement cet élément. Les index sont **basés sur 0** — le premier élément est 0 — ce qui correspond aux badges numérotés affichés à l'écran. Un index négatif compte depuis la fin, donc −1 est le dernier élément, et un index au-delà de la fin ne renvoie rien.

## Longueur de liste

**Longueur de liste** compte les éléments d'une liste et sort le nombre. Il compte de la même façon que tout le reste — chaque région, courbe, point ou demi-droite est un élément. Alimentez le nombre dans un nœud Aléatoire pour choisir parmi ce nombre de variantes, ou dans un réseau pour faire correspondre un nombre automatiquement.

Comme le nombre est une valeur en direct, il suit la liste : ajoutez ou retirez un élément en amont et tout ce qui est piloté par Longueur de liste s'ajuste tout seul.

> [!TIP]
> Associez Longueur de liste à un randomiseur pour disperser un ensemble de tuiles : le nombre indique au sélecteur combien d'options existent, donc ajouter une tuile à l'ensemble suffit pour l'inclure.

## Sélectionner et réordonner une liste

Une fois qu'une liste circule, une petite famille de nœuds vous permet de **choisir quels éléments garder** et **dans quel ordre ils se trouvent** — sans jamais déballer la liste à la main.

Gardez-en certains, laissez tomber les autres (chacun a une sortie **Rejetés** en direct, donc rien n'est perdu) :

- **[Garder un sur N](node-filter-by-index)** — réduire la liste par un pas fixe (un sur 2, un sur 3…).
- **[Garder la plage](node-keep-range)** — prendre un bloc contigu, de Début à Début + Nombre.
- **[Garder par motif](node-keep-by-pattern)** — sélectionner par un masque de texte (`110`, `FTF`) ou une liste d'index (`0,2,5`), alimentée depuis un nœud **[Texte](node-text)**.
- **[Garder par aire](node-filter-by-area)** — garder les régions dont l'aire se situe dans une plage.

Réordonner la liste entière :

- **[Inverser](node-reverse)** — la retourner de bout en bout.
- **[Décaler](node-shift)** — faire tourner l'ordre de manière cyclique, pour rephaser un motif.
- **[Trier](node-sort)** — ordonner selon une clé mesurée : Aire, X, Y, Rayon ou Angle.

Ces opérations se combinent : **Trier** par Aire, puis **Garder la plage** `Start 0, Count 3`, et vous avez gardé les trois plus grands éléments — pas de boucle, pas d'indexation manuelle.

## Un niveau d'imbrication : une liste de groupes

Parfois, un élément est lui-même composé de plusieurs parties — une tuile construite à partir de plusieurs régions. Locus prend en charge **un niveau d'imbrication** pour qu'une liste puisse contenir des tuiles multi-régions entières comme membres, plutôt que d'aplatir le tout en régions séparées.

Cela compte quand vos membres sont des formes composées. Avec l'imbrication, Longueur de liste compte les **tuiles** (pas leurs régions internes), Élément à l'index vous remet une tuile entière intacte, et une dispersion garde les régions de chaque tuile ensemble en les plaçant. Une collection plate à région unique se comporte exactement comme avant.

> [!CAUTION]
> **Vérifier avec la build**
> L'imbrication ne va actuellement qu'à un seul niveau de profondeur — une liste de groupes. Des arborescences plus profondes, ainsi que des chemins sur les points et les demi-droites, pourraient ne pas être présents dans votre version ; vérifiez ce que rapporte votre graphe de nœuds.
