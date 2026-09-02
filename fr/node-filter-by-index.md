<!-- breadcrumb -->
[Home](Home) › [Données](nodes-data) › Garder un sur N

‹ Précédent : [Garder par aire](node-filter-by-area) | Suivant : [Garder la plage](node-keep-range) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-filter-by-index.png" width="60" alt="Icône du nœud Garder un sur N">&nbsp;&nbsp;&nbsp;Garder un sur N (nœud)</h1>
<!-- Renamed "Filter by Index" → "Keep Every Nth" (v0.1.33x). Page slug/filename kept as node-filter-by-index to preserve inbound links; type id is still filterByIndex. Icon (Vera, 2026-08-25) reuses the filterByIndex glyph. -->

*Garde un élément sur N et rejette le reste — Chaque définit le pas, Décalage la phase. Les deux sorties sont actives.*

<p align="center"><a href="../images/fr/diagrams/node-filter-by-index-effect.png"><img src="../images/fr/diagrams/node-filter-by-index-effect.png" width="460" alt="Une liste de huit éléments indexés de 0 à 7. Avec Chaque 2 et Décalage 0, la sortie Gardés contient les éléments 0, 2, 4, 6 (montrés en accent) et la sortie Rejetés contient les éléments 1, 3, 5, 7 (montrés en fantôme) — les deux sorties partitionnent la liste par position, et aucune n'est perdue."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-filter-by-index-grid-effect.png"><img src="../images/fr/diagrams/node-filter-by-index-grid-effect.png" width="520" alt="Deux grilles 6 par 6 de 36 éléments côte à côte, indexées de 0 à 35 dans l'ordre de lecture. Avec Chaque 4, la grille de gauche met en évidence les éléments Gardés (0, 4, 8, 12, …, 32) en accent ; la grille de droite met en évidence leur complément exact, les éléments Rejetés, en neutre. Les cellules en fantôme dans chaque grille montrent ce que cette sortie rejette."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-filter-by-index.png"><img src="../images/fr/diagrams/node-filter-by-index.png" width="334" alt="Diagramme du nœud Garder un sur N"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Garder un sur N


Achemine chaque élément vers **Gardés** ou **Rejetés** selon sa position dans la liste. **Chaque** définit le pas — Chaque 2 garde un élément sur deux, Chaque 3 garde un sur trois. **Décalage** déplace la phase, si bien que le motif peut commencer sur un élément différent ; il boucle, donc un Décalage négatif reste dans la plage. Comme **Rejetés** est aussi une sortie active, on peut styliser différemment les éléments rejetés au lieu de les perdre.

Chaque et Décalage sont modifiables directement sur la face du nœud — double-cliquer et saisir, aucune connexion nécessaire.

## Entrées

- **Géométrie** (any) — la liste d'éléments à filtrer par position.
- **Chaque** (number, modifiable — par défaut 2)
- **Décalage** (number, modifiable — par défaut 0)

## Sorties

- **Gardés** (any) — les éléments à chaque N-ième position
- **Rejetés** (any) — les éléments entre les deux
