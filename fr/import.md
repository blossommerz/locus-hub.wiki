<!-- breadcrumb -->
[Accueil](Home) › Importer des illustrations

‹ Précédent : [Export DXF](export-dxf) | Suivant : [Gestion des versions](versioning) ›

# Enregistrement, export et fichiers

<!-- /breadcrumb -->

# Importer des illustrations

*Intégrez une illustration vectorielle SVG dans un design comme géométrie Locus sur laquelle construire.*

Vous pouvez importer une illustration vectorielle existante dans un design et la traiter comme une véritable géométrie Locus — un élément sur lequel construire, vous aimanter et bâtir aux côtés de votre propre construction.

## Importer un SVG

Choisissez **Fichier ▸ Importer ▸ SVG** (aussi disponible depuis la palette de commandes sous *Importer : fichier SVG…*). Les tracés de l'illustration arrivent comme géométrie Locus : les lignes restent des lignes, les cercles et arcs circulaires passent exactement, et les courbes de Bézier arrivent comme véritables courbes.

L'import est cadré dans la vue dès son arrivée, et un court message indique combien de formes sont entrées et si quelque chose a dû être approximé.

### Import en pleine précision

Les coordonnées de l'illustration sont importées en **pleine précision** — les points le long de chaque courbe ne sont jamais arrondis. Cela compte pour les motifs serrés et imbriqués : les coins censés se rejoindre se rejoignent toujours exactement après l'import, si bien que rien ne dérive au niveau des coutures.

> [!NOTE]
> Un arc véritablement elliptique ou pivoté est le seul cas qui ne peut pas passer comme courbe exacte — il arrive à la place sous forme d'un contour fin à points multiples, et le message d'import vous prévient quand cela se produit.

### Les calques deviennent des groupes

Les calques SVG sont préservés. Chaque calque (et chaque sous-calque imbriqué) arrive comme un **groupe nommé**, avec l'imbrication conservée intacte, et l'ensemble de l'import est enveloppé dans un groupe nommé d'après le fichier. Cela garde une pièce multi-calques organisée exactement comme elle a été créée, et vous pouvez la dégrouper si vous préférez travailler à plat.

### Construire à partir d'une illustration importée

Les tracés importés ne sont pas un simple arrière-plan statique — ils participent à votre construction :

- Chaque sommet définissant l'illustration reçoit un **point de référence** auquel vous pouvez vous aimanter et à partir duquel construire (segments, cercles, milieux, intersections, etc.). Ces points sont masqués par défaut pour éviter l'encombrement, mais ils sont réels — activez la visibilité d'un tracé pour les révéler.
- Vous pouvez prendre des **intersections explicites** entre un tracé importé et votre propre géométrie de construction, de la même façon que vous intersectez deux objets quelconques. Choisissez le tracé et l'autre objet, puis placez l'intersection à leur croisement.

> [!TIP]
> Importer une illustration ne la remodèle pas — les tracés arrivent cuits. Utilisez les points de référence et les intersections pour construire *autour* et *à partir de* l'illustration, plutôt que de modifier les courbes propres de l'illustration.

## Importer un DXF

> [!CAUTION]
> **Vérifier avec la build**
> L'**import** DXF est prévu mais sa mise en œuvre n'est pas confirmée. L'*export* DXF fonctionne dès aujourd'hui (voir [Export DXF](export-dxf)), et l'import DXF est sur la feuille de route, mais au moment de la rédaction il pourrait ne pas être disponible dans votre version. Vérifiez votre version dans la fenêtre À propos et confirmez avec la build actuelle avant de vous y fier. Pour importer une illustration externe dès maintenant, utilisez l'**import SVG** ci-dessus.

## Images matricielles

Pour placer une photo ou un scan comme fond de calque à décalquer plutôt que comme géométrie, utilisez plutôt une [image de référence](reference-images) — celles-ci servent à décalquer et ne deviennent jamais des tracés découpables.

## Voir aussi

- [Export SVG](export-svg)
- [Enregistrer et ouvrir](save-open)
