<!-- breadcrumb -->
[Home](Home) › [Primitives](nodes-primitives) › Cercle : centre + rayon

‹ Précédent : [Cercle : centre + point](node-circle-center-point) | Suivant : [Cercle : 3 points](node-circle-3-points) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-circle-center-radius.png" width="60" alt="Icône du nœud Cercle : centre + rayon">&nbsp;&nbsp;&nbsp;Cercle : centre + rayon (nœud)</h1>

*Un cercle à chaque centre ; rayon à partir d'un nombre, du rayon d'un arc/cercle ou de la longueur d'un segment ; ou connecter un Champ de valeurs à Rayon pour des demi-teintes par cercle pilotées par image.*

<p align="center"><a href="../images/fr/diagrams/node-circle-center-radius.png"><img src="../images/fr/diagrams/node-circle-center-radius.png" width="334" alt="Diagramme du nœud Cercle : centre + rayon"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Cercle : centre + rayon


## Entrées

- **Centre** (point) — le point central de chaque cercle.
- **Rayon** (any) — le rayon en **mm** — un nombre, une **liste** (un rayon par centre), un champ de valeurs, ou tiré du rayon d'un autre arc/cercle ou de la longueur d'un segment.

## Sorties

- **Géométrie** (region) — un cercle complet par centre, chacun sa **propre région**. Les cercles qui se chevauchent restent des formes séparées, pas des découpes pair-impair.

## L'entrée Rayon

Le connecteur **Rayon** est typé *any*, il prend donc la couleur et la forme de ce qu'on lui connecte — et le nœud lit un rayon dans chaque type à sa manière.

### Un nombre

<p align="center"><a href="../images/fr/diagrams/node-circle-radius-number.png"><img src="../images/fr/diagrams/node-circle-radius-number.png" width="380" alt="Rayon à partir d'un nombre"></a></p>

Connecter un nombre — saisi dans la valeur Rayon, ou alimenté depuis un nœud [Curseur](node-slider), [Nombre](node-number) ou [Calcul](node-math). Chaque centre reçoit un cercle exactement de ce rayon.

### Un cercle

<p align="center"><a href="../images/fr/diagrams/node-circle-radius-circle.png"><img src="../images/fr/diagrams/node-circle-radius-circle.png" width="380" alt="Rayon à partir d'un cercle"></a></p>

Connecter un autre cercle (une *région*). Le nœud lit le rayon exact de ce cercle et le réutilise — lu directement, jamais mesuré ni échantillonné — pour que plusieurs cercles puissent tous correspondre à un même modèle.

### Un arc ou un segment

<p align="center"><a href="../images/fr/diagrams/node-circle-radius-curve.png"><img src="../images/fr/diagrams/node-circle-radius-curve.png" width="380" alt="Rayon à partir d'un arc ou d'un segment"></a></p>

Connecter une *courbe*. À partir d'un **arc**, le nœud prend le rayon de l'arc ; à partir d'un **segment** droit, il prend la longueur du segment. Dans les deux cas, cette distance devient le rayon.

### Deux points ou plus

<p align="center"><a href="../images/fr/diagrams/node-circle-radius-points.png"><img src="../images/fr/diagrams/node-circle-radius-points.png" width="380" alt="Rayon à partir de deux points ou plus"></a></p>

Connecter une liste de *points*. Avec deux points, le nœud utilise la distance qui les sépare ; avec trois ou plus, il utilise leur distance moyenne au centroïde — un rayon moyen.

### Un champ de valeurs

<p align="center"><a href="../images/fr/diagrams/node-circle-radius-field.png"><img src="../images/fr/diagrams/node-circle-radius-field.png" width="380" alt="Rayon à partir d'un champ de valeurs"></a></p>

Connecter un *champ* de valeurs (par exemple [Échantillon d'image](node-image-sample) → [Mappeur de courbe](node-graph-mapper)). Le rayon de chaque cercle est échantillonné dans le champ à son propre centre, si bien qu'une grille de centres devient une trame de demi-teintes — des points dont la taille suit le ton local.

### Une liste de rayons

Connecter une **liste** de nombres et les cercles prennent chacun un rayon, appariés aux centres index par index — une [Série](node-series) passée dans un peu de [Calcul](node-math), par exemple. C'est ainsi qu'une dispersion [Phyllotaxie](phyllotaxis) fait pousser ses fleurons : les rayons en √-index qui placent les points dimensionnent aussi les cercles.

## Voir aussi

- **Dans la fenêtre de modélisation :** [Cercle au compas](draw-compass-circle) — tracer le même cercle directement sur le canevas.
- [Échantillon d'image](node-image-sample) · [Mappeur de courbe](node-graph-mapper) · [Aléatoire](node-random) — sources de champ de valeurs pour l'entrée **Rayon**.
- [Nœuds compatibles avec les champs](field-nodes) — quelles entrées peuvent lire un champ · [Le pipeline de demi-teintes](pipeline)
