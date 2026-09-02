<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › Décalage

‹ Précédent : [Symétrie](node-mirror) | Suivant : [Congé](node-fillet) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-offset.png" width="60" alt="Icône du nœud Décalage">&nbsp;&nbsp;&nbsp;Décalage (nœud)</h1>

*Décale la géométrie d'une distance signée ; coin 0 Vif/1 Arrondi/2 Chanfrein/3 Aucun.*

<p align="center"><a href="../images/fr/diagrams/node-offset-effect.png"><img src="../images/fr/diagrams/node-offset-effect.png" width="470" alt="Effet Décalage : un pentagone et son contour décalé vers l'extérieur, avec la Distance entre eux marquée au centre de l'arête du bas."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-offset.png"><img src="../images/fr/diagrams/node-offset.png" width="334" alt="Diagramme du nœud Décalage"></a></p>

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ Décalage


## Entrées

- **Géométrie** (any) — la ou les formes à agrandir ou réduire.
- **Distance** (any) — la distance de décalage signée en **mm** (un nombre, un champ de valeurs, ou une **liste** — une par élément).
- **Coin** (pulldown) — comment les coins extérieurs se remplissent : **Vif** (onglet), **Arrondi**, **Chanfrein**, ou **Aucun**. Choisir dans le menu déroulant quand non câblé, ou câbler un entier 0–3.

## Sorties

- **Géométrie** (any) — la géométrie décalée.

## L'entrée Distance — nombre ou champ

- **Un nombre** — une seule distance de décalage pour toute la géométrie.
- **Un champ de valeurs** — chaque élément est décalé selon la valeur du champ à son propre centroïde, donc différents endroits de l'espace reçoivent des décalages différents (piloté par image).

## Voir aussi

- [Échantillon d'image](node-image-sample) · [Mappeur de courbe](node-graph-mapper) — sources de champ de valeurs pour l'entrée **Distance**.
- [Nœuds sensibles aux champs](field-nodes) — quelles entrées peuvent lire un champ · [Le pipeline de demi-teintes](pipeline)
