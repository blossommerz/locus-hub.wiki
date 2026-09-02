<!-- breadcrumb -->
[Accueil](Home) › [Combiner](nodes-combine) › Séparer (cuire)

‹ Précédent : [Différence](node-difference) | Suivant : [Séparer (manuel)](node-split-manual) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-split.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-split.png" width="60" alt="Icône du nœud Séparer (cuire)">&nbsp;&nbsp;&nbsp;Séparer (cuire)</h1>

*Éclate les régions superposées en un groupe de régions séparées et indépendamment modifiables.*

<p align="center"><a href="../images/fr/diagrams/node-split-effect.png"><img src="../images/fr/diagrams/node-split-effect.png" width="620" alt="Deux cercles superposés à gauche ; une flèche Séparer pointe vers la droite vers la même paire maintenant taillée en trois faces teintées — la lune gauche (1), la lentille où elles se chevauchent (2), et la lune droite (3), chacune tracée comme sa propre région."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-split.png"><img src="../images/fr/diagrams/node-split.png" width="334" alt="Diagramme du nœud Séparer (cuire)"></a></p>

**Catégorie :** [Combiner](nodes-combine) · **Menu Ajouter :** Combiner ▸ Séparer (cuire)

## Entrées

- **Régions** (region) — une ou plusieurs régions à éclater. Partout où elles se chevauchent, la zone commune est découpée comme une face à part.

## Sorties

- **Région** (region) — chaque face disjointe que les entrées taillent, rendue sous forme d'un groupe de **régions séparées, indépendamment modifiables** que vous pouvez styliser, garder ou transformer pièce par pièce.

## Ce que fait Séparer (cuire)

Séparer est le booléen qui garde *tout*. Là où Union, Intersection et Différence jettent chacun une partie du chevauchement, Séparer découpe les entrées le long de chaque croisement et rend **chaque pièce non superposée**. Deux cercles superposés deviennent trois faces — les deux lunes extérieures et la lentille entre elles.

Il rend un groupe de **régions indépendantes** — chaque face en tant que son propre objet plutôt qu'un unique résultat booléen en direct — pour pouvoir styliser, garder, transformer ou modifier les pièces à la main individuellement. L'éclatement s'exécute dans le noyau booléen Rust, donc les arcs restent des arcs — pas d'échantillonnage.

Chaque face est sa propre région, donc la sortie est une liste sur laquelle on peut agir pièce par pièce : la connecter à un nœud de la famille Garder pour éliminer certaines faces, ou à [Style](node-style) pour les colorer séparément. La même opération est sur le canevas de dessin en tant que **Combiner ▸ Séparer** (voir [Régions et booléens](regions-booleans)).

> [!TIP]
> Un gros éclatement — des centaines de régions superposées — est coûteux à résoudre. Utiliser [Séparer (manuel)](node-split-manual) pour qu'il ne s'exécute que sur un déclencheur, en mettant le résultat en attente entre les impulsions.

## Voir aussi

- [Séparer (manuel)](node-split-manual) — le même éclatement, exécuté seulement quand un déclencheur s'active
- [Union](node-union) · [Intersection](node-intersect) · [Différence](node-difference) — les booléens qui gardent une partie du chevauchement
- [Régions et booléens](regions-booleans) — l'aperçu, et l'outil Séparer de la fenêtre de modèle
- [Garder par aire](node-filter-by-area) — éliminer les fines faces résiduelles qu'un éclatement peut laisser
