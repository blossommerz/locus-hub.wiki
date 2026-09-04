<!-- breadcrumb -->
[Accueil](Home) › [Affichage](nodes-display) › Style

‹ Précédent : [Affichage](nodes-display) | Suivant : [Aperçu](node-preview) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-style.png" width="60" alt="Icône du nœud Style">&nbsp;&nbsp;&nbsp;Style (nœud)</h1>

*Appose Remplissage / Contour / Épaisseur du contour sur la géométrie ; cela voyage à travers les transformations et se matérialise avec la forme dans le modèle (Épaisseur du contour 0 = pas de contour).*

<p align="center"><a href="../images/fr/diagrams/node-style-effect.png"><img src="../images/fr/diagrams/node-style-effect.png" width="560" alt="Effet Style : un simple polygone blanc rempli devient une forme au remplissage doré et au contour terracotta, avec les entrées Remplissage, Contour et Épaisseur du contour indiquées sur le résultat stylisé."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-style.png"><img src="../images/fr/diagrams/node-style.png" width="334" alt="Diagramme du nœud Style"></a></p>

**Catégorie :** [Affichage](nodes-display) · **Menu Ajouter :** Affichage ▸ Style


## Entrées

- **Géométrie** (any) — la forme sur laquelle apposer le style.
- **Remplissage** (colour) — teinte l'intérieur de la région. Une couleur avec une opacité inférieure à 100 % (son Alpha dans le sélecteur du nœud [Couleur](node-color)) se rend translucide.
- **Contour** (colour) — colore le contour ou la courbe ouverte. Même comportement d'alpha que Remplissage : une couleur de contour translucide se rend translucide.
- **Épaisseur du contour** (number) — l'épaisseur du contour en mm ; 0 = pas de contour.
- **Tiret** (number) — la longueur du tiret en mm ; 0 laisse le trait continu.
- **Espace** (number) — la longueur de l'espace en mm entre les tirets.

## Sorties

- **Géométrie** (any) — la même géométrie avec le style attaché.
