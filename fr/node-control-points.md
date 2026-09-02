<!-- breadcrumb -->
[Home](Home) › [Données](nodes-data) › Points de contrôle

‹ Précédent : [Sommets](node-vertices) | Suivant : [Séparer par type](node-separate-by-type) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-control-points.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-control-points.png" width="60" alt="Icône du nœud Points de contrôle">&nbsp;&nbsp;&nbsp;Points de contrôle (nœud)</h1>

*Les points de contrôle Bézier de toute arête cubique, sous forme de points.*

<p align="center"><a href="../images/fr/diagrams/node-control-points-effect.png"><img src="../images/fr/diagrams/node-control-points-effect.png" width="560" alt="Une courbe de Bézier cubique entre deux points d'ancrage évidés ; chaque ancre a une ligne de poignée en pointillé vers un point de contrôle plein hors de la courbe."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-control-points.png"><img src="../images/fr/diagrams/node-control-points.png" width="334" alt="Diagramme du nœud Points de contrôle"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Points de contrôle

## Entrées

- **Géométrie** (any) — la géométrie dont on veut les poignées de courbe.

## Sorties

- **Points** (point) — un point à chacune des deux poignées de contrôle de chaque arête cubique, sous forme de liste. **Vide** pour les arêtes de ligne et d'arc, qui n'ont pas de poignées.

## À quoi sert Points de contrôle

Là où [Sommets](node-vertices) donne les *coins* d'une forme, Points de contrôle donne ses *poignées de courbe* — les points de contrôle Bézier hors courbe qui façonnent chaque arête cubique. Les arêtes droites et d'arc ne portent aucune poignée, donc il ne renvoie rien pour une géométrie purement ligne/arc (une sortie [Séparer](node-split) propre, par exemple).

Le colorer différemment de Sommets et prévisualiser les deux ensemble pour lire une courbe : les coins sur le tracé, les poignées qui en sortent.

## Voir aussi

- [Sommets](node-vertices) — les points d'angle, le complément des poignées
- [Aperçu](node-preview) — afficher les deux ensembles de points pour lire la forme d'une courbe
