<!-- breadcrumb -->
[Home](Home) › [Image et champs](nodes-image-fields) › Mappeur de courbe

‹ Précédent : [Échantillon d'image](node-image-sample) | Suivant : [Combiner](nodes-combine) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-graph-mapper.png" width="60" alt="Icône du nœud Mappeur de courbe">&nbsp;&nbsp;&nbsp;Mappeur de courbe (nœud)</h1>

*Remappe une valeur (ou un champ) à travers une courbe modifiable façon Courbes de Photoshop ; glisser les points sur le nœud, mettre à l'échelle dans Sortie min/max.*

<p align="center"><a href="../images/fr/diagrams/node-graph-mapper-effect.png"><img src="../images/fr/diagrams/node-graph-mapper-effect.png" width="360" alt="Une courbe de remappage dans une boîte graphique : l'axe d'entrée va de 0 à 1, l'axe de sortie de Sortie min à Sortie max, avec des points de contrôle déplaçables sur une courbe en S."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-graph-mapper.png"><img src="../images/fr/diagrams/node-graph-mapper.png" width="334" alt="Diagramme du nœud Mappeur de courbe"></a></p>

**Catégorie :** [Image et champs](nodes-image-fields) · **Menu Ajouter :** Image et champs ▸ Mappeur de courbe


## Entrées

- **Entrée** (any) — le nombre ou le champ à remapper à travers la courbe.
- **Sortie min** (number) — l'extrémité basse de la plage de sortie.
- **Sortie max** (number) — l'extrémité haute de la plage de sortie.
- **Aperçu** (on/off) — active/désactive l'aperçu de courbe sur place.

## Sorties

- **Sortie** (any) — la valeur ou le champ remappé.

## L'entrée Entrée — une valeur ou un champ

**Entrée** est typée *any* :

- **Un nombre unique** — remappé à travers la courbe et renvoyé comme un seul nombre (mis à l'échelle dans Sortie min / max).
- **Un champ de valeurs** — la courbe est composée dans le champ, si bien qu'un champ entier piloté par image ressort remappé, prêt pour une entrée compatible avec les champs comme le Rayon d'un Cercle ou l'Angle° de Rotation.

## Voir aussi

- [Échantillon d'image](node-image-sample) — le champ d'image que ceci remappe · [Aléatoire](node-random) — une autre source de champ de valeurs.
- [Nœuds compatibles avec les champs](field-nodes) — quelles entrées peuvent lire un champ · [Le pipeline de demi-teintes](pipeline)
