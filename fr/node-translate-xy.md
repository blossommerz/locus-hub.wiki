<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › Translation XY

‹ Précédent : [Déplacer](node-move) | Suivant : [Rotation](node-rotate) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-translate-xy.png" width="60" alt="Icône du nœud Translation XY">&nbsp;&nbsp;&nbsp;Translation XY (nœud)</h1>

*Copie la géométrie par pas selon un décalage X/Y saisi (n copies), chacune un groupe distinct ; le jumeau numérique de Déplacer.*

<p align="center"><a href="../images/fr/diagrams/node-translate-xy-effect.png"><img src="../images/fr/diagrams/node-translate-xy-effect.png" width="520" alt="Effet Translation XY : une forme en L déplacée par pas selon un décalage numérique X puis Y en copies répétées, le décalage montré comme une cote d'angle droit depuis le coin inférieur droit."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-translate-xy.png"><img src="../images/fr/diagrams/node-translate-xy.png" width="334" alt="Diagramme du nœud Translation XY"></a></p>

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ Translation XY


## Entrées

- **Géométrie** (any) — la ou les formes à décliner en copies.
- **X** (number) — le décalage horizontal entre copies successives, en **mm**.
- **Y** (number) — le décalage vertical entre copies successives, en **mm**.
- **Nombre** (number) — combien de copies faire ; la copie k atterrit à k × (X, Y).
- **Conserver l'original** (on/off) — garde aussi l'original en place à côté des copies.

## Sorties

- **Géométrie** (any) — les copies sous forme de liste, chacune un groupe distinct.
