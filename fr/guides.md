<!-- breadcrumb -->
[Accueil](Home) › Repères

‹ Précédent : [Règles](rulers) | Suivant : [Images de référence](reference-images) ›

# Annotation

<!-- /breadcrumb -->

# Repères

*Faites glisser des lignes de référence sur le canevas pour aligner et aimanter votre construction.*

<p align="center"><a href="../images/fr/diagrams/rulers-guides-guides.png"><img src="../images/fr/diagrams/rulers-guides-guides.png" width="560" alt="La fenêtre de modélisation avec un repère cyan vertical et un horizontal. Un repère est tiré vers le bas hors de la règle du haut avec le curseur ; un point bleu plein marque un point qui s'aimante à un repère, et un cercle-et-croix bleu marque un croisement où les deux repères se rencontrent."></a></p>

Un repère est une ligne de référence droite que vous placez sur le canevas pour aligner des éléments. Un repère horizontal va de gauche à droite à une hauteur fixe ; un repère vertical va de haut en bas à une position fixe. Les repères sont des aides non imprimables — ils ne deviennent pas de la géométrie, rien de ce que vous construisez n'en dépend, et ils sont exclus de l'export SVG. Ils restent toutefois attachés à votre fichier : ils s'enregistrent, s'annulent, peuvent être sélectionnés et apparaissent dans le panneau Calques comme les autres objets.

### Créer un repère

Activez d'abord les règles (Affichage ▸ Afficher les règles), puis faites glisser vers l'intérieur depuis une règle :

- Cliquez à l'intérieur de la règle du **haut** et faites glisser vers le bas pour tirer un repère **horizontal**.
- Cliquez à l'intérieur de la règle de **gauche** et faites glisser vers l'intérieur pour tirer un repère **vertical**.

Le repère suit votre curseur et se dépose là où vous relâchez. Le relâcher au-dessus de la règle l'annule. Les repères se dessinent comme de fines lignes cyan par-dessus votre géométrie, et vous pouvez tous les masquer ou les afficher avec Affichage ▸ Afficher les repères (mémorisé d'une session à l'autre) — ou avec **⌘;** sans quitter le clavier.

Vous n'êtes pas obligé de placer un repère à l'œil. Lorsque vous en créez un, vous pouvez **saisir une coordonnée exacte** pour son emplacement — le X pour un repère vertical, le Y pour un horizontal, dans votre unité actuelle — plutôt que de le tirer depuis la règle et de l'ajuster à la main. Pratique quand vous connaissez déjà la position voulue.

### Ajuster et supprimer

- **Repositionner :** sélectionnez un repère et faites-le glisser à un nouvel endroit.
- **Saisir une position exacte :** ouvrez un repère dans le panneau Calques et modifiez directement sa coordonnée — X pour un repère vertical, Y pour un horizontal, dans votre unité actuelle. Les repères étant placés à la main, cette valeur est toujours modifiable.
- **Tout verrouiller :** appuyez sur **⌘⇧;** pour verrouiller tous les repères à la fois (ou les déverrouiller tous si certains le sont déjà) — un moyen rapide de figer vos lignes d'alignement pour ne pas en déplacer une par mégarde pendant le travail, puis de les libérer à nouveau. Un repère verrouillé continue d'aimanter ; il ne peut simplement plus être déplacé.
- **Supprimer :** retirez-le comme n'importe quel autre objet.

### Aimanter aux repères

Activez Édition ▸ Aimanter aux repères (à côté de Aimanter aux points et Aimanter aux intersections) et les nouveaux points s'accrocheront aux repères proches lorsque vous les placez ou les déplacez — le x s'aimante au repère vertical le plus proche, le y au repère horizontal le plus proche, chacun indépendamment. Cela fonctionne aussi bien en plaçant un objet qu'en déplaçant un point libre. Les aimantations aux points et aux intersections sont prioritaires sur celles aux repères quand plusieurs sont à portée. Afficher les repères doit être activé pour que l'aimantation aux repères s'applique, et l'interrupteur se réinitialise à chaque session.

Vous obtenez une confirmation visuelle quand une aimantation s'accroche :

- Une aimantation simple sur un repère affiche un point bleu plein.
- Une aimantation qui tombe sur un véritable **croisement** affiche un repère cercle-et-croix — le même signe utilisé pour les intersections ordinaires. Un croisement est soit la rencontre de deux repères, soit un repère qui croise un élément de votre construction.

> [!TIP]
> Comme la ligne d'un repère est traitée comme infinie, vous pouvez vous aimanter à l'endroit où elle croise l'une de vos courbes et y déposer un vrai point — un moyen rapide de marquer un alignement sans construction supplémentaire.

> [!NOTE]
> Pour tirer des repères, les règles doivent être visibles. Si vous n'arrivez pas à en tirer un, vérifiez qu'Affichage ▸ Afficher les règles est activé. Voir [Règles](rulers).
