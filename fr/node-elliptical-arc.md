<!-- breadcrumb -->
[Home](Home) › [Primitives](nodes-primitives) › Arc elliptique

‹ Précédent : [Ellipse](node-ellipse) | Suivant : [Rectangle : aligné XY](node-rectangle-xy-aligned) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-elliptical-arc.png" width="60" alt="Icône du nœud Arc elliptique">&nbsp;&nbsp;&nbsp;Arc elliptique (nœud)</h1>

*Un arc qui court le long d'une ellipse.*

<p align="center"><a href="../images/fr/diagrams/node-elliptical-arc-effect.png"><img src="../images/fr/diagrams/node-elliptical-arc-effect.png" width="420" alt="Un arc d'ellipse, tracé en accent."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-elliptical-arc.png"><img src="../images/fr/diagrams/node-elliptical-arc.png" width="334" alt="Diagramme du nœud Arc elliptique"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Arc elliptique

Le centre, le point du grand axe et le point du petit axe définissent une ellipse sous-jacente exactement comme dans [Ellipse](node-ellipse) ; les points **Début** et **Fin** marquent ensuite où l'arc commence et finit le long de cette ellipse. Le résultat est une **courbe** ouverte, pas une région fermée. Il apparie les cinq listes de points index par index, un arc par ensemble.

## Entrées

- **Centre** (point) — le centre de l'ellipse sous-jacente.
- **Grand axe** (point) — un point sur le grand axe (grand rayon + inclinaison).
- **Petit axe** (point) — un point sur le petit axe (petit rayon).
- **Début** (point) — où l'arc commence le long de l'ellipse.
- **Fin** (point) — où l'arc finit.

## Sorties

- **Arc** (curve) — un arc elliptique ouvert par ensemble de points.

## Voir aussi

- **Dans la fenêtre de modélisation :** [Arc elliptique](draw-elliptical-arc) — tracer le même arc elliptique directement sur le canevas.
