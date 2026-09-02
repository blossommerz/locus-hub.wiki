<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › Symétrie

‹ Précédent : [Échelle](node-scale) | Suivant : [Décalage](node-offset) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-mirror.png" width="60" alt="Icône du nœud Symétrie">&nbsp;&nbsp;&nbsp;Symétrie (nœud)</h1>

*Reflète la géométrie par rapport à une ligne d'axe passant par Début de l'axe → Fin de l'axe ; Conserver l'original garde l'original à côté de la symétrie.*

<p align="center"><a href="../images/fr/diagrams/node-mirror-effect.png"><img src="../images/fr/diagrams/node-mirror-effect.png" width="520" alt="Effet Symétrie : une forme d'entrée reflétée par rapport à l'axe en son double inversé — l'original en encre neutre, le reflet en accent, et l'axe allant de Début de l'axe à Fin de l'axe."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-mirror.png"><img src="../images/fr/diagrams/node-mirror.png" width="334" alt="Diagramme du nœud Symétrie"></a></p>

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ Symétrie


## Entrées

- **Géométrie** (any) — la forme à refléter.
- **Segment d'axe** (any) — un segment par rapport auquel refléter ; câbler celui-ci *ou* les deux points d'axe ci-dessous. Un segment câblé prend la priorité sur les points.
- **Début de l'axe** (point) — premier point définissant l'axe de symétrie, utilisé quand aucun Segment d'axe n'est câblé ; par défaut l'origine.
- **Fin de l'axe** (point) — second point définissant l'axe de symétrie ; par défaut l'axe Y.
- **Conserver l'original** (on/off) — garde aussi l'original à côté de la symétrie.

## Sorties

- **Géométrie** (any) — la copie reflétée (plus l'original avec Conserver l'original), chacun dans son propre groupe.

## Voir aussi

- [MirrorVariant](node-mirrorvariant) — reflète un membre différent d'une Collection par copie au lieu d'une forme fixe.
- [Nœuds Transformer](nodes-transform)
