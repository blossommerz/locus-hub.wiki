<!-- breadcrumb -->
[Accueil](Home) › [Primitives](nodes-primitives) › Segment

‹ Précédent : [Point : polaire](node-point-polar) | Suivant : [Ligne](node-line) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-segment.png" width="60" alt="Icône du nœud Segment">&nbsp;&nbsp;&nbsp;Segment (nœud)</h1>

*Une arête finie entre deux points — connectez une liste de points à un point unique pour obtenir une liste de segments.*

<p align="center"><a href="../images/fr/diagrams/node-segment-effect.png"><img src="../images/fr/diagrams/node-segment-effect.png" width="460" alt="Un point unique partagé avec une liste de trois points ; un segment va du point partagé à chaque point de la liste — un éventail de trois segments."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-segment.png"><img src="../images/fr/diagrams/node-segment.png" width="334" alt="Diagramme du nœud Segment"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Segment


## Entrées

- **Début** (point) — le point où chaque segment commence.
- **Fin** (point) — le point où chaque segment se termine.

Les listes de points s'apparient index par index. Connectez une *liste* de points d'un côté et un *point unique* de l'autre, et ce point unique est partagé avec tous les points de la liste — un segment par élément de liste.

## Sorties

- **Segment** (curve) — l'arête droite finie entre les deux points — un seul segment, ou une liste de segments quand une liste est connectée.

## Voir aussi

- **Dans la vue de modélisation :** [Segment](draw-segment) — tracer le même segment directement sur le canevas.
