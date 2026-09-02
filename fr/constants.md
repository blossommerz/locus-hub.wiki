<!-- breadcrumb -->
[Home](Home) › Constantes et conversions d'unités

‹ Précédent : [Listes et collections](lists-collections) | Suivant : [Vue d'ensemble](node-library) ›

# La fenêtre de Nœuds

<!-- /breadcrumb -->

# Constantes et conversions d'unités

*Des valeurs nommées que vous pouvez déposer directement dans le graphe de nœuds — constantes mathématiques et conversions millimètre ↔ unité de travail — juste en tapant leur nom.*

Dans la palette de nœuds, tapez le **nom** d'une constante et appuyez sur Entrée : Locus dépose un nœud [Nombre](node-number) contenant cette valeur, nommé d'après la constante. Les noms sont trouvés par **correspondance approximative**, donc quelques lettres suffisent (`gold` → `goldenAngle`, `mmto` → la famille mm-vers-unité). Voir [Ajouter et connecter des nœuds](adding-nodes) pour la palette de saisie rapide.

## Constantes mathématiques

| Nom | Valeur | Notes |
|---|---|---|
| `pi` | 3,14159… | π |
| `tau` | 6,28319… | 2π — un tour complet ; `tau / N` divise le cercle en N |
| `e` | 2,71828… | le nombre d'Euler |
| `phi` | 1,61803… | le nombre d'or |
| `sqrt 2` | 1,41421… | |
| `sqrt 3` | 1,73205… | |
| `sqrt 5` | 2,23607… | |
| `silver` | 2,41421… | le nombre d'argent, 1 + √2 |
| `goldenAngle` | 137,50776° | en **degrés**, comme l'Angle° de Rotation |

## Constantes de conversion d'unités

Comme [les nombres des nœuds sont toujours en millimètres](preferences#the-node-graph-is-always-millimeters), ces constantes convertissent vers et depuis votre **unité de travail**. Multipliez une valeur par l'une d'elles pour la faire passer d'une unité à l'autre.

| Nom | Valeur | Usage |
|---|---|---|
| `intomm` | 25,4 | pouces → mm |
| `mmtoin` | 0,03937… | mm → pouces |
| `fttomm` / `mmtoft` | 304,8 / 0,00328… | pieds ↔ mm |
| `mtomm` / `mmtom` | 1000 / 0,001 | mètres ↔ mm |
| `sqintosqmm` / `sqmmtosqin` | 645,16 / 0,00155… | pouces carrés ↔ mm² |

Les mêmes quatre (longueur dans les deux sens, aire dans les deux sens) existent pour chaque unité non métrique, et toute nouvelle unité ajoutée à l'application obtient automatiquement son jeu de constantes.

---

## Exemples

### `goldenAngle` — une dispersion phyllotaxique

<p align="center"><a href="../images/fr/diagrams/const-golden-angle.png"><img src="../images/fr/diagrams/const-golden-angle.png" width="100%" alt="Une dispersion phyllotaxique en tournesol — des points placés à des tours successifs de 137,5°, le rayon croissant avec la racine carrée de l'index"></a></p>

Placez chaque élément `goldenAngle` plus loin en rotation que le précédent, et les tours ne s'alignent jamais — la répartition régulière et non répétitive qui remplit un tournesol. **Montage de nœuds :** [Série](node-series) → [Calcul](node-math) × `goldenAngle` (les angles) et Calcul `^ 0,5` × espacement (les rayons) → [Point : polaire](node-point-polar) → [Placer](node-place). Visite guidée complète sur la page [Phyllotaxie](phyllotaxis).

### `tau` — symétrie d'ordre N pair

<p align="center"><a href="../images/fr/diagrams/const-tau.png"><img src="../images/fr/diagrams/const-tau.png" width="60%" alt="Une flèche tournée par tau divisé par 6 en une rosace nette d'ordre six"></a></p>

Un tour complet vaut `tau`, donc `tau / N` divise le cercle en exactement N — pas besoin de taper 60 en espérant. **Montage de nœuds :** [Nombre](node-number) `tau` → [Calcul](node-math) (÷ 6) → [Rotation](node-rotate) (Angle° à partir du résultat, Répéter 6, Centre à l'origine) → une rosace nette d'ordre six.

### `mmtoin` — travailler en pouces

<p align="center"><a href="../images/fr/diagrams/const-unit-convert.png"><img src="../images/fr/diagrams/const-unit-convert.png" width="80%" alt="Une valeur de 25,4 mm multipliée par mmtoin donne 1,00 po"></a></p>

Le graphe de nœuds est toujours en millimètres ; multipliez une valeur par `mmtoin` pour la lire ou l'exporter en pouces (`intomm` va dans l'autre sens, `sqmmtosqin` pour les aires). **Montage de nœuds :** la valeur → [Calcul](node-math) (× `mmtoin`).

## Voir aussi

- [Ajouter et connecter des nœuds](adding-nodes) — la palette de saisie rapide · [Calcul](node-math) · [Phyllotaxie](phyllotaxis)
