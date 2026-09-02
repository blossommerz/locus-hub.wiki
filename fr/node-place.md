<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › Placer

‹ Précédent : [Réseau : dirigé](node-array-directed) | Suivant : [PlaceVariant](node-placevariant) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-place.png" width="60" alt="Icône du nœud Placer">&nbsp;&nbsp;&nbsp;Placer (nœud)</h1>

*Appose une copie d'une géométrie sur chaque point d'une liste ; son Point de base atterrit sur chaque point (centroïde si non câblé).*

<p align="center"><a href="../images/fr/diagrams/node-place-effect.png"><img src="../images/fr/diagrams/node-place-effect.png" width="540" alt="Effet Placer : une géométrie en forme de L apposée telle quelle sur chaque point d'une grille de 3 par 2, l'original en encre neutre et les copies placées en accent, chacune atterrissant par son point de base."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-place.png"><img src="../images/fr/diagrams/node-place.png" width="334" alt="Diagramme du nœud Placer"></a></p>

Rotation/Échelle s'appliquent autour du point de base et prennent chacun un nombre ou un Champ de valeurs (échantillonné là où la copie atterrit)

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ Placer


## Entrées

- **Géométrie** (any) — la forme à apposer sur chaque point.
- **Points** (point) — les sites cibles ; une copie atterrit sur chacun.
- **Point de base** (point) — l'endroit sur la source qui atterrit sur chaque point ; par défaut le centroïde.
- **Rotation°** (any) — pivote autour du point de base avant le déplacement ; un nombre, un champ de valeurs échantillonné là où la copie atterrit, ou une **liste** (un par copie).
- **Échelle** (any) — redimensionne autour du point de base avant le déplacement ; un nombre, un champ de valeurs échantillonné là où la copie atterrit, ou une **liste** (un par copie).

## Sorties

- **Géométrie** (any) — les copies apposées en liste, chacune dans son propre groupe.

## Rotation° et Échelle — nombre ou champ

**Rotation°** et **Échelle** sont toutes deux typées *any* et s'appliquent autour du point de base de la copie avant qu'elle ne soit déplacée :

- **Un nombre** — la même rotation / échelle pour chaque copie.
- **Un champ de valeurs** — échantillonné à chaque **point cible**, donc chaque copie est tournée ou redimensionnée selon l'image à l'endroit où elle atterrit.

## Voir aussi

- [PlaceVariant](node-placevariant) — appose un membre différent d'une Collection à chaque site au lieu d'une forme fixe.
- [Nœuds Transformer](nodes-transform)
