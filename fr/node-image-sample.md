<!-- breadcrumb -->
[Home](Home) › [Image et champs](nodes-image-fields) › Échantillon d'image

‹ Précédent : [Image](node-image) | Suivant : [Mappeur de courbe](node-graph-mapper) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-image-sample.png" width="60" alt="Icône du nœud Échantillon d'image">&nbsp;&nbsp;&nbsp;Échantillon d'image (nœud)</h1>

*Transforme une image en un CHAMP de valeurs (luminosité/R/V/B/alpha) pour piloter d'autres nœuds ; cliquer sur les pastilles pour régler le canal et l'habillage (mosaïque/miroir/étirement).*

<p align="center"><a href="../images/fr/diagrams/node-image-sample-effect.png"><img src="../images/fr/diagrams/node-image-sample-effect.png" width="500" alt="Une image en dégradé à gauche transformée en un champ de points à droite, chacun dimensionné par la luminosité échantillonnée."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-image-sample.png"><img src="../images/fr/diagrams/node-image-sample.png" width="334" alt="Diagramme du nœud Échantillon d'image"></a></p>

**Catégorie :** [Image et champs](nodes-image-fields) · **Menu Ajouter :** Image et champs ▸ Échantillon d'image


## Entrées

- **Image** (any) — l'image à échantillonner dans l'espace.
- **Canal** (pulldown) — quel canal lire : **Luminosité** (par défaut), **Rouge**, **Vert**, **Bleu**, ou **Alpha**. Affiché en menu déroulant quand non connecté ; connecter un entier 0–4 pour le piloter.
- **Habillage** (pulldown) — comment le champ lit en dehors des bords de l'image : **Étirer** (limiter au bord, par défaut), **Mosaïque** (répéter), ou **Miroir**.

## Sorties

- **Champ** (any) — le canal échantillonné comme un champ position-vers-valeur.

## Voir aussi

- [Image](node-image) — placer l'image que ceci échantillonne · [Mappeur de courbe](node-graph-mapper) — remapper le champ à travers une courbe · [Aléatoire](node-random) — un champ de valeurs issu d'un tirage aléatoire plutôt que d'une image.
- [Nœuds compatibles avec les champs](field-nodes) — quelles entrées peuvent lire un champ · [Le pipeline de demi-teintes](pipeline)
