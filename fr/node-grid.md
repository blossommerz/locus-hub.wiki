<!-- breadcrumb -->
[Home](Home) › [Primitives](nodes-primitives) › Grille rectangulaire

‹ Précédent : [Polygone](node-polygon) | Suivant : [Grille triangulaire](node-triangular-grid) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-grid.png" width="60" alt="Icône du nœud Grille rectangulaire">&nbsp;&nbsp;&nbsp;Grille rectangulaire (nœud)</h1>

*Un réseau rectangulaire paramétrique de points.*

<p align="center"><a href="../images/fr/diagrams/node-grid-effect.png"><img src="../images/fr/diagrams/node-grid-effect.png" width="500" alt="Le nœud Grille rectangulaire produit un réseau de points Nombre X par Nombre Y, espacés par Espacement X horizontalement et Espacement Y verticalement. La sortie Segments trace les lignes de rangée et de colonne à travers le réseau."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-grid.png"><img src="../images/fr/diagrams/node-grid.png" width="360" alt="Diagramme du nœud Grille rectangulaire"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Grille rectangulaire

Quatre nombres — deux comptes et deux espacements — définissent un réseau rectangulaire. Chacun est un **port** d'entrée : il affiche une valeur modifiable quand rien n'est connecté, ou peut être piloté par un [Curseur](node-slider) pour que la grille se redimensionne en direct. Il a **deux sorties** : **Points**, le réseau nu (l'alimenter dans un [Cercle : centre + rayon](node-circle-center-radius) comme centres, dans les coins d'un rectangle, ou vers Réaliser), et **Segments**, le même réseau tracé avec ses lignes de rangée et de colonne.

## Entrées

- **Nombre X** (number) — combien de colonnes.
- **Nombre Y** (number) — combien de rangées.
- **Espacement X** (number) — l'écart horizontal entre les points, en **mm**.
- **Espacement Y** (number) — l'écart vertical entre les points, en **mm**.

## Sorties

- **Points** (point) — le réseau nu de points.
- **Segments** (curve) — les lignes de rangée et de colonne à travers le réseau.
