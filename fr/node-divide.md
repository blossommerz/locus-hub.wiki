<!-- breadcrumb -->
[Home](Home) › [Construire](nodes-construct) › Diviser

‹ Précédent : [Milieu](node-midpoint) | Suivant : [Point sur courbe](node-point-on-curve) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-divide.png" width="60" alt="Icône du nœud Diviser">&nbsp;&nbsp;&nbsp;Diviser (nœud)</h1>

*Les n−1 points qui divisent chaque intervalle A→B en n parties égales (Parties est modifiable ; apparie les listes index par index). Fonctionne aussi sur un arc ou un cercle connecté à Segment.*

<p align="center"><a href="../images/fr/diagrams/node-divide-effect.png"><img src="../images/fr/diagrams/node-divide-effect.png" width="100%" alt="Effet de Diviser : un segment de Point A à Point B divisé en cinq parties égales par quatre points également espacés."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-divide.png"><img src="../images/fr/diagrams/node-divide.png" width="334" alt="Diagramme du nœud Diviser"></a></p>

**Catégorie :** [Construire](nodes-construct) · **Menu Ajouter :** Construire ▸ Diviser


## Entrées

- **Segment** (curve) — un segment, un arc ou un cercle dont l'intervalle est divisé ; connecter celui-ci *ou* les deux points ci-dessous. Un segment/arc/cercle connecté prend le pas sur Point A / Point B, et chaque segment droit, arc et cercle connecté est divisé. Un arc ouvert dépose ses n−1 points intérieurs, comme un intervalle droit ; un cercle complet n'a pas d'extrémités, donc il obtient les n points, également espacés à partir de son angle de départ dans le sens antihoraire.
- **Point A** (point) / **Point B** (point) — les extrémités de l'intervalle, utilisées quand aucun segment n'est connecté. Les listes de points s'apparient index par index ; un point isolé d'un côté est partagé avec tous les points de l'autre.
- **Parties** (any) — en combien de parties égales diviser chaque intervalle (modifiable, par défaut 4 → 3 points intérieurs). Accepte un nombre ou un champ de valeurs.

## Sorties

- **Points** (point) — une **liste** de points, pas un seul : les n−1 points de division intérieurs pour chaque intervalle, aplatis en une seule liste (tous les intervalles dans l'ordre). Diviser un segment en 5 parties donne une liste de 4 points. Pour extraire un point précis — la première division, ou le milieu — connecter ceci à un nœud [Élément à l'index](node-item-at-index) et régler son **Index** (base 0 : 0 est le point le plus proche de A, en comptant vers B). Tout ce qui accepte une liste de points en aval (Placer, Polygone via [Rassembler](node-collect), etc.) peut prendre la liste entière d'un coup.

## Voir aussi

- **Dans la fenêtre de modélisation :** [Diviser](construct-divide) — construire les mêmes points de division directement sur le canevas.
