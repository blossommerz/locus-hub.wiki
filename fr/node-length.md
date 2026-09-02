<!-- breadcrumb -->
[Accueil](Home) › [Données](nodes-data) › Longueur

‹ Précédent : [Distance](node-distance) | Suivant : [Angle](node-angle) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-length.png" width="60" alt="Icône du nœud Longueur">&nbsp;&nbsp;&nbsp;Longueur (nœud)</h1>

*La longueur totale des courbes d'entrée : un segment, un arc, ou le périmètre d'un contour entier (morceaux de ligne + arc additionnés).*

<p align="center"><a href="../images/fr/diagrams/node-length-effect.png"><img src="../images/fr/diagrams/node-length-effect.png" width="440" alt="Un contour ondulé avec sa longueur totale affichée en valeur d'accent, 41,2 mm."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-length.png"><img src="../images/fr/diagrams/node-length.png" width="334" alt="Diagramme du nœud Longueur"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Longueur


## Entrées

- **Géométrie** (any) — la géométrie de courbes à mesurer.

## Sorties

- **Longueur** (number) — la longueur totale des courbes d'entrée (segments + arcs additionnés), en **mm**.

## Ce que mesure Longueur

**Longueur** additionne la longueur de chaque morceau de courbe de la géométrie, donc elle s'adapte à ce qu'on lui fournit :

- **Un segment** — la distance en ligne droite entre ses extrémités.
- **Un arc** — sa véritable longueur d'arc (rayon × angle balayé).
- **Un contour entier** — le périmètre additionné de tous ses morceaux de ligne et d'arc (l'arête de fermeture incluse sur un contour fermé).

Les points isolés ne contribuent en rien.
