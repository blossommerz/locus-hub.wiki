<!-- breadcrumb -->
[Accueil](Home) › [Données](nodes-data) › Rayon

‹ Précédent : [Angle](node-angle) | Suivant : [Aire](node-area) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-radius.png" width="60" alt="Icône du nœud Rayon">&nbsp;&nbsp;&nbsp;Rayon (nœud)</h1>

*Le rayon d'un cercle ou d'un arc (exact), ou la longueur d'un segment, extrait en tant que nombre.*

<p align="center"><a href="../images/fr/diagrams/node-radius-effect.png"><img src="../images/fr/diagrams/node-radius-effect.png" width="340" alt="Un cercle avec un rayon en accent et son rayon affiché comme 14,0 mm."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-radius.png"><img src="../images/fr/diagrams/node-radius.png" width="334" alt="Diagramme du nœud Rayon"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Rayon


## Entrées

- **Géométrie** (any) — le cercle, l'arc, le segment, ou les points à mesurer.

## Sorties

- **Rayon** (number) — le rayon (ou la longueur du segment) en tant que nombre, en **mm**.

## Ce que lit Rayon

**Rayon** extrait une longueur de la géométrie qu'on lui fournit, en suivant la même règle que l'entrée Rayon d'un Cercle :

- **Un cercle ou un arc** — son rayon exact.
- **Un segment, ou deux points** — la distance entre les extrémités.
- **Trois points ou plus** — leur distance moyenne au centroïde.
