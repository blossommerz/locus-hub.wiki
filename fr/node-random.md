<!-- breadcrumb -->
[Accueil](Home) › [Entrée](nodes-input) › Aléatoire

‹ Précédent : [Couleur](node-color) | Suivant : [Bouton](node-button) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-random.png" width="60" alt="Icône du nœud Aléatoire">&nbsp;&nbsp;&nbsp;Aléatoire (nœud)</h1>

*Un nombre aléatoire à graine — le cousin aléatoire du Curseur.*

<p align="center"><a href="../images/fr/diagrams/node-random.png"><img src="../images/fr/diagrams/node-random.png" width="334" alt="Diagramme du nœud Aléatoire"></a></p>

**Aléatoire** produit une valeur tirée de la même sorte de série qu'utilise un [Curseur](node-slider) : elle s'aligne sur **Min + k·Pas** dans **[Min, Max]**. La **Graine** choisit *quelle* valeur ressort — changer la graine pour relancer — donc le résultat est stable jusqu'à ce qu'une de ses entrées change, plutôt que de vaciller à chaque recalcul.

Il a deux sorties, et la différence est la clé des motifs aléatoires :

- **Valeur** est un nombre unique — un seul tirage pour tout le graphe de nœuds.
- **Par point** est un *champ spatial* : un tirage frais à chaque site où il est échantillonné, un choix par position du réseau. Chaque tirage est associé à l'**index du site** — sa place dans l'ordre d'émission du réseau — pas à ses coordonnées, donc le choix d'un site **reste collé à ce site** même en déplaçant, redimensionnant, ou faisant pivoter tout le champ. C'est ainsi qu'une dispersion `_rand` donne à chaque cellule d'un motif sa propre tuile aléatoire qui survit à une transformation.

**Catégorie :** Entrée · **Menu Ajouter :** Entrée ▸ Aléatoire

## Entrées

- **Graine** (number) — quelle valeur tirer ; la changer pour relancer.
- **Min** / **Max** (number) — les bornes de la plage.
- **Pas** (number) — l'incrément auquel le tirage s'aligne.

## Sorties

- **Valeur** (number) — un tirage, partagé partout où il est câblé. S'aligne sur la série **Min + k·Pas** ; changer **Graine** pour relancer.
- **Par point** (field) — un *champ de valeurs*, pas un simple nombre : un tirage distinct à chaque site échantillonné, chacun aligné sur la même série **Min + k·Pas**. Comme c'est un champ, il ne se connecte qu'aux **entrées sensibles aux champs** (celles échantillonnées une fois par site — voir l'astuce) ; le câbler dans une entrée numérique ordinaire ne se lira pas comme un nombre. Chaque tirage est associé à l'**index** de son site, donc le champ est déterministe — le même site reçoit toujours le même choix jusqu'à ce que **Graine**, **Min**, **Max**, ou **Pas** change, et le choix suit le site à travers toute transformation.

> [!TIP]
> Câbler **Par point** dans une entrée sensible aux champs — une qui est échantillonnée une fois par site — pour varier chaque copie indépendamment : un **Index** de [Placer](nodes-transform)/PlaceVariant, un **Angle** de [Rotation](nodes-transform), un **Rayon** de [Cercle](nodes-primitives). Câbler **Valeur** pour un seul nombre aléatoire partagé.

## Voir aussi

- [Échantillon d'image](node-image-sample) · [Mappeur de courbe](node-graph-mapper) — les autres façons de construire un champ de valeurs, piloté par une image au lieu d'un tirage aléatoire.
- [Nœuds sensibles aux champs](field-nodes) — quelles entrées peuvent lire un champ · [Le pipeline de demi-teintes](pipeline)
