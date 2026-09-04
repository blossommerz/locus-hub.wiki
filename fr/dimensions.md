<!-- breadcrumb -->
[Home](Home) › Cotes

‹ Précédent : [Palettes de style et Re-encrer](style-palettes) | Suivant : [Règles](rulers) ›

# Annotation

<!-- /breadcrumb -->

# Cotes

*Placez des annotations de cote sur votre dessin, choisissez ce que chacune mesure, restylisez leur apparence — et exportez-les fidèlement.*

Une cote est une mesure que vous placez directement sur le dessin pour indiquer la taille de quelque chose — le genre de ligne de cote, avec lignes d'attache et flèches, que vous attendriez sur un dessin technique. Elle lit sa mesure en direct et l'étiquette avec le nombre.

Contrairement à une construction, une cote est purement une annotation : elle ne fait jamais partie de votre géométrie et rien de ce que vous construisez n'en dépend — elle est là pour communiquer une mesure, pas pour en piloter une. Elle **s'exporte**, cependant. Les cotes sortent comme une géométrie propre et portable sur leur propre calque **Annotations**, donc elles se rendent de la même façon dans Illustrator, DXF/CAO, et le pipeline laser — et restent séparables du tracé de découpe. Voir [Exporter en SVG](export-svg) et [Exporter en DXF](export-dxf).

Vous pouvez aussi construire une cote **dans le graphe de nœuds** — voir [Cote : linéaire](node-dimension-linear), [Cote : angle](node-dimension-angle), et [Cote : radiale](node-dimension-radial). Une cote créée par nœud se comporte et s'exporte exactement comme une dessinée à la main.

## Trois outils de cote

Les cotes se répartissent en trois outils dédiés, chacun dans le menu **Dessiner** :

- **[Cote : linéaire](draw-dimension)** — la distance en ligne droite entre deux points (alignée, horizontale, ou verticale).
- **[Cote : angle](draw-dimension-angle)** — l'angle entre deux arêtes, ou à travers trois points.
- **[Cote : radiale](draw-dimension-radial)** — le rayon (ou le diamètre) d'un cercle ou d'un arc.

### Placer une cote linéaire

Avec **Cote : linéaire**, travaillez en trois clics :

1. Cliquez sur le début de l'intervalle. S'il y a un point là, l'extrémité s'y accroche ; sinon elle se dépose à cet endroit. Vous pouvez aussi cliquer sur un **segment ou une arête** au lieu de deux points libres — survolez un segment et il se surligne, prêt à mesurer sa longueur.
2. Cliquez sur la fin de l'intervalle, de la même façon.
3. Cliquez où vous voulez que la ligne de cote se place — cela fixe à quelle distance elle flotte sur le côté de ce qu'elle mesure.

Un aperçu en direct suit votre curseur pendant que vous procédez. La cote terminée montre des lignes d'attache, la ligne de cote avec des flèches, et la valeur sur une petite étiquette, droite le long de la ligne. Le nombre se lit dans votre unité de travail actuelle (**millimètres**), arrondi à **jusqu'à quatre décimales avec les zéros de fin supprimés** — donc un 25 mm net se lit `25`, pas `25.0000`, tandis qu'une valeur qui a besoin de précision l'affiche. La même règle s'applique au rayon/diamètre d'une cote radiale et à la lecture en degrés d'une cote angulaire.

**Radiale** et **Angulaire** ont chacune leur propre séquence de clics — voir leurs pages.

## Ce que mesure chaque cote

Une cote porte un **type**. Les types disponibles dépendent de l'outil :

**Linéaire** (depuis Cote : linéaire) — trois types, commutables après coup :

- **Alignée** (par défaut) — la distance directe entre les deux points, le long de la ligne qui les joint.
- **Horizontale** — seulement l'écart en X entre les deux points, ignorant tout décalage vertical.
- **Verticale** — seulement l'écart en Y entre les deux points, ignorant tout décalage horizontal.

Comme Horizontale et Verticale lisent un seul axe, la même paire de points peut donner trois nombres différents — la distance alignée, la largeur, ou la hauteur.

**Radiale** (depuis Cote : radiale) — **rayon** ou **diamètre** d'un cercle ou d'un arc.

**Angulaire** (depuis Cote : angle) — l'angle **mineur** (≤ 180°) entre deux arêtes, ou son complément **réflexe** (> 180°).

## Changer le type d'une cote

**Clic droit sur une cote existante** pour basculer au sein de sa famille — la mesure se relit immédiatement à partir des mêmes choix :

- une cote **linéaire** → alignée ↔ horizontale ↔ verticale ;
- une cote **radiale** → rayon ↔ diamètre ;
- une cote **angulaire** → angle mineur ↔ réflexe.

L'étiquette de valeur et son texte suivent le nouveau type. (Basculer *entre* familles — disons une linéaire en radiale — n'existe pas ; choisissez l'outil qui correspond à ce que vous mesurez.)

## Placement radial : intérieur ou extérieur

Une cote de rayon a deux placements standards, et Locus choisit entre les deux selon **où vous placez l'étiquette** :

- Placez l'étiquette **à l'intérieur** de l'arc et la ligne de cote court du centre vers l'extérieur jusqu'à l'arc, avec la flèche sur l'arc pointant vers l'extérieur et le texte se trouvant à l'intérieur.
- Placez-la **à l'extérieur** et une ligne d'appel court de l'extérieur vers l'intérieur jusqu'à l'arc, la flèche pointe vers l'intérieur, et le texte se trouve à l'extérieur.

Faites glisser l'étiquette à travers cette frontière pour basculer entre les deux. Une petite **marque de centre** et un repère radial en pointillés montrent la géométrie à partir de laquelle le rayon est lu.

## En direct et associatif

Quand une extrémité de cote est accrochée à un point, elle suit ce point. Déplacez ou mettez à l'échelle la construction et la valeur de la cote se met à jour en conséquence — elle reste honnête pendant que le design change plutôt que de se figer à la valeur qu'elle avait quand vous l'avez dessinée.

## Modification

Sélectionnez une cote et des poignées apparaissent. Faites glisser la ligne de cote (ou ses extrémités) pour changer à quelle distance elle flotte de l'intervalle mesuré ; faites glisser l'étiquette pour la repositionner (et, sur une radiale, pour basculer intérieur/extérieur). Faites glisser une poignée d'extrémité sur un point différent pour recibler ce que cette extrémité mesure — relâchez sur un point pour s'y accrocher. Les **points définissants** d'une cote s'affichent aussi dans le panneau Calques comme des lignes réassignables, et le cercle cible d'une radiale / les deux arêtes d'une angulaire peuvent aussi y être réassignés.

> [!NOTE]
> Les cotes ne s'affichent que quand Affichage ▸ Afficher les cotes est activé. Ce réglage est mémorisé entre les sessions, aux côtés des interrupteurs de grille et d'axes.

## Styliser une cote

Sélectionnez une cote et la bande de style vous permet de la restyliser comme n'importe quel autre objet :

- **Couleur** de la ligne, des flèches, et du nombre.
- **Épaisseur de ligne** — l'épaisseur de tracé de la ligne de cote.
- **Pointillés** — une ligne de mesure en pointillés si vous le souhaitez. Seule la ligne de mesure est en pointillés ; les lignes d'attache, les flèches et le nombre restent pleins. (Les pointillés sont respectés en SVG ; le DXF les réduit à un trait plein, comme LightBurn et Illustrator lisent un DXF.)
- **Têtes** — les flèches elles-mêmes : choisissez le **style** (triangle plein, flèche ouverte, ou marque architecturale), activez une tête **individuellement par extrémité**, et fixez sa **longueur × largeur en millimètres**. Ce que vous réglez est ce qui s'exporte.

Couleur, épaisseur, pointillés et têtes suivent tous l'annulation et sont enregistrés avec votre fichier.

## Export fidèle

Les cotes s'exportent comme une géométrie réelle, cuite — lignes d'attache, ligne de cote, texte de valeur, et flèches, toutes ensemble sous un groupe **Annotations** (un `<g>` SVG / un calque DXF). Les flèches sont cuites comme de vraies formes remplies plutôt que des marqueurs SVG, donc elles survivent inchangées à l'aller-retour vers Illustrator, DXF/CAO, et les importateurs laser. Comme elles vivent sur leur propre calque, le laser peut simplement les ignorer pendant la découpe.

> [!NOTE]
> La **taille du texte** de valeur est encore dessinée à une taille fixe et n'est pas encore réglable. Les flèches, en revanche, **sont** réglables — voir la ligne **Têtes** ci-dessus.
