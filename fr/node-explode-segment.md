<!-- breadcrumb -->
[Home](Home) › [Données](nodes-data) › Décomposer le segment

‹ Précédent : [Données](nodes-data) | Suivant : [Décomposer la ligne](node-explode-line) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1>Décomposer le segment (nœud)</h1>
<!-- icon pending: ../images/icons/node-explode-segment.png — Blossom to design + upload -->

*Les deux extrémités d'un segment (Début, Fin).*

<p align="center"><a href="../images/fr/diagrams/node-explode-segment-effect.png"><img src="../images/fr/diagrams/node-explode-segment-effect.png" width="460" alt="Un segment neutre avec ses deux extrémités extraites comme points accent, Début et Fin."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-explode-segment.png"><img src="../images/fr/diagrams/node-explode-segment.png" width="334" alt="Diagramme du nœud Décomposer le segment"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Décomposer le segment

> [!NOTE]
> **L'entrée est générique.** Son connecteur est typé `any` (gris), pas segment/courbe (vert). Chaque nœud Décomposer accepte une géométrie `any` et en extrait les parties que son nom implique — une conséquence du fait que les connecteurs de sortie d'un nœud sont fixés à sa définition. On peut donc alimenter une géométrie mixte et ne récupérer que les extrémités des segments. *(La question de savoir si Décomposer le segment devrait plutôt rejeter une entrée non-segment est à l'étude — [#162](https://github.com/blossommerz/locus-hub/issues/162).)*

## Entrées

- **Segment** (any) — le segment à décomposer.

## Sorties

- **Début** (point) — la première extrémité du segment.
- **Fin** (point) — l'autre extrémité du segment.
