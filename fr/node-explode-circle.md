<!-- breadcrumb -->
[Home](Home) › [Données](nodes-data) › Décomposer le cercle

‹ Précédent : [Décomposer l'arc](node-explode-arc) | Suivant : [Décomposer le rectangle / polygone](node-explode-polygon) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1>Décomposer le cercle (nœud)</h1>
<!-- icon pending: ../images/icons/node-explode-circle.png — Blossom to design + upload -->

*Le centre et le rayon d'un cercle.*

<p align="center"><a href="../images/fr/diagrams/node-explode-circle-effect.png"><img src="../images/fr/diagrams/node-explode-circle-effect.png" width="380" alt="Un cercle avec son Centre extrait comme point accent et un rayon en pointillé."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-explode-circle.png"><img src="../images/fr/diagrams/node-explode-circle.png" width="334" alt="Diagramme du nœud Décomposer le cercle"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Décomposer le cercle

> [!NOTE]
> Le connecteur d'entrée est typé `any` (générique gris), pas spécifique au cercle — voir [Décomposer le segment](node-explode-segment) pour comprendre pourquoi toute la famille Décomposer fonctionne ainsi.


## Entrées

- **Cercle** (any) — le cercle à décomposer.

## Sorties

- **Centre** (point) — le point central du cercle.
- **Rayon** (number) — le rayon du cercle, en **mm**.
