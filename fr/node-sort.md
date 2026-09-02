<!-- breadcrumb -->
[Accueil](Home) › [Données](nodes-data) › Trier

‹ Précédent : [Décaler](node-shift) | Suivant : [Supprimer les doublons](node-dedupe) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-sort.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-sort.png" width="60" alt="Icône du nœud Trier">&nbsp;&nbsp;&nbsp;Trier (nœud)</h1>

*Ordonne les éléments selon une clé géométrique.*

<p align="center"><a href="../images/fr/diagrams/node-sort.png"><img src="../images/fr/diagrams/node-sort.png" width="334" alt="Diagramme du nœud Trier"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Trier

## Entrées

- **Géométrie** (any) — la liste à trier.
- **Selon** (number, modifiable — par défaut 0) — la clé de tri : **0** Aire · **1** X · **2** Y · **3** Rayon (distance depuis l'origine) · **4** Angle (autour de l'origine).
- **Décroissant** (boolean) — inverse l'ordre pour que le plus grand / dernier selon la clé vienne en premier.

## Sorties

- **Géométrie** (any) — les mêmes éléments, réordonnés selon la clé.

## À quoi sert Trier

Réordonne une liste selon une **propriété mesurée** plutôt que par position : aire, position (X ou Y), distance depuis l'origine, ou angle autour d'elle. Taper le numéro de la clé dans **Selon** ; basculer **Décroissant** pour inverser le sens.

Trier **par Angle** est le moyen rapide de mettre un ensemble dispersé de points ou de tuiles dans un ordre propre en tour de rond avant de les connecter dans un [Polygone](node-polygon) ou un [Placer](node-place) — la différence entre un anneau net et un enchevêtrement. Trier **par Aire** permet à un [Garder la plage](node-keep-range) en aval de saisir, disons, les trois plus grandes faces.

## Voir aussi

- [Inverser](node-reverse) · [Décaler](node-shift) — les autres nœuds d'ordre de liste
- [Aire](node-area) — la mesure derrière la clé Aire
- [Garder la plage](node-keep-range) — prendre les N premiers après le tri
- [Listes et collections](lists-collections) — comment une liste voyage sur un seul câble
