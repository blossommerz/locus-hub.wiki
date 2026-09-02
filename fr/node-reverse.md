<!-- breadcrumb -->
[Accueil](Home) › [Données](nodes-data) › Inverser

‹ Précédent : [Longueur de liste](node-list-length) | Suivant : [Décaler](node-shift) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-reverse.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-reverse.png" width="60" alt="Icône du nœud Inverser">&nbsp;&nbsp;&nbsp;Inverser (nœud)</h1>

*Inverse l'ordre des éléments d'une liste.*

<p align="center"><a href="../images/fr/diagrams/node-reverse.png"><img src="../images/fr/diagrams/node-reverse.png" width="334" alt="Diagramme du nœud Inverser"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Inverser

## Entrées

- **Géométrie** (any) — la liste à inverser.

## Sorties

- **Géométrie** (any) — les mêmes éléments, du dernier au premier.

## À quoi sert Inverser

Retourne une liste bout pour bout. Pratique juste avant une correspondance pilotée par index quand on veut que la séquence tourne dans l'autre sens, ou aux côtés de [Décaler](node-shift) et [Trier](node-sort) pour disposer un ensemble d'éléments dans le bon ordre pour [Placer](node-place) ou une apposition de variante — les trois nœuds d'ordre de liste se combinent proprement.

## Voir aussi

- [Décaler](node-shift) — fait tourner l'ordre au lieu de l'inverser
- [Trier](node-sort) — réordonne selon une clé mesurée
- [Listes et collections](lists-collections) — comment une liste voyage sur un seul câble
