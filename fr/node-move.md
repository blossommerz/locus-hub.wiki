<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › Déplacer

‹ Précédent : [Transformer](nodes-transform) | Suivant : [Translation XY](node-translate-xy) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-move.png" width="60" alt="Icône du nœud Déplacer">&nbsp;&nbsp;&nbsp;Déplacer (nœud)</h1>

*Copie la géométrie par pas le long d'un vecteur de→vers (n copies) ; le jumeau géométrie-vecteur de Translation XY.*

<p align="center"><a href="../images/fr/diagrams/node-move-effect.png"><img src="../images/fr/diagrams/node-move-effect.png" width="520" alt="Effet Déplacer : une forme en L déplacée par pas le long d'un vecteur De-vers-Vers en copies répétées, l'original en encre neutre et les copies déplacées en accent."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-move.png"><img src="../images/fr/diagrams/node-move.png" width="334" alt="Diagramme du nœud Déplacer"></a></p>

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ Déplacer


## Entrées

- **Géométrie** (any) — la forme à décliner en copies.
- **De** (point) — le début du vecteur de pas.
- **Vers** (point) — la fin du vecteur de pas ; le pas est Vers − De.
- **Nombre** (number) — combien de copies faire ; la copie k est décalée de k × le pas.
- **Conserver l'original** (on/off) — garde aussi l'original à côté des copies.

## Sorties

- **Géométrie** (any) — les copies en liste, chacune dans son propre groupe.

## Voir aussi

- **Dans la vue de modélisation :** [Déplacer](transform-move) — applique le même déplacement directement sur le canevas.
