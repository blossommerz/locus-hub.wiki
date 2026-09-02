<!-- breadcrumb -->
[Accueil](Home) › Les 17 groupes de papier peint

‹ Précédent : [Mode deux fenêtres](two-window) | Suivant : [Réseau oblique](oblique-lattice) ›

# Motifs et symétrie

<!-- /breadcrumb -->

# Les 17 groupes de papier peint

*Comment Locus livre les 17 types de symétrie de motif répétitif comme clusters prédéfinis prêts à déposer et à alimenter d'un motif.*

Tout motif qui se répète sur une surface plane — une tuile, un textile, une face de pendentif — appartient à exactement un des **17 types de symétrie**. Les mathématiciens les appellent les groupes de papier peint. Ce sont l'ensemble complet : chaque motif répétitif 2D bord à bord dans le monde, aussi orné soit-il, est construit sur l'un de ces 17 squelettes de miroirs, rotations et glissements. Apprendre à travailler avec les groupes et vous pouvez reproduire, varier ou inventer n'importe quel design répétitif délibérément plutôt que par essais et erreurs.

Les codes courts utilisés à travers ces pages — `p4m`, `cmm`, `p6m` — sont la **notation internationale (Hermann–Mauguin)**, les noms standards des cristallographes pour ces groupes. Pour savoir comment les lire (ce que signifie chaque lettre et chiffre), comment les formes courtes et complètes se relient, et une copie téléchargeable du tableau de référence classique, voir **[Lire la notation de symétrie](symmetry-notation)**.

## Comment les groupes sont livrés

Locus donne chaque groupe comme un **cluster prédéfini** prêt à l'emploi — un paquet autonome d'étapes de construction qu'on dépose dans son graphe de nœuds. Les préréglages sont nommés avec l'abréviation standard : `p1`, `p2`, `pm`, `pg`, `cm`, `pmm`, `pmg`, `pgg`, `cmm`, `p4`, `p4g`, `p4m`, `p3`, `p31m`, `p3m1`, `p6`, et `p6m`. On ne câble pas les miroirs et les rotations à la main ; le cluster porte toute la recette de la symétrie de ce groupe.

Pour en utiliser un :

1. Chercher dans la palette de nœuds le groupe voulu (par exemple, `p4m`) et déposer son cluster.
2. L'alimenter avec votre **motif** — le petit dessin que vous voulez répété.
3. Fixer la taille de la cellule et combien de fois elle se répète en largeur et en hauteur.

Chaque cluster donne trois sorties :

- **Pattern** — le pavage fini.
- **Domain** — le domaine fondamental, la plus petite région à partir de laquelle le groupe se répète.
- **Guides** — les lignes de miroir et les centres de rotation, dessinés pour qu'on puisse positionner son motif par rapport à la vraie symétrie du groupe.

## Les quatre réseaux

Chaque groupe de papier peint est construit sur un **réseau** sous-jacent — la forme de sa cellule répétitive — et les dix-sept se répartissent en **quatre familles de réseaux**. Chaque famille a sa propre page, avec chaque groupe qu'elle contient montré sous forme de trois figures chacun : la vue de **pavage** (le motif répété, avec la tuile du domaine fondamental teintée et les vecteurs de cellule `V1`/`V2` marqués et une légende de ce que fabrique le cluster), le **nœud de cluster** du groupe, et la vue des **éléments de symétrie** en notation internationale standard (lignes de miroir en doubles lignes, lignes de glissement en pointillés, et centres de rotation en hexagone = ordre 6, carré = ordre 4, triangle = ordre 3, losange = ordre 2). Le pavage et son domaine teinté sont les sorties **Pattern**/**Domain** ; la notation est la sortie **Guides**.

- **[Réseau oblique](oblique-lattice)** — `p1`, `p2`. Une cellule parallélogramme générale ; seulement des translations et des demi-tours, sans miroirs ni glissements.
- **[Réseau rectangulaire](rectangular-lattice)** — `pm`, `pg`, `pmm`, `pmg`, `pgg`, plus les versions centrées-rectangulaires (rhombiques) `cm` et `cmm`. Lignes de miroir et de glissement le long des arêtes de la cellule.
- **[Réseau carré](square-lattice)** — `p4`, `p4m`, `p4g`. Rotations d'ordre 4, avec ou sans miroirs.
- **[Réseau hexagonal](hexagonal-lattice)** — `p3`, `p3m1`, `p31m`, `p6`, `p6m`. Rotations d'ordre 3 et 6, avec des miroirs dans les deux groupes à miroirs.

## L'option « Redressé »

Neuf des groupes reposent sur une grille oblique ou hexagonale, ce qui signifie que le bloc de motif fini peut sortir comme un parallélogramme penché plutôt que comme un rectangle net. Pour ces groupes — `p1`, `p2`, `cm`, `cmm`, `p3`, `p6`, `p3m1`, `p31m`, `p6m` — le cluster expose un interrupteur **Redressé** qui désincline le résultat en un bloc aligné sur les axes, plus facile à mettre en page, recadrer et exporter. Les huit groupes toujours rectangulaires n'en ont pas besoin, donc ils ne montrent pas l'option.

> [!NOTE]
> Activer Redressé ne carre que le Pattern. Les superpositions Domain et Guides gardent leur orientation d'origine, donc ne soyez pas surpris si ces lignes de repère se trouvent à un angle par rapport à un motif carré.

## Rafraîchir un cluster déposé

Quand on dépose un cluster dans son graphe de nœuds, il apporte sa propre **copie intégrée** de la recette. Cela rend votre fichier autonome — mais cela signifie aussi qu'un cluster déposé est un instantané. Si le préréglage est amélioré plus tard, un cluster déjà placé ne change pas de lui-même. Pour récupérer une version mise à jour, **redéposer** une copie fraîche depuis la palette.

> [!CAUTION]
> **À confirmer avec la version**
> Les groupes de papier peint ici fonctionnent à travers les clusters prédéfinis livrés — ce chemin est réel et les 17 groupes sont couverts. Un moteur de symétrie intégré séparé et dédié (une façon plus aboutie, en un clic, de changer de groupe) est encore en développement. Traiter les clusters comme la façon actuelle de travailler, et vérifier votre version avant de supposer qu'un moteur autonome est présent.

## Voir aussi

- [Lire la notation de symétrie](symmetry-notation) — comment lire les codes de groupe, et le tableau de référence classique.
- [Clusters](clusters) — comment se comportent les clusters prédéfinis dans le graphe de nœuds.
