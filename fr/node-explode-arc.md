<!-- breadcrumb -->
[Home](Home) › [Données](nodes-data) › Décomposer l'arc

‹ Précédent : [Décomposer la demi-droite](node-explode-ray) | Suivant : [Décomposer le cercle](node-explode-circle) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1>Décomposer l'arc (nœud)</h1>
<!-- icon pending: ../images/icons/node-explode-arc.png — Blossom to design + upload -->

*Le centre, les extrémités et le rayon d'un arc.*

<p align="center"><a href="../images/fr/diagrams/node-explode-arc-effect.png"><img src="../images/fr/diagrams/node-explode-arc-effect.png" width="440" alt="Un arc avec son Centre, son Début et sa Fin extraits comme points accent et un rayon en pointillé."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-explode-arc.png"><img src="../images/fr/diagrams/node-explode-arc.png" width="334" alt="Diagramme du nœud Décomposer l'arc"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Décomposer l'arc

> [!NOTE]
> Le connecteur d'entrée est typé `any` (générique gris), pas spécifique à l'arc — voir [Décomposer le segment](node-explode-segment) pour comprendre pourquoi toute la famille Décomposer fonctionne ainsi.


## Entrées

- **Arc** (any) — l'arc à décomposer en ses parties.

## Sorties

- **Centre** (point) — le point central de l'arc.
- **Début** (point) — le point où l'arc commence.
- **Fin** (point) — le point où l'arc finit.
- **Rayon** (number) — le rayon de l'arc, en **mm**.
