<!-- breadcrumb -->
[Home](Home) › [Données](nodes-data) › Décomposer le rectangle / polygone

‹ Précédent : [Décomposer le cercle](node-explode-circle) | Suivant : [Sommets](node-vertices) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1>Décomposer le rectangle / polygone (nœud)</h1>
<!-- icon pending: ../images/icons/node-explode-polygon.png — Blossom to design + upload -->

*Les points de coin et les segments d'arête d'une forme fermée.*

<p align="center"><a href="../images/fr/diagrams/node-explode-polygon-effect.png"><img src="../images/fr/diagrams/node-explode-polygon-effect.png" width="460" alt="Un rectangle décomposé en ses points de coin et ses segments d'arête, tous deux en accent."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-explode-polygon.png"><img src="../images/fr/diagrams/node-explode-polygon.png" width="334" alt="Diagramme du nœud Décomposer le rectangle / polygone"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Décomposer le rectangle / polygone


Décompose un rectangle, un carré ou toute autre forme fermée à arêtes droites en ses parties : chaque coin comme point, et chaque arête comme son propre segment.

> [!NOTE]
> Le connecteur d'entrée est typé `any` (générique gris), pas spécifique à la forme — voir [Décomposer le segment](node-explode-segment) pour comprendre pourquoi toute la famille Décomposer fonctionne ainsi.

## Entrées

- **Forme** (any) — la forme fermée à décomposer.

## Sorties

- **Coins** (point) — les points de coin de la forme.
- **Arêtes** (curve) — chaque côté comme son propre segment.
