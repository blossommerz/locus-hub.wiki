<!-- breadcrumb -->
[Accueil](Home) › Lire la notation de symétrie

‹ Précédent : [Réseau hexagonal](hexagonal-lattice) | Suivant : [Le système de pavage aléatoire](random-tiler) ›

# Motifs et symétrie

<!-- /breadcrumb -->

# Lire la notation de symétrie

Chacun des [17 groupes de papier peint](wallpaper-groups) porte un code court — `p1`, `cmm`, `p4m`, `p6m` — et ces codes ne sont pas arbitraires. C'est la **notation internationale (Hermann–Mauguin)**, l'abréviation standard qu'utilisent les cristallographes pour les groupes de symétrie bidimensionnels, et ce sont les mêmes étiquettes que Locus place sur ses clusters prédéfinis et sur la moitié « notation » du diagramme de chaque groupe. Une fois qu'on sait lire le code, le nom seul indique quels miroirs, glissements et rotations un motif possède.

## Ce qu'encode le symbole

Un symbole de groupe de papier peint se lit de gauche à droite comme une courte recette :

1. **Lettre de réseau — `p` ou `c`.** `p` est une cellule *primitive* : le parallélogramme répétitif ne porte des points de réseau qu'à ses coins. `c` est une cellule *centrée* : un point de réseau supplémentaire se trouve au milieu, utilisé quand un motif rhombique est plus simple à décrire sur un rectangle. Seuls deux des dix-sept sont centrés — `cm` et `cmm`.
2. **Ordre de rotation — `1`, `2`, `3`, `4` ou `6`.** L'ordre le plus élevé de symétrie rotationnelle dans le motif. `1` signifie aucun (translations seulement) ; `2` est un demi-tour, `4` un quart de tour, et ainsi de suite. La *restriction cristallographique* est la raison pour laquelle les ordres 5 et 7 n'apparaissent jamais — aucune rotation de ce type ne peut paver le plan périodiquement.
3. **Symboles de direction — `m`, `g` ou `1`.** Chaque position restante décrit ce qui se passe le long d'une direction particulière du réseau : `m` un axe de **miroir** (réflexion), `g` un axe de **glissement** (réflexion-et-décalage), `1` rien du tout dans cette direction.

Le symbole nomme donc, dans l'ordre, le type de cellule, la rotation la plus forte, puis les réflexions et glissements direction par direction.

## Lire un symbole, position par position

- **`p4m`** — cellule primitive, rotation d'ordre 4, lignes de miroir. La forme complète `p4mm` précise que les miroirs courent dans *deux* directions distinctes : à travers les centres d'ordre 4 et en diagonale entre eux.
- **`pmg`** — primitive, ordre 2, avec un **m**iroir dans une direction et un **g**lissement dans la direction perpendiculaire. Forme complète `p2mg`.
- **`pgg`** — primitive, ordre 2, des **g**lissements dans les deux sens et aucun miroir du tout. Forme complète `p2gg`.
- **`p3m1` contre `p31m`** — les deux sont primitifs avec une rotation d'ordre 3 et des miroirs, mais la *position* du `m` et du `1` enregistre où ces miroirs se trouvent par rapport au réseau. Dans `p3m1`, chaque centre d'ordre 3 se trouve **sur** une ligne de miroir ; dans `p31m`, les miroirs courent le long des arêtes de la cellule et certains centres d'ordre 3 se trouvent **hors** d'elles. Mêmes ingrédients, arrangement différent — et la notation est la seule partie du nom qui les distingue.

Cette dernière paire est précisément pourquoi les *positions* de direction comptent : `m1` et `1m` ne sont pas le même groupe.

## Forme courte contre forme complète

Les codes sur la page des groupes de papier peint sont la forme **courte** — les noms de tous les jours. Chacun a aussi une forme **complète** qui écrit explicitement chaque position :

| Court | Complet | Court | Complet |
|---|---|---|---|
| `p1` | `p1` | `cmm` | `c2mm` |
| `p2` | `p211` | `p4` | `p4` |
| `pm` | `p1m1` | `p4m` | `p4mm` |
| `pg` | `p1g1` | `p4g` | `p4gm` |
| `cm` | `c1m1` | `p3` | `p3` |
| `pmm` | `p2mm` | `p3m1` | `p3m1` |
| `pmg` | `p2mg` | `p31m` | `p31m` |
| `pgg` | `p2gg` | `p6` | `p6` |
| | | `p6m` | `p6mm` |

La forme courte élimine simplement les `1` et les `m` qu'on peut déduire, tant qu'aucune ambiguïté ne subsiste — `p1m1` se réduit à `pm`, `p2mm` à `pmm`. `p3m1` et `p31m` gardent leurs `1` précisément parce que c'est ce qui les distingue.

## Le tableau maître

La référence définitive en une page est le **tableau 2** de l'article de 1978 de Doris Schattschneider, *The Plane Symmetry Groups: Their Recognition and Notation*. Il dessine les 17 cellules de réseau avec leurs éléments de symétrie et donne la notation internationale courte et complète pour chacune — la source que suivent les diagrammes de notation de Locus.

<a href="https://raw.githubusercontent.com/wiki/blossommerz/locus-hub/files/schattschneider-1978-plane-symmetry-groups.pdf"><img src="../images/symmetry-notation/schattschneider-chart2-p442.png" width="100%" alt="Tableau 2 de Schattschneider — les 17 groupes de symétrie plane, chacun dessiné comme une cellule de réseau avec ses axes de miroir (doubles lignes), ses axes de glissement (pointillés), ses centres de rotation (losange ordre 2, triangle ordre 3, carré ordre 4, hexagone ordre 6), et la notation internationale en forme courte avec la forme complète entre parenthèses"></a>

*Tableau 2 de Schattschneider (1978), p. 442. **Cliquer sur le tableau pour télécharger l'article complet (PDF).** Reproduit à titre de référence.*

Pour lire le tableau : les doubles lignes sont des axes de miroir (réflexion), les lignes pointillées sont des axes de glissement, et les petites formes ouvertes marquent les centres de rotation — losange = ordre 2, triangle = ordre 3, carré = ordre 4, hexagone = ordre 6. Le contour pointillé sur `cm` et `cmm` marque la « cellule centrée ». Ce sont les mêmes conventions que Locus dessine dans la sortie **Guides** de chaque groupe.

## Pourquoi cet article

Avant Schattschneider, la notation internationale (Hermann–Mauguin) vivait surtout dans la littérature de cristallographie, où elle avait grandi pour décrire des cristaux tridimensionnels et était malaisée à appliquer aux motifs plats et bidimensionnels. Son article a fait deux choses qui en ont fait une référence standard — il apparaît encore dans les bibliographies du domaine, de *The American Mathematical Monthly* à MathWorld :

- Il a **placé côte à côte les symboles internationaux complets et courts pour les 17 groupes** dans un seul tableau clair, réconciliant les notations concurrentes alors en usage et fixant les noms qu'ont utilisés depuis mathématiciens, théoriciens du pavage et designers — les codes mêmes de la page des groupes de papier peint.
- Elle a donné une **procédure de reconnaissance pratique** : une façon étape par étape d'identifier auquel des 17 groupes appartient un motif périodique donné, en demandant quelle est sa rotation la plus élevée, s'il a des réflexions, et s'il a des glissements. L'approche par table de décision reproduite dans d'innombrables textes ultérieurs (et sur Wikipédia aujourd'hui) en descend.

Cette combinaison — une notation qu'on peut *lire* et une méthode qu'on peut *suivre* — est pourquoi cet article compte quand on analyse la symétrie de papier peint : il transforme « lequel des dix-sept est-ce ? » d'un jugement d'expert en quelque chose que n'importe qui peut déterminer et nommer sans ambiguïté.

> **Citation.** Doris Schattschneider, « The Plane Symmetry Groups: Their Recognition and Notation », *The American Mathematical Monthly* **85**, n° 6 (juin–juillet 1978) : 439–450.

## Comment cela se rapporte à ce que vous voyez dans Locus

La sortie **Guides** de chaque groupe — la vue de notation sur la page [groupes de papier peint](wallpaper-groups) — dessine exactement ces éléments : lignes de miroir en doubles lignes, lignes de glissement en pointillés, et centres de rotation comme les glyphes hexagone / carré / triangle / losange. Le code, le tableau et les repères à l'écran décrivent tous les trois la même symétrie.

## Voir aussi

- [Les 17 groupes de papier peint](wallpaper-groups) — chaque groupe comme cluster prédéfini, avec son pavage, son nœud de cluster et son diagramme de notation.
