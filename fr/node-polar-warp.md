<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › Déformation polaire

‹ Précédent : [RotateMirrorVariant](node-rotatemirrorvariant) | Suivant : [Image et champs](nodes-image-fields) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-polar-warp.png" width="60" alt="Icône du nœud Déformation polaire">&nbsp;&nbsp;&nbsp;Déformation polaire (nœud)</h1>

*Enroule le domaine de la boîte englobante d'une géométrie sur un anneau (rayon intérieur/extérieur) ; son X devient angle (les arêtes se rejoignent sur +Y), son Y devient rayon.*

<p align="center"><a href="../images/fr/diagrams/node-polar-warp-effect.png"><img src="../images/fr/diagrams/node-polar-warp-effect.png" width="500" alt="Effet Déformation polaire : une grille plate de formes en L courbée en un anneau autour d'un Centre, entre le Rayon intérieur et le Rayon extérieur, les L s'éventant et se courbant en se déformant."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-polar-warp.png"><img src="../images/fr/diagrams/node-polar-warp.png" width="334" alt="Diagramme du nœud Déformation polaire"></a></p>

Les extrémités bougent, les lignes restent droites. Puissance adoucit l'espacement radial ; connecter un Mappeur de courbe à Radial pour le façonner à la main

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ Déformation polaire


## Entrées

- **Géométrie** (any) — la forme dont la boîte englobante est le domaine plat à déformer.
- **Centre** (point) — le centre autour duquel l'anneau est construit.
- **Rayon intérieur** (number) — le rayon au bord inférieur du domaine, en **mm**.
- **Rayon extérieur** (number) — le rayon au bord supérieur du domaine, en **mm**.
- **Puissance** (number) — adoucit l'espacement radial des rangées.
- **Angle de départ°** (number) — l'angle où la couture est fixée.
- **Tours** (number) — l'étendue angulaire d'une copie, en révolutions.
- **Répéter** (number) — combien de copies enrouler autour de l'anneau.
- **Horaire** (on/off) — balaie dans le sens horaire quand activé.
- **Souder les coutures** (on/off) — dissout les arêtes partagées entre les copies.
- **Tolérance de soudure** (number) — la tolérance de distance pour souder les coutures.
- **Radial** (any) — un champ Mappeur de courbe qui façonne l'espacement radial.

## Sorties

- **Géométrie** (any) — la géométrie déformée sur l'anneau.

## Voir aussi

- [Mappeur de courbe](node-graph-mapper) — la courbe que lit l'entrée **Radial** pour façonner la déformation.
- [Nœuds sensibles aux champs](field-nodes) — quelles entrées peuvent lire un champ
