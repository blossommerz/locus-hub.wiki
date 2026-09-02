<!-- breadcrumb -->
[Home](Home) › Exportation SVG

‹ Précédent : [Enregistrer et ouvrir](save-open) | Suivant : [Exportation DXF](export-dxf) ›

# Enregistrement, exportation et fichiers

<!-- /breadcrumb -->

# Exportation SVG

*Exporter des tracés vectoriels exacts à partir d'une sélection.*

Locus exporte la géométrie en SVG propre et exact — le genre de fichier vectoriel propre que veulent les autres outils. Les courbes restent des courbes ; rien n'est découpé en petits segments droits en coulisses.

## Comment exporter

Sélectionner les objets voulus, puis choisir **Fichier ▸ Exporter ▸ SVG** (dans le groupe Exporter du menu Fichier). Un nom de fichier sera demandé, et le fichier est écrit directement sur le disque — dans l'application de bureau via un panneau d'enregistrement natif (Finder sur macOS, Explorateur de fichiers sous Windows), dans le navigateur comme téléchargement direct.

Seul ce qui a été **sélectionné** est exporté. Les groupes se développent automatiquement en leurs membres, donc sélectionner un groupe exporte tout ce qu'il contient.

## Tracés exacts, pas des facettes

Chaque forme est écrite sous sa vraie forme vectorielle :

- Les **segments** s'exportent en lignes.
- Les **cercles** s'exportent en vrais cercles.
- Les **arcs** s'exportent en vrais arcs.
- Les **régions et booléens** s'exportent en tracés de contour exacts (un contour de cercle complet redevient un simple cercle).

Le résultat est mesuré en **millimètres**, donc il s'intègre à n'importe quel flux de travail à la taille réelle. Comme les tracés sont exacts plutôt que facettés, les arêtes sortent lisses — c'est ce qui garde une haute qualité de sortie.

> [!NOTE]
> Deux types d'objets ne peuvent pas être exportés et sont simplement ignorés : les **points**, les **lignes infinies** et les **demi-droites**. Un décompte de ce qui a été ignoré revient avec l'export, pour savoir si quelque chose a été laissé de côté. Les arcs elliptiques sont la seule exception à « exact » — ils traversent comme une courbe fine multi-points.

## Les remplissages s'exportent aussi

Les formes fermées portent leur **remplissage** dans le SVG. Un cercle, une ellipse ou une région remplis s'exportent avec leur couleur de remplissage, et leur opacité vient avec un attribut `fill-opacity` (écrit seulement quand elle est inférieure à pleine). Les formes ouvertes n'ont rien à remplir et s'exportent en contours seulement.

> [!NOTE]
> Chaque contour de région s'exporte comme son propre tracé, donc un **trou de différence booléenne** se remplirait plein plutôt que de percer à travers. Pour un simple cercle rempli ou une région simple — le cas courant — le remplissage sort exactement tel qu'on le voit.

## Groupes et calques dans le fichier

La structure traverse l'export : un groupe devient un `<g>` imbriqué dans le SVG, rangé dans son calque, donc le fichier s'ouvre avec la même hiérarchie que celle construite plutôt qu'un tas plat de tracés. Et ce ne sont pas seulement les formes fermées — les **points** traversent comme de petites marques de cercle, et les **cotes s'exportent aussi** (voir ci-dessous).

## Les cotes s'exportent comme annotations

Les cotes sont exportées comme géométrie réelle et cuite — lignes de rappel, ligne de cote, texte de valeur et têtes de flèche, tous ensemble — imbriqués sous un seul groupe de niveau supérieur **`Annotations`**. Deux choses les rendent portables :

- **Les têtes de flèche sont cuites comme de vraies formes remplies**, pas des éléments `<marker>` SVG. Les marqueurs sont une commodité propre au web qui s'importe avec des pertes dans Illustrator et ne survit pas aux importateurs DXF ou laser ; un triangle rempli cuit (ou une flèche ouverte / une marque) fait l'aller-retour sans changement. Le style de tête, l'activation par extrémité et la taille viennent du réglage **Têtes** de la cote — voir [Cotes](dimensions).
- **Elles se trouvent sur leur propre calque `Annotations`**, pour qu'une chaîne d'outils de découpe ou de traçage puisse simplement les ignorer pendant que la géométrie se découpe.

Une ligne de cote en pointillés est respectée en SVG ; le [DXF](export-dxf) l'aplatit en trait plein.

## Les images de référence ne s'exportent pas

Toute image de référence placée en arrière-plan n'est qu'une aide au calque — elle n'apparaît jamais dans le SVG exporté. On obtient juste la géométrie vectorielle, prête à l'emploi. Voir [images de référence](reference-images).

## Exporter la sortie d'un seul nœud

Il n'est pas nécessaire de réaliser un nœud sur le dessin d'abord pour l'exporter. Clic droit sur un nœud et choisir **Exporter comme… ▸ SVG** pour exporter directement la géométrie propre de ce nœud depuis le graphe de nœuds — pratique pour extraire tel quel un seul élément généré.

> [!TIP]
> Choisir SVG pour la plupart des usages et pour remettre l'œuvre à d'autres applications. Pour alimenter un logiciel de CAO ou de FAO, [DXF](export-dxf) convient généralement mieux.

## Export SVG/DXF noir en trait fin

Pour la découpe et le traçage, activer **Export SVG/DXF noir en trait fin** dans les Réglages — cela couvre à la fois le **SVG et le DXF**. Activé, chaque tracé exporté perd son remplissage, sa couleur de contour et son épaisseur de contour et sort en une seule **ligne noire fine** — la forme qu'attend une découpeuse laser ou un traceur à stylo, plutôt que les couleurs à l'écran. Cela s'applique aussi bien à l'export du modèle entier qu'à [l'export d'un seul nœud](#exporting-a-single-nodes-output).

## Voir aussi

- [Exportation DXF](export-dxf)
- [Le fichier .locus](locus-format)
