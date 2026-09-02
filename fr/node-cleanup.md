<!-- breadcrumb -->
[Home](Home) › [Données](nodes-data) › Nettoyer

‹ Précédent : [Souder les sommets](node-weld-vertices) | Suivant : [Sélectionner les arêtes extérieures](node-select-outer-edges) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-cleanup.png" width="60" alt="Icône du nœud Nettoyer">&nbsp;&nbsp;&nbsp;Nettoyer (nœud)</h1>

*Supprimer les artefacts en aiguille/écharde : souder les sommets coïncidents, supprimer les pointes (les moustaches qu'une découpe booléenne presque tangente laisse) et rejeter les contours sous une aire minimale.*

<p align="center"><a href="../images/fr/diagrams/node-cleanup-effect.png"><img src="../images/fr/diagrams/node-cleanup-effect.png" width="520" alt="Un polygone désordonné avec une fine pointe en moustache, nettoyé en un polygone accent bien net."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-cleanup.png"><img src="../images/fr/diagrams/node-cleanup.png" width="334" alt="Diagramme du nœud Nettoyer"></a></p>

Chaque passe s'active/se désactive.

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Nettoyer


## Entrées

- **Géométrie** (any) — la géométrie à nettoyer.
- **Tolérance** (number) — la taille de soudure/moustache ; à quelle proximité on considère que c'est coïncident.
- **Souder les points** (on/off) — fusionne les sommets coïncidents.
- **Supprimer les pointes** (on/off) — rétracte les moustaches en aiguille et les pointes de dépassement.
- **Pointe** (number) — la plus grande pointe de dépassement à rétracter.
- **Aire min** (on/off) — rejette les contours sous une aire minimale.
- **Aire** (number) — la plus petite aire de contour à garder, en **mm²**.
- **Émousser les pointes** (on/off) — aplatit les véritables cuspides aiguës.
- **Émoussage** (number) — de combien chaque pointe de cuspide est retaillée.

## Sorties

- **Géométrie** (any) — la géométrie nettoyée.

## Voir aussi

- **Dans la fenêtre de modélisation :** [Nettoyer](edit-cleanup) — exécuter le même nettoyage depuis le menu Édition.
