<!-- breadcrumb -->
[Accueil](Home) › [Données](nodes-data) › Sommets

‹ Précédent : [Décomposer le rectangle / polygone](node-explode-polygon) | Suivant : [Points de contrôle](node-control-points) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-vertices.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-vertices.png" width="60" alt="Icône du nœud Sommets">&nbsp;&nbsp;&nbsp;Sommets (nœud)</h1>

*Les points de coin d'une région ou d'une courbe, en tant que points.*

<p align="center"><a href="../images/fr/diagrams/node-vertices-effect.png"><img src="../images/fr/diagrams/node-vertices-effect.png" width="520" alt="Un pentagone avec un point marqué à chacun de ses cinq coins ; une légende note que chaque coin devient un point."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-vertices.png"><img src="../images/fr/diagrams/node-vertices.png" width="334" alt="Diagramme du nœud Sommets"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Sommets

## Entrées

- **Géométrie** (any) — la région ou la courbe dont vous voulez les coins.

## Sorties

- **Points** (point) — un point à chaque coin de contour (sommet), sous forme de liste.

## À quoi sert Sommets

Sommets extrait les points de coin de tout ce que vous lui donnez. C'est avant tout un outil d'**inspection** : le connecter à un [Aperçu](node-preview) avec Nombres activé permet de relire une construction — compter ses coins, ou repérer des **sommets coïncidents/en double** empilés l'un sur l'autre, le genre de défaut qui fait mal se comporter [Congé](node-fillet) ou un booléen. (Quand vous les trouvez, [Souder les sommets](node-weld-vertices) est le correctif.)

Le colorer différemment de [Points de contrôle](node-control-points) permet de distinguer les coins d'une forme de ses poignées de courbe.

## Voir aussi

- [Points de contrôle](node-control-points) — les poignées Bézier, le compagnon des coins
- [Souder les sommets](node-weld-vertices) — fusionner les sommets en double que Sommets aide à trouver
- [Aperçu](node-preview) — activer Nombres pour inspecter les points
