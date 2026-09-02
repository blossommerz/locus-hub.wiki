<!-- breadcrumb -->
[Home](Home) › Duplication, détachement et appartenance

‹ Précédent : [Outils de transformation](transform-tools) | Suivant : [Régions et booléens](regions-booleans) ›

# Modélisation — Édition

<!-- /breadcrumb -->

# Duplication, détachement et appartenance

*Faire une copie indépendante, détacher un objet de sa construction, et comprendre quels objets en possèdent d'autres.*

## Dupliquer

**Dupliquer** (menu Édition, ou ⌘D — Ctrl+D sous Windows) crée un **clone indépendant** de l'objet ou du groupe sélectionné. La copie est autonome : elle porte ses propres arêtes de contour plutôt que de les partager avec l'original, donc modifier ou ajouter une couture sur une tuile ne change plus sa copie, et supprimer une tuile ne fait tomber que ses propres arêtes.

La copie repose toujours sur les mêmes points sous-jacents que l'original — elle atterrit donc sur le même réseau — mais tout ce qui en fait un objet séparé est cloné. Le résultat est un niveau supérieur propre et une suppression simple et prévisible.

<p align="center"><a href="../images/fr/diagrams/duplicate-result.png"><img src="../images/fr/diagrams/duplicate-result.png" width="100%" alt="À gauche, le modèle : un triangle sur les points A, B, C et sa copie indépendante décalée en dessous sur de nouveaux points D, E, F. À droite, le panneau Calques : deux régions Triangle au niveau supérieur — l'original imbriquant les points A, B, C, la copie imbriquant les points tout neufs D, E, F, pour qu'on voie que la copie est construite sur ses propres points."></a></p>

> [!NOTE]
> Comme une copie a ses propres arêtes, les changements par arête ne se propagent pas entre un objet et sa copie. Pour que les deux restent synchronisés, transformer l'original à la place — voir [Outils de transformation](transform-tools).

### Un objet nu contre un groupe

Dupliquer traite les deux cas un peu différemment :

- **Un objet nu** (un simple cercle, une région, un segment — pas un groupe) est copié **entièrement indépendant.** Ses points de définition sont aussi copiés en profondeur et toute la copie est décalée d'un petit pas constant à l'écran par rapport à l'original, ce qui en fait une translation autonome qu'on peut déplacer n'importe où sans toucher la source.
- **Un groupe** se copie sur les **mêmes points sous-jacents** que l'original — il atterrit sur le même réseau — donc les deux restent alignés sur la grille de points partagée.

Les deux sont en lecture seule vis-à-vis de la géométrie qu'ils copient, donc dupliquer ne perturbe jamais un cluster ou un réseau existant.

## Détacher

**Détacher** coupe un objet de sa **lignée de construction** — la chaîne de points et d'étapes à partir de laquelle il a été construit. Il copie les points de définition nécessaires en points libres tout neufs, pour que l'échafaudage original puisse être supprimé sans emporter l'objet avec lui. C'est ainsi qu'on décolle une forme de la géométrie sur laquelle elle a été construite (par exemple, une construction reposant sur un SVG importé) et qu'on la laisse tenir seule.

<p align="center"><a href="../images/fr/diagrams/detach-result.png"><img src="../images/fr/diagrams/detach-result.png" width="100%" alt="À gauche, le modèle : un triangle dont les points d'angle affichent maintenant des flèches de glissement — libres de bouger. À droite, le panneau Calques avant et après : avant, les trois points du Triangle sont calculés (pilotés par sa construction) ; après Détacher, le même Triangle repose sur trois points libres D, E, F tout neufs qui lui appartiennent."></a></p>

Détacher est prudent avec la géométrie partagée : si un point ou une arête est aussi utilisé par quelque chose en dehors de la sélection, il copie cette pièce plutôt que d'entraîner le voisin. Détacher une tuile ne perturbe jamais une jumelle à côté d'elle.

## L'appartenance des objets, en termes simples

Les objets dans Locus peuvent **posséder** d'autres objets. Un objet possédé s'imbrique sous son propriétaire dans le panneau Calques, voyage avec lui, et est supprimé quand son propriétaire l'est. Par exemple, une région possède ses propres arêtes de contour — elles lui appartiennent, vivent sous elle, et disparaissent avec elle.

- Les objets **indépendants** sont ceux qu'on a créés directement. Ils se trouvent au niveau supérieur et tiennent seuls.
- Les objets **possédés** appartiennent à un parent et s'imbriquent en dessous.

Dupliquer et Détacher concernent tous les deux l'appartenance : Dupliquer donne à une copie ses **propres** arêtes (plutôt que de les partager), et Détacher libère un objet de ce sur quoi il a été construit pour qu'il devienne indépendant.

## Détacher contre Cuire

Ces deux-là se ressemblent mais coupent des liens différents :

- **Détacher** coupe un objet de sa **construction** — les points et étapes à partir desquels il a été dessiné.
- **Cuire** coupe un résultat du **graphe de nœuds** — il transforme la géométrie produite par des nœuds en géométrie de construction libre, modifiable à la main.

Si l'objet vient du graphe de nœuds et qu'on veut l'éditer à la main, c'est Cuire qu'il faut, pas Détacher. Voir [Cuire](bake).
