<!-- breadcrumb -->
[Accueil](Home) › [Construire](nodes-construct) › Bissectrice

‹ Précédent : [Médiatrice](node-perpendicular-bisector) | Suivant : [Tangente](node-tangent) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-angle-bisector.png" width="60" alt="icône du nœud Bissectrice">&nbsp;&nbsp;&nbsp;Bissectrice (nœud)</h1>

*Coupe un angle en deux : sommet + deux branches (points, ou segments/demi-droites/lignes).*

<p align="center"><a href="../images/fr/diagrams/node-angle-bisector-effect.png"><img src="../images/fr/diagrams/node-angle-bisector-effect.png" width="620" alt="Deux vues. À gauche, Ligne (par défaut) : un sommet avec deux branches et la bissectrice en couleur d'accent dessinée comme une ligne complète passant dans les deux sens par le sommet ; des marques d'angle égal montrent que les deux moitiés sont égales. À droite, Demi-droite seule : le même angle, mais la bissectrice est une demi-droite ancrée au sommet et allant seulement vers l'avant."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-angle-bisector.png"><img src="../images/fr/diagrams/node-angle-bisector.png" width="334" alt="Diagramme du nœud Bissectrice"></a></p>

Deux lignes sans sommet coupent en deux leur croisement. L'interrupteur « Demi-droite seule » sort une demi-droite depuis le sommet au lieu d'une ligne complète.

**Catégorie :** [Construire](nodes-construct) · **Menu Ajouter :** Construire ▸ Bissectrice


## Entrées

- **Sommet** (point) — le point d'angle où se trouve la bissectrice (ignoré dans la forme à deux lignes).
- **Branche 1** (tout type) — la première branche, sous forme de point ou de ligne/demi-droite/segment.
- **Branche 2** (tout type) — la seconde branche, sous forme de point ou de ligne/demi-droite/segment.
- **Demi-droite seule** (activé/désactivé) — sortir une demi-droite vers l'avant depuis le sommet au lieu d'une ligne complète.

## Sorties

- **Ligne** (courbe) — la ligne bissectrice (ou demi-droite, si Demi-droite seule est activé).

## Deux façons de donner les branches

**Branche 1** et **Branche 2** sont typées *tout type*, et le nœud a deux formes selon ce qu'elles sont :

- **Deux points + un Sommet** — la bissectrice se trouve au Sommet, coupant en deux l'angle entre les directions Sommet→Branche 1 et Sommet→Branche 2. (Les listes de points s'apparient index par index.)
- **Deux lignes / demi-droites / segments, sans Sommet** — la bissectrice passe par le croisement des deux lignes ; l'entrée Sommet est ignorée. (Des lignes parallèles ont pour bissectrice la ligne à mi-chemin entre elles.)
- **Mixte** — une branche ligne et une branche point, avec un Sommet — chaque branche apporte une direction partant du Sommet, et la bissectrice se trouve au Sommet.

Activez **Demi-droite seule** pour émettre une demi-droite depuis l'ancrage au lieu d'une ligne complète.

## Voir aussi

- **Dans la vue de modélisation :** [Bissectrice](construct-angle-bisector) — construire la même bissectrice directement sur le canevas.
