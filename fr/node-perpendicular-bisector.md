<!-- breadcrumb -->
[Accueil](Home) › [Construire](nodes-construct) › Médiatrice

‹ Précédent : [Parallèle](node-parallel) | Suivant : [Bissectrice](node-angle-bisector) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-perpendicular-bisector.png" width="60" alt="Icône du nœud Médiatrice">&nbsp;&nbsp;&nbsp;Médiatrice (nœud)</h1>

*La ligne perpendiculaire au segment AB passant par son milieu.*

<p align="center"><a href="../images/fr/diagrams/node-perpendicular-bisector-effect.png"><img src="../images/fr/diagrams/node-perpendicular-bisector-effect.png" width="440" alt="Points A et B reliés par le segment AB ; le nœud trace la ligne passant par le milieu de AB à 90 degrés de celui-ci, avec des marques de longueur égale sur les deux moitiés et une marque d'angle droit au milieu."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-perpendicular-bisector.png"><img src="../images/fr/diagrams/node-perpendicular-bisector.png" width="334" alt="Diagramme du nœud Médiatrice"></a></p>

**Catégorie :** [Construire](nodes-construct) · **Menu Ajouter :** Construire ▸ Médiatrice

Il y a deux façons de lui fournir le segment à couper en deux, et on utilise **l'une ou l'autre** : câbler un **Segment** déjà prêt, ou donner ses deux extrémités comme **Point A** et **Point B**. Si un segment est câblé, il prend la priorité et les deux entrées de point sont ignorées ; sans rien sur Segment, le nœud se rabat sur A et B.

## Entrées

- **Segment** (curve) — un segment (ou toute géométrie contenant des segments droits) dont les extrémités définissent le segment à couper en deux. Construite ainsi, la médiatrice suit ces extrémités lorsqu'elles bougent. Chaque segment droit câblé donne sa propre médiatrice.
- **Point A** (point) / **Point B** (point) — le repli, utilisé seulement quand aucun segment n'est câblé : la médiatrice croise le milieu de A→B à angle droit. Les listes de points s'apparient index par index, une ligne par paire.

## Sorties

- **Ligne** (curve) — la ligne médiatrice.

## Voir aussi

- **Dans la vue de modélisation :** [Médiatrice](construct-perpendicular-bisector) — construit la même médiatrice directement sur le canevas.
