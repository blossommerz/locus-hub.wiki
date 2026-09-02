<!-- breadcrumb -->
[Accueil](Home) › [Combiner](nodes-combine) › Région

‹ Précédent : [Combiner](nodes-combine) | Suivant : [Union](node-union) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-region.png, ../images/fr/diagrams/node-region.png -->
<h1><img src="../images/icons/node-region.png" width="60" alt="Icône du nœud Région">&nbsp;&nbsp;&nbsp;Région (nœud)</h1>

*Ferme un ensemble de courbes en une région remplie — le jumeau nœud de l'outil Région du modèle.*

<p align="center"><a href="../images/fr/diagrams/node-region-effect.png"><img src="../images/fr/diagrams/node-region-effect.png" width="500" alt="Le nœud Région ferme un ensemble de courbes qui se rejoignent bout à bout en une région remplie, arcs inclus (les arcs restent des arcs). Les courbes qui ne se ferment pas — représentées comme un toit ouvert avec un espace à une extrémité — sont rejetées : ne pas se fermer signifie ne pas être une région."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-region.png"><img src="../images/fr/diagrams/node-region.png" width="334" alt="Diagramme du nœud Région"></a></p>

**Catégorie :** [Combiner](nodes-combine) · **Menu Ajouter :** Combiner ▸ Région

Région prend des **courbes** isolées construites dans le graphe de nœuds — segments et arcs — et ferme celles qui se rejoignent bout à bout en une **région** remplie, pour qu'elles puissent alimenter les nœuds booléens. Les courbes doivent se joindre bout à bout ; les tracés ouverts qui ne se ferment pas sont rejetés, et **les arcs restent des arcs** (pas d'échantillonnage). C'est la forme nœud de l'outil [Région](regions-booleans) du modèle.

## Entrées

- **Géométrie** (any) — les courbes à fermer.

## Sorties

- **Région** (region) — la ou les régions remplies.

## Voir aussi

- **Dans la vue de modélisation :** [Région](combine-region) — construit la même région directement sur le canevas.
- [Union](node-union) · [Intersection](node-intersect) · [Différence](node-difference) — alimenter ceux-ci avec ce nœud.
- [Régions et booléens](regions-booleans) · [Nœuds Combiner](nodes-combine)
