<!-- breadcrumb -->
[Accueil](Home) › [Données](nodes-data) › Aire

‹ Précédent : [Rayon](node-radius) | Suivant : [Série](node-series) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- diagrams DONE 2026-08-20: node-area-effect.png (build_node_effects.mjs 'area') + node-area.png card (build_batch.py; spec added to diagram_specs.json). Still pending: ../images/icons/node-area.png (icon — Blossom to draw). -->
<h1><img src="../images/icons/node-area.png" width="60" alt="Icône du nœud Aire">&nbsp;&nbsp;&nbsp;Aire (nœud)</h1>

*L'aire totale enfermée des régions d'entrée — les trous se soustraient, les arcs sont exacts. Le jumeau aire de [Longueur](node-length).*

<p align="center"><a href="../images/fr/diagrams/node-area-effect.png"><img src="../images/fr/diagrams/node-area-effect.png" width="440" alt="Une région avec une découpe, son aire enfermée lue en valeur accent, en millimètres carrés."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-area.png"><img src="../images/fr/diagrams/node-area.png" width="334" alt="Diagramme du nœud Aire"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Aire


## Entrées

- **Géométrie** (any) — la géométrie de région à mesurer.

## Sorties

- **Aire** (number) — l'aire totale enfermée des régions d'entrée, en **millimètres carrés (mm²)**. (La géométrie des nœuds est toujours en millimètres, donc une aire sort en mm².)

## Ce que mesure Aire

**Aire** additionne l'aire enfermée de chaque contour **fermé** de la géométrie, avec un traitement exact des courbes :

- **Les trous se soustraient.** Une région avec des découpes indique son aire de matériau réelle — les boucles internes s'enroulent dans le sens opposé et sont retirées du total.
- **Les arcs sont exacts.** Les régions à bords d'arc utilisent l'aire d'arc réelle, pas une approximation polygonale.
- **Les contours ouverts et les points isolés ne contribuent rien** — seules les régions fermées ont une aire.
