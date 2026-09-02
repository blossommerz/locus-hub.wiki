<!-- breadcrumb -->
[Home](Home) › [Données](nodes-data) › Garder la plage

‹ Précédent : [Garder un sur N](node-filter-by-index) | Suivant : [Garder par motif](node-keep-by-pattern) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-keep-range.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-keep-range.png" width="60" alt="Icône du nœud Garder la plage">&nbsp;&nbsp;&nbsp;Garder la plage (nœud)</h1>

*Garde une suite contiguë d'éléments par position ; le reste va dans Rejetés.*

<p align="center"><a href="../images/fr/diagrams/node-keep-range.png"><img src="../images/fr/diagrams/node-keep-range.png" width="334" alt="Diagramme du nœud Garder la plage"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Garder la plage

## Entrées

- **Géométrie** (any) — la liste à découper.
- **Début** (number, modifiable — par défaut 0) — le premier index à garder (base 0 ; **négatif compte depuis la fin**).
- **Nombre** (number, modifiable — par défaut 0) — combien d'éléments garder à partir de Début. **0 ou moins garde jusqu'à la fin** de la liste.

## Sorties

- **Gardés** (any) — la suite contiguë de Début jusqu'à Début + Nombre.
- **Rejetés** (any) — tous les éléments hors de cette suite, actif pour pouvoir les styliser ou les réutiliser.

## À quoi sert Garder la plage

Garder la plage prend une **tranche** d'une liste par position — les éléments de Début à Début + Nombre. Début peut compter depuis la fin (−1 est le dernier élément), et un **Nombre de 0 (ou moins) signifie « jusqu'à la fin »**, donc `Début 3, Nombre 0` garde tout à partir de l'élément 3. Les deux sorties restent actives, donc les éléments rejetés ne sont pas perdus — les styliser différemment ou les acheminer ailleurs.

C'est le membre « suite contiguë » de la famille des « garder » : [Garder un sur N](node-filter-by-index) allège par un pas, [Garder par motif](node-keep-by-pattern) sélectionne par un masque, et Garder la plage prend un bloc solide.

## Voir aussi

- [Garder un sur N](node-filter-by-index) — garder un élément sur N au lieu d'un bloc
- [Garder par motif](node-keep-by-pattern) — garder des éléments par un masque de texte ou une liste d'index
- [Élément à l'index](node-item-at-index) — extraire un seul élément au lieu d'une suite
- [Listes et collections](lists-collections) — comment une liste voyage sur un seul fil
