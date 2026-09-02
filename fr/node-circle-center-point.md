<!-- breadcrumb -->
[Accueil](Home) › [Primitives](nodes-primitives) › Cercle : centre + point

‹ Précédent : [Demi-droite](node-ray) | Suivant : [Cercle : centre + rayon](node-circle-center-radius) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-circle-center-point.png" width="60" alt="Icône du nœud Cercle : centre + point">&nbsp;&nbsp;&nbsp;Cercle : centre + point (nœud)</h1>

*Un cercle à chaque centre, passant par un second point dessus — le rayon est la distance qui les sépare.*

<p align="center"><a href="../images/fr/diagrams/node-circle-center-point-effect.png"><img src="../images/fr/diagrams/node-circle-center-point-effect.png" width="340" alt="Un cercle produit à partir d'un Centre et d'un Point dessus ; en accent, avec un rayon en pointillé."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-circle-center-point.png"><img src="../images/fr/diagrams/node-circle-center-point.png" width="334" alt="Diagramme du nœud Cercle : centre + point"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Cercle : centre + point

Lui donner un centre et un point situé sur le cercle, et il trace le cercle qui passe par ce point — le rayon suit donc les deux points quand ils bougent, sans nombre nécessaire. Connecter des listes de centres et de points sur cercle et il les apparie index par index, un cercle par paire. Pour un rayon défini par un nombre, un arc, ou un champ de valeurs à la place, utiliser [Cercle : centre + rayon](node-circle-center-radius).

## Entrées

- **Centre** (point) — le centre du cercle.
- **Sur cercle** (point) — un point par lequel passe le cercle ; sa distance au centre est le rayon.

## Sorties

- **Géométrie** (region) — un cercle par paire centre/point.

## Voir aussi

- **Dans la vue de modélisation :** [Cercle](draw-circle) — dessine le même cercle directement sur le canevas.
