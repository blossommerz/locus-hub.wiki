<!-- breadcrumb -->
[Accueil](Home) › [Données](nodes-data) › Souder les sommets

‹ Précédent : [Supprimer les doublons](node-dedupe) | Suivant : [Nettoyer](node-cleanup) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-weld-vertices.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-weld-vertices.png" width="60" alt="Icône du nœud Souder les sommets">&nbsp;&nbsp;&nbsp;Souder les sommets (nœud)</h1>

*Fusionne les sommets coïncidents à l'intérieur d'un contour et supprime les arêtes de longueur nulle qu'ils laissent.*

<p align="center"><a href="../images/fr/diagrams/node-weld-vertices-effect.png"><img src="../images/fr/diagrams/node-weld-vertices-effect.png" width="620" alt="Un coin où deux sommets coïncidents se trouvent à un cheveu l'un de l'autre, reliés par une arête de longueur nulle ; une flèche Souder pointe vers la droite vers le même coin devenu un unique sommet propre."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-weld-vertices.png"><img src="../images/fr/diagrams/node-weld-vertices.png" width="334" alt="Diagramme du nœud Souder les sommets"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Souder les sommets

## Entrées

- **Géométrie** (any) — la géométrie à nettoyer.
- **Tolérance** (number, modifiable — par défaut 0.02) — à quelle distance deux sommets doivent être l'un de l'autre, en millimètres, pour être fusionnés en un seul.

## Sorties

- **Géométrie** (any) — la même géométrie avec les sommets coïncidents de chaque contour fusionnés et les arêtes de longueur nulle entre eux supprimées.

## À quoi sert Souder les sommets

C'est le correctif ciblé pour un contour portant des **points en double empilés les uns sur les autres** — le défaut qui fait échouer [Congé](node-fillet), [Chanfrein](node-chamfer), ou un booléen à un coin. Il parcourt chaque contour, fusionne deux sommets plus proches l'un de l'autre que **Tolérance**, et supprime les arêtes de longueur nulle que la fusion laisse derrière elle.

C'est la passe de fusion des sommets à elle seule. Pour un nettoyage plus large — pointes, échardes, et contours sous une aire minimale également — utiliser plutôt [Nettoyer](node-cleanup), qui inclut celle-ci comme une de ses passes. Utiliser [Sommets](node-vertices) d'abord pour *voir* les doublons avant de les souder.

## Voir aussi

- [Nettoyer](node-cleanup) — le balayage complet des artefacts ; Souder les sommets en est seule la passe de fusion des sommets
- [Supprimer les doublons](node-dedupe) — retirer des *formes* entières en double, pas des sommets en double
- [Congé](node-fillet) — l'opération qui a le plus souvent besoin d'une soudure au préalable
- [Sommets](node-vertices) — inspecter un contour pour repérer les doublons à souder
