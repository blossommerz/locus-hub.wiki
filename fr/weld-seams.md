<!-- breadcrumb -->
[Accueil](Home) › Souder et coutures

‹ Précédent : [Nettoyer](cleanup) | Suivant : [Palettes de style et Réencrer](style-palettes) ›

# Modélisation — Édition

<!-- /breadcrumb -->

# Souder et coutures

*Fusionner des copies pavées en une seule forme continue en marquant les arêtes de limite qui doivent se dissoudre.*

<p align="center"><a href="../images/fr/diagrams/weld-seams-stages.png"><img src="../images/fr/diagrams/weld-seams-stages.png" width="680" alt="Trois étapes : une seule tuile de base avec un cercle découpé à chaque arête et ses arêtes marquées comme coutures ; quatre tuiles réparties 2x2 pour que les cercles d'arête se rejoignent en cercles complets avec les limites partagées marquées comme coutures ; et un grand champ soudé où les coutures intérieures se sont dissoutes, laissant des cercles complets continus avec le périmètre extérieur intact."></a></p>

Quand on réplique un motif en un champ pavé ou réparti en réseau, chaque copie garde ses propres arêtes — donc là où deux copies se touchent, on obtient une ligne doublée le long de la couture. **Souder** dissout ces limites partagées et fusionne les copies en une seule région continue. L'astuce est d'indiquer à Souder quelles arêtes sont des limites de copie (les dissoudre) et lesquelles sont de vraies lignes de motif (les garder). C'est à ça que servent les **coutures**.

## Ce qu'est une couture

Une couture est une arête droite qu'on marque pour dire *ceci est une limite de tuile ou de copie*. La marquer explicitement — plutôt que de laisser Locus deviner après coup — est ce qui rend le soudage fiable sur des motifs denses, où deviner avait tendance à trop dissoudre et à percer des trous.

Une fois marquée, une couture **survit à tout le pipeline**. Elle traverse :

- les transformations et la réplication — Rotation, Réseau, et Réseau : dirigé gardent la marque,
- les booléens — intersecter un motif avec une bordure marquée-couture marque exactement les arêtes issues de la bordure, en laissant tranquilles les propres arêtes du motif,
- Déformation polaire — une arête radiale droite du domaine reste une couture à travers la déformation,
- la réalisation de la géométrie de nœuds de retour vers le modèle.

## Marquer des coutures

Il y a plusieurs façons de marquer, selon où vit votre géométrie.

- **Sur de la géométrie dessinée à la main** — sélectionner un segment droit (ou une région, pour marquer ses arêtes de limite droites) et basculer l'interrupteur **Couture** dans la palette de style. On peut aussi taper **Marquer comme couture** ou **Retirer la couture** depuis la palette de commandes.
- **Sur de la géométrie du graphe de nœuds** — la géométrie réalisée depuis des nœuds ne peut pas être marquée à la main, donc la marquer en amont dans le graphe de nœuds. **Sélectionner les arêtes extérieures** tire le périmètre d'un champ pavé (chaque arête qui borde une seule tuile), et le nœud **Marquer comme couture** estampille ces arêtes comme coutures. Alimenter l'un dans l'autre et vous avez marqué tout le contour en un seul geste.

Pour vérifier votre travail, activer **Affichage ▸ Voir les coutures** — chaque arête marquée-couture se trace en vert néon vif, à la fois sur votre modèle et dans l'aperçu en direct du graphe de nœuds.

## Comment les coutures guident le soudage

<p align="center"><a href="../images/fr/diagrams/weld-seams-conditions.png"><img src="../images/fr/diagrams/weld-seams-conditions.png" width="560" alt="Une carte de règles à quatre cas limites : une couture qui rencontre une autre couture (une limite de copie partagée) se dissout ; une couture sans partenaire comme un périmètre extérieur survit ; une ligne de motif non marquée survit ; et tout arc ou courbe, qui n'est jamais une couture, survit."></a></p>

La règle est délibérément stricte : Souder ne dissout une arête droite **que quand c'est une couture assise sur une autre couture**. Tout le reste survit — les lignes de motif intérieures non marquées, les arcs et courbes (qui ne sont jamais des coutures), et une couture sans partenaire, comme un périmètre extérieur. Donc marquer les limites de copie et seulement les limites de copie donne une fusion propre avec le périmètre intact et sans trous.

> [!TIP]
> Le réglage **Tol. soudage** est un petit bouton de tolérance pour un léger désalignement flottant entre deux côtés d'une couture. Le garder petit — ce n'est pas un bouton « souder n'importe quoi ». L'élargir trop fait entrer en collision des arêtes non liées et casse la fusion.

## Pourquoi le domaine doit être carré

<p align="center"><a href="../images/fr/diagrams/weld-seams-polar.png"><img src="../images/fr/diagrams/weld-seams-polar.png" width="560" alt="Deux anneaux de Déformation polaire. Un domaine de travers se déforme en un anneau qui échoue à se fermer : une couture radiale s'écarte en un espace qui s'élargit vers le rayon extérieur, donc la couture reste non soudée. Un domaine carré, aligné sur les axes, se déforme en un anneau continu avec les coutures dissoutes."></a></p>

Pour que deux copies se soudent, leurs limites partagées doivent s'aligner exactement — le profil droit de la copie un doit correspondre au profil gauche de la copie deux, arête pour arête. Cela n'arrive que quand le domaine à partir duquel on pave est **aligné sur les axes et couvre un nombre entier de périodes du réseau**.

Un domaine dessiné même légèrement de travers est la raison habituelle pour laquelle un soudage ne fait rien : une inclinaison de quelques centièmes d'unité peut laisser les deux limites à un dixième d'unité l'une de l'autre au rayon extérieur, et rien d'aussi éloigné ne fusionnera. La correction est d'ajuster le domaine en un vrai rectangle aligné sur les axes, dimensionné à un multiple exact du vecteur de réseau. Avec le domaine carré, les coutures de copie se dissolvent à la tolérance par défaut et le motif tourne continûment autour de l'anneau.

> [!CAUTION]
> **À confirmer avec la version**
> Le carrage du domaine compte le plus pour Déformation polaire, où les copies s'enroulent autour d'un centre et les petits désalignements de limite grandissent avec le rayon. Si une déformation soudée laisse des coutures, vérifier le rectangle du domaine avant de toucher Tol. soudage.
