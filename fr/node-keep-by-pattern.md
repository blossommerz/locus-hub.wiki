<!-- breadcrumb -->
[Home](Home) › [Données](nodes-data) › Garder par motif

‹ Précédent : [Garder la plage](node-keep-range) | Suivant : [Calcul](node-math) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-keep-by-pattern.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-keep-by-pattern.png" width="60" alt="Icône du nœud Garder par motif">&nbsp;&nbsp;&nbsp;Garder par motif (nœud)</h1>

*Garde des éléments par un masque de texte ou une liste d'index ; le reste va dans Rejetés.*

<p align="center"><a href="../images/fr/diagrams/node-keep-by-pattern.png"><img src="../images/fr/diagrams/node-keep-by-pattern.png" width="334" alt="Diagramme du nœud Garder par motif"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Garder par motif

## Entrées

- **Géométrie** (any) — la liste à filtrer.
- **Motif** (any) — un **masque de texte** (connecter un nœud [Texte](node-text)). Soit un masque répétitif **0/1 ou T/F** où 1/T = garder (p. ex. `100` garde un élément sur trois), soit une **liste d'index séparés par des virgules** à garder (p. ex. `0,2,5` ; un index négatif compte depuis la fin).

## Sorties

- **Gardés** (any) — les éléments que le motif sélectionne.
- **Rejetés** (any) — le reste, actif pour pouvoir les styliser ou les réutiliser.

## À quoi sert Garder par motif

Le plus expressif de la famille des « garder » — on énonce exactement quels éléments garder sous forme de **texte**. Un masque court se **répète** sur toute la liste : `110` garde deux, rejette un, garde deux, rejette un, et ainsi de suite. Ou nommer des positions exactes avec une liste d'index comme `0,2,5`. Alimenter le masque depuis un nœud [Texte](node-text) connecté à **Motif**.

S'en servir quand la sélection n'est ni un simple pas ([Garder un sur N](node-filter-by-index)) ni un bloc solide ([Garder la plage](node-keep-range)) — quand on veut un ensemble arbitraire, répétitif, ou choisi à la main.

## Voir aussi

- [Texte](node-text) — contient la chaîne de masque à connecter dans Motif
- [Garder un sur N](node-filter-by-index) — un pas fixe au lieu d'un masque
- [Garder la plage](node-keep-range) — un bloc contigu au lieu d'un masque
- [Listes et collections](lists-collections) — comment une liste voyage sur un seul fil
