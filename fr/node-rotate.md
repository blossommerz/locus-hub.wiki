<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › Rotation

‹ Précédent : [Translation XY](node-translate-xy) | Suivant : [Échelle](node-scale) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rotate.png" width="60" alt="Icône du nœud Rotation">&nbsp;&nbsp;&nbsp;Rotation (nœud)</h1>

*N copies pivotées de la géométrie autour d'un point central ; ou connecter un Champ de valeurs à Angle pour faire pivoter chaque élément sur place selon l'image (un champ de flux/orientation).*

<p align="center"><a href="../images/fr/diagrams/node-rotate-effect.png"><img src="../images/fr/diagrams/node-rotate-effect.png" width="420" alt="Une forme en L à 9 heures pivotée dans le sens horaire autour d'un centre par pas de 90 degrés."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-rotate.png"><img src="../images/fr/diagrams/node-rotate.png" width="334" alt="Diagramme du nœud Rotation"></a></p>

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ Rotation


## Entrées

- **Géométrie** (any) — la forme à faire pivoter.
- **Centre** (point) — le pivot autour duquel les copies tournent.
- **Angle°** (any) — degrés par pas (positif tourne dans le sens horaire) ; un nombre pour le réseau, un champ de valeurs pour faire pivoter chaque élément sur place, ou une **liste** (un angle par élément).
- **Répéter** (number) — combien de copies pivotées faire ; la copie k est tournée de k × Angle°.
- **Conserver l'original** (on/off) — garde aussi l'original à côté des copies.

## Sorties

- **Géométrie** (any) — les copies pivotées en liste, chacune dans son propre groupe.

## L'entrée Angle° — nombre ou champ

**Angle°** est typée *any*, et tout le comportement du nœud change avec elle :

- **Un nombre** — le réseau rotationnel : **Répéter** copies de la géométrie, chacune tournée d'un Angle° supplémentaire autour du point **Centre** (**Conserver l'original** garde l'original à côté d'elles).
- **Un champ de valeurs** — chaque élément est plutôt tourné **sur place**, autour de son propre centroïde, par la valeur du champ à cet endroit. **Répéter**, **Centre**, et **Conserver l'original** sont ignorés — c'est un champ de flux/orientation issu d'une image. (Un élément à symétrie rotationnelle comme un cercle ne montre aucun changement.)

## Voir aussi

- **Dans la vue de modélisation :** [Rotation](transform-rotate) — applique la même rotation directement sur le canevas.
- [RotateVariant](node-rotatevariant) — tourne un membre différent d'une Collection dans chaque emplacement de rotation au lieu d'une forme fixe.
- [Nœuds Transformer](nodes-transform)
