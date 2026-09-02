<!-- breadcrumb -->
[Home](Home) › [Données](nodes-data) › Décomposer la demi-droite

‹ Précédent : [Décomposer la ligne](node-explode-line) | Suivant : [Décomposer l'arc](node-explode-arc) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1>Décomposer la demi-droite (nœud)</h1>
<!-- icon pending: ../images/icons/node-explode-ray.png — Blossom to design + upload -->

*L'origine d'une demi-droite et un point le long de celle-ci (Origine, Par).*

<p align="center"><a href="../images/fr/diagrams/node-explode-ray-effect.png"><img src="../images/fr/diagrams/node-explode-ray-effect.png" width="460" alt="Une demi-droite avec ses points Origine et Par extraits comme points accent."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-explode-ray.png"><img src="../images/fr/diagrams/node-explode-ray.png" width="334" alt="Diagramme du nœud Décomposer la demi-droite"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Décomposer la demi-droite


Une demi-droite se souvient du véritable deuxième point par lequel elle a été tracée, donc Décomposer la demi-droite renvoie ce point réel — pas un pas synthétique d'une unité le long de la direction de la demi-droite.

> [!NOTE]
> Le connecteur d'entrée est typé `any` (générique gris), pas spécifique à la demi-droite — voir [Décomposer le segment](node-explode-segment) pour comprendre pourquoi toute la famille Décomposer fonctionne ainsi.

## Entrées

- **Demi-droite** (any) — la demi-droite à décomposer.

## Sorties

- **Origine** (point) — le point de départ de la demi-droite.
- **Par** (point) — un point le long de la direction de la demi-droite.
