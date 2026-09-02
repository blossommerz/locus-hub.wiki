<!-- breadcrumb -->
[Accueil](Home) › [Données](nodes-data) › Série

‹ Précédent : [Aire](node-area) | Suivant : [Rassembler](node-collect) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-series.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-series.png" width="60" alt="Icône du nœud Série">&nbsp;&nbsp;&nbsp;Série (nœud)</h1>

*Une liste de nombres également espacés — la séquence d'index sur laquelle les motifs pilotés par index se mappent.*

<p align="center"><a href="../images/fr/diagrams/node-series.png"><img src="../images/fr/diagrams/node-series.png" width="334" alt="Diagramme du nœud Série"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Série


## Entrées

- **Nombre** (number) — combien de valeurs émettre (par défaut 100).
- **Début** (number) — la première valeur (par défaut 0).
- **Pas** (number) — l'incrément entre les valeurs (par défaut 1).

## Sorties

- **Valeurs** (number) — une **liste** : `Début, Début+Pas, Début+2·Pas, …`, `Nombre` valeurs. Un `Nombre` de 0 ou moins donne une liste vide.

## À quoi sert Série

**Série** est le nœud qui génère une simple séquence de nombres — une liste d'index `0, 1, 2, … N−1` (avec Début 0, Pas 1). L'alimenter dans **Calcul** conscient des listes pour transformer des index en angles, rayons, comptes, tout ce dont le motif a besoin, et dans tout nœud qui mappe sur une liste ([Point : polaire](node-point-polar), et les entrées de transformation).

Une liste voyage sur un **câble épais**. C'est ce qui rend possible les motifs pilotés par index, à nombre paramétrique — changer **Nombre** et tout le motif s'adapte.

## Voir aussi

- [Point : polaire](node-point-polar) — construire des points à partir de rayons/angles de liste
- [Calcul](node-math) — mapper une opération sur une liste
- [Listes et collections](lists-collections)
- [Phyllotaxie](phyllotaxis) — la recette phare
