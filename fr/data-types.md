<!-- breadcrumb -->
[Home](Home) › Référence des types de données

‹ Précédent : [Référence des menus](menus) | Suivant : [Glossaire](glossary) ›

# Référence

<!-- /breadcrumb -->

# Référence des types de données

*Les types de données qui circulent entre les nœuds dans le graphe de nœuds, et ce que chacun transporte.*

Chaque connexion dans la fenêtre de Nœuds transporte un **type** de donnée spécifique. Les connecteurs sont colorés et formés selon le type, pour que vous puissiez voir d'un coup d'œil ce qu'un nœud attend et ce qu'il produit — et si deux connecteurs peuvent être câblés ensemble.

## Les types

<p align="center"><a href="../images/fr/diagrams/data-types-legend.png"><img src="../images/fr/diagrams/data-types-legend.png" width="72%" alt="Les dix types de données, chacun avec son glyphe de connecteur et sa couleur : nombre (anneau ouvert raisin), point (cercle plein bleu), courbe (triangle vert), région (carré orange), booléen (triangle rectangle rose), couleur (hexagone jaune), image (carré contour cyan), texte (pentagone gris ardoise), déclencheur (losange creux violet), quelconque (point plein neutre, même taille que point)"></a></p>

*Chaque type a sa propre couleur et forme de connecteur — le même appariement partout où apparaissent connecteurs, câbles et légendes.*

| Type | Ressemble à | Ce qu'il transporte |
|---|---|---|
| **nombre** | anneau ouvert raisin | Un nombre unique — un compte, un espacement, un rayon, un angle |
| **point** | cercle plein bleu | Un ou plusieurs points dans l'espace |
| **courbe** | triangle vert | Lignes et arcs — tracés ouverts |
| **région** | carré orange | Une zone remplie et enclose |
| **booléen** | triangle rectangle rose | Une valeur activé/désactivé (vrai ou faux) |
| **couleur** | hexagone jaune | Une couleur, utilisée pour les remplissages et les contours |
| **image** | carré contour cyan | Une image matricielle, échantillonnée dans un champ |
| **texte** | pentagone gris ardoise | Du texte, comme un masque ou une étiquette |
| **déclencheur** | losange creux violet | Une impulsion à usage unique (exécution) — appuyer sur un [Bouton](node-button), ou en câbler un, pour lancer un nœud manuel |
| **quelconque** | prend le type en direct | Un connecteur flexible qui adopte ce qui y circule |

## À propos des connecteurs `quelconque`

Un connecteur **quelconque** ne s'engage pas sur un seul type. Quand vous câblez quelque chose dedans, il adopte la couleur et la forme de la valeur qui y circule réellement — donc un connecteur quelconque portant une région s'affiche vert, et un qui porte des points s'affiche bleu.

C'est pourquoi les connecteurs de certains nœuds semblent « changer de couleur » quand vous les connectez : ils reflètent le type en direct qui les traverse, ils ne changent pas ce qu'ils sont. Un connecteur quelconque accepte toujours n'importe quoi, quel que soit ce qui y circule actuellement.

> [!TIP]
> Un **câble épais** signifie que la connexion transporte une *liste* de plusieurs éléments plutôt qu'un seul — par exemple tout un tableau de régions au lieu d'une seule. C'est un indice visuel rapide qu'un nœud se déploie en plusieurs pièces.

> [!NOTE]
> Les points, courbes et régions sont tous des formes de géométrie — les points sont des positions, les courbes sont des tracés ouverts, et les régions sont des zones encloses que vous pouvez remplir. Nombre, booléen, texte et couleur décrivent ou stylisent cette géométrie plutôt que d'être des formes elles-mêmes.

## Faire correspondre les connecteurs en câblant

<p align="center"><a href="../images/fr/diagrams/data-types-matrix.png"><img src="../images/fr/diagrams/data-types-matrix.png" width="86%" alt="Une grille de compatibilité dix par dix : types de sortie sur la gauche, types d'entrée en haut. Une coche marque une connexion valide — la diagonale (même type vers même type) plus toute la ligne et la colonne quelconque, mises en évidence comme universellement compatibles ; toute autre cellule est bloquée"></a></p>

Vous pouvez connecter une sortie à une entrée dès que leurs types sont compatibles. En pratique cela signifie :

- Même type vers même type se connecte toujours — une sortie région dans une entrée région, un nombre dans un nombre.
- Un connecteur **quelconque** accepte n'importe quel type, c'est donc le point de connexion le plus flexible.
- Une sortie concrète (disons, une courbe) ne s'insérera pas dans un connecteur qui attend un autre type concret (disons, une couleur).

Si un câble ne veut pas s'attacher, vérifiez que les formes et couleurs des deux connecteurs sont compatibles — l'indice visuel vous dit que les types ne s'alignent pas.

*Sorties (lignes) contre entrées (colonnes) : une coche signifie qu'elles se connectent. Même type se connecte toujours, et **quelconque** — la dernière ligne et colonne — relie tout.*

> [!TIP]
> Quand vous n'êtes pas sûr de ce que transporte un connecteur, survolez-le pour lire son nom et observer sa couleur. Un connecteur quelconque déjà câblé vous montre le type en direct qui le traverse, ce qui est souvent la façon la plus rapide de comprendre un graphe de nœuds que vous n'avez pas construit.
