<!-- breadcrumb -->
[Accueil](Home) › [Primitives](nodes-primitives) › Ligne

‹ Précédent : [Segment](node-segment) | Suivant : [Demi-droite](node-ray) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-line.png" width="60" alt="Icône du nœud Ligne">&nbsp;&nbsp;&nbsp;Ligne (nœud)</h1>

*La ligne infinie passant par deux points (une longue ligne, pas un segment fini) — connectez une liste de points à un point unique pour obtenir une liste de lignes.*

<p align="center"><a href="../images/fr/diagrams/node-line-effect.png"><img src="../images/fr/diagrams/node-line-effect.png" width="480" alt="Un point unique partagé avec une liste de trois points ; une ligne infinie passe par le point partagé et chaque point de la liste — un faisceau de trois lignes."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-line.png"><img src="../images/fr/diagrams/node-line.png" width="334" alt="Diagramme du nœud Ligne"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Ligne


## Entrées

- **Point 1** (point) — le premier point par lequel chaque ligne passe.
- **Point 2** (point) — le second point par lequel chaque ligne passe.

Les listes de points s'apparient index par index. Connectez une *liste* de points d'un côté et un *point unique* de l'autre, et ce point unique est partagé avec tous les points de la liste — une ligne par élément de liste. Des listes inégales qui sont toutes deux plus longues qu'une s'apparient jusqu'à la longueur de la liste la plus courte.

## Sorties

- **Ligne** (curve) — la ligne infinie passant par chaque paire de points — une seule ligne, ou une liste de lignes quand une liste est connectée.

## Voir aussi

- **Dans la vue de modélisation :** [Ligne](draw-line) — trace la même ligne directement sur le canevas.
