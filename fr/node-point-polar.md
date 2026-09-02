<!-- breadcrumb -->
[Accueil](Home) › [Primitives](nodes-primitives) › Point : polaire

‹ Précédent : [Point](node-point) | Suivant : [Segment](node-segment) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-point-polar.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-point-polar.png" width="60" alt="Icône du nœud Point : polaire">&nbsp;&nbsp;&nbsp;Point : polaire (nœud)</h1>

*Un point à partir d'un rayon et d'un angle, autour d'un centre — la façon nette de placer sur un anneau ou une spirale.*

<p align="center"><a href="../images/fr/diagrams/node-point-polar.png"><img src="../images/fr/diagrams/node-point-polar.png" width="334" alt="Diagramme du nœud Point : polaire"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Point : polaire


## Entrées

- **Rayon** (number) — distance depuis le centre, en **mm** (par défaut 50). Sensible aux listes.
- **Angle** (number) — en **degrés**, même convention que l'Angle° de Rotation (par défaut 0). Sensible aux listes.
- **Centre** (point) — le point depuis lequel tout est mesuré (par défaut l'origine).

## Sorties

- **Point** (point) — le point résultant. Quand Rayon et/ou Angle sont des **listes**, c'est une **liste de points**, appariée index par index — donc une liste de rayons et une liste d'angles placent tout un anneau ou une spirale d'un coup.

## Comment le point est placé

**Point : polaire** construit son point à partir du centre vers l'extérieur :

`P = Centre + (Rayon·cos(Angle°), Rayon·sin(Angle°))`

Comme Rayon et Angle sont sensibles aux listes, alimenter une [Série](node-series) (via [Calcul](node-math)) pour disposer de nombreux points le long d'une courbe en un seul nœud — le cœur de la recette [Phyllotaxie](phyllotaxis).

À comparer avec [Point](node-point), qui prend un X/Y littéral — privilégier Point : polaire chaque fois que le placement se décrit naturellement par « à quelle distance, à quel angle ».

## Voir aussi

- [Série](node-series) — la séquence d'index pour piloter Rayon et Angle
- [Point](node-point) — la version X/Y
- [Rotation](node-rotate) — même convention de degrés
- [Phyllotaxie](phyllotaxis) — la recette phare
