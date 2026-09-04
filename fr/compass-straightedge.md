<!-- breadcrumb -->
[Home](Home) › Compas et règle

‹ Précédent : [Ellipses](ellipses) | Suivant : [Rectangles et carrés](rectangles) ›

# Modélisation — Dessiner

<!-- /breadcrumb -->

# Construction au compas et à la règle

*Le geste de la géométrie sur papier : dessiner une ligne ou un cercle complet, marquer seulement les croisements qui vous intéressent, et laisser le reste disparaître.*

<p align="center"><a href="../images/fr/diagrams/cs-construction.png"><img src="../images/fr/diagrams/cs-construction.png" width="52%" alt="Une construction terminée : les lignes et cercles hôtes se sont retirés, ne laissant que les marques et les arcs tracés — les croisements et courbes qui ont été gardés — sur la ligne de base."></a></p>

Les constructions classiques au compas et à la règle s'encombrent vite — chaque étape laisse toute une ligne ou un cercle sur la page alors qu'il ne fallait qu'un seul croisement. Les outils de règle et de compas de Locus gardent les **croisements** et rangent les **hôtes**.

L'idée : dessinez une ligne ou un cercle de construction, cliquez sur les intersections qui valent la peine d'être gardées pour y déposer des **marques**, puis terminez — l'hôte complet se retire dans un groupe auxiliaire masqué, ne laissant que vos marques.

## Les trois outils

Les trois se trouvent dans le **[menu Dessiner](menu-draw)** (et la palette de commandes) :

- **Règle** — une **ligne** de construction passant par deux points.
- **Compas** — un **cercle** de construction à partir d'un centre et d'un point dessus.
- **Compas : rayon** — un cercle de construction à partir d'un centre et d'une **source de taille** (un cercle, un arc ou un segment existant fixe le rayon). Sélectionnez le cercle terminé et la barre d'état nomme sa source, avec cet objet légèrement surligné — voir [Compas : rayon](draw-compass-radius).

## Le déroulement

<p align="center"><a href="../images/fr/diagrams/straightedge-steps.png"><img src="../images/fr/diagrams/straightedge-steps.png" width="100%" alt="Le déroulement en trois étapes sur un cercle de construction croisant une ligne : 1) dessiner l'hôte (cercle de construction en pointillés) ; 2) marquer les croisements et tracer les arcs — les points de croisement, les marques et un arc tracé apparaissent tous sur l'hôte en direct ; 3) terminer — l'hôte se retire, ne laissant que les marques et l'arc tracé."></a></p>

1. **Dessiner l'hôte.** Choisissez un outil et placez ses points — l'hôte se prévisualise en pointillés, le même aspect qu'une forme en cours de dessin.
2. **Marquer les croisements.** Cliquez là où l'hôte croise d'autres géométries. Chaque clic dépose une courte **marque** centrée sur ce croisement.
3. **Terminer** avec **Échap** ou **Entrée.** L'hôte — sa ligne/son cercle, ses points définissants, et chaque croisement marqué — se retire dans un groupe auxiliaire masqué permanent (« Lignes masquées » / « Cercles masqués »). Seules les marques restent visibles. Les points qui étaient déjà dans votre dessin avant de commencer restent où ils sont — seul l'échafaudage que la construction elle-même a créé est rangé.

## Tracer des arcs et des segments

<p align="center">
<a href="../images/fr/diagrams/cs-construct-compass.png"><img src="../images/fr/diagrams/cs-construct-compass.png" width="41%" alt="Marquage et tracé sur un cercle de compas en direct (hôte en pointillés) : des marques noires se trouvent aux points de croisement — l'une à une intersection (anneau noir creux), l'une à un point aimanté (anneau vert d'aimantation) — et un arc tracé noir suit le cercle du bas. Les points de construction sont montrés ; l'arc tracé de l'autre cercle se trouve en arrière-plan."></a>
&nbsp;&nbsp;&nbsp;
<a href="../images/fr/diagrams/cs-construct-straightedge.png"><img src="../images/fr/diagrams/cs-construct-straightedge.png" width="24%" alt="Marquage et tracé sur une ligne de règle en direct (en pointillés, infinie) : avec les marques du compas déjà en place, un segment tracé noir se trouve le long de la ligne et des marques noires la croisent, l'une à l'intersection avec un arc de compas. Les points de construction sont montrés."></a>
</p>

Marquer note un croisement ; **tracer** dépose l'arc ou le segment réel que vous construisez. En mode marquage, un **clic** dépose une marque — mais un **glissement** trace un objet réel verrouillé sur l'hôte : un **arc tracé** le long d'un cercle de compas, un **segment tracé** le long d'une ligne de règle. C'est la moitié productive du geste classique au compas et à la règle.

Sur papier, une fois la pointe du compas plantée, vous ne vous arrêtez pas pour changer d'outil — vous déposez les marques que vous voulez et tracez les arcs complets que vous voulez dans la même passe, tout cela depuis ce seul réglage du compas. Locus les garde unifiés exactement pour cette raison : marquer et tracer ne sont pas des modes ou des étapes séparés, juste un **clic** contre un **glissement** sur le même hôte en direct.

1. **Glissez le long de l'hôte** au lieu de cliquer. L'aperçu suit l'hôte — un arc qui s'incurve le long du cercle de compas, un segment posé sur la règle — avec un point à chaque extrémité marquant où il s'ancrera.
2. **Les extrémités s'aimantent sur ce qui existe déjà.** Chaque extrémité préfère, dans l'ordre : un point déjà sur l'hôte, puis un croisement de l'hôte avec une autre géométrie, puis un nouveau point qui glisse le long de lui — et les deux extrémités reçoivent le même traitement. La **première** extrémité (là où vous appuyez) s'aimante exactement comme la seconde (là où vous relâchez), donc un tracé qui commence pile sur un point ou un croisement existant l'affiche honnêtement dès le premier pixel, pas seulement une fois terminé.
3. **Le compas garde son rayon.** Un arc tracé prend le centre du cercle hôte lui-même, donc son rayon *est* le rayon du compas — rien à régler, rien à garder synchronisé. Il s'enroule dans le sens où vous glissez, pas toujours dans le sens court.

Une extrémité que vous **créez** en glissant est un point mobile sur l'hôte — un vrai point modifiable, pas un échafaudage jetable. Elle se masque en place quand vous tracez, se rangeant avec le reste de la construction, mais vous pouvez la révéler depuis le panneau Calques et la faire glisser le long de son hôte pour replacer le tracé plus tard. Une extrémité que vous **réutilisez** — un point ou un croisement existant — reste visible. Un objet tracé est une géométrie ordinaire : il se stylise, se range en calques (se lisant comme **arc tracé** / **droite tracée**) et s'exporte comme n'importe quel arc ou segment, il peut lui-même être marqué, et le sélectionner illumine tout son système hôte, exactement comme une marque.

Un clic et un glissement sont distingués au relâchement, donc un petit tremblement compte quand même comme un clic — et un simple clic ne fait toujours que marquer.

## Les marques sont une géométrie réelle

Une marque n'est pas une annotation spéciale — c'est un **segment** (règle) ou un **arc** (compas) ordinaire et court dont les extrémités suivent l'hôte. Donc une marque **se stylise, se range en calques, s'exporte et se supprime** comme n'importe quel autre segment ou arc, et elle reste en direct sur son hôte : déplacez ce à partir de quoi l'hôte a été construit, et la marque suit.

Dans le panneau Calques, une marque se lit comme **marque droite (segment)** ou **marque d'arc (arc)** pour la distinguer de la géométrie ordinaire.

## Sélectionner une construction

<p align="center">
<a href="../images/fr/diagrams/cs-select-compass.png"><img src="../images/fr/diagrams/cs-select-compass.png" width="41%" alt="Une construction au compas sélectionnée : le cercle hôte retiré est révélé en bleu, ses marques en noir, et l'arc tracé sélectionné en rouge."></a>
&nbsp;&nbsp;&nbsp;
<a href="../images/fr/diagrams/cs-select-ruler.png"><img src="../images/fr/diagrams/cs-select-ruler.png" width="24%" alt="Une construction à la règle sélectionnée : la ligne hôte est révélée en bleu et court de bord à bord, avec le segment tracé sélectionné en rouge et une marque en noir."></a>
</p>

Cliquez sur n'importe quelle pièce d'une construction — une marque, un arc tracé, même l'hôte retiré — et Locus illumine tout le système auquel elle appartient. Le cercle hôte (ou la ligne) est révélé et dessiné en **bleu**, avec les marques et les tracés construits dessus, tandis que la pièce exacte sur laquelle vous avez cliqué est dessinée en **rouge** par-dessus. Cela répond à deux questions d'un coup d'œil : qu'est-ce qui bouge ensemble comme une seule construction, et quelle marque vous tenez réellement.

## Ajouter à un système de compas ou de règle

Pendant qu'une construction est sélectionnée, invoquez à nouveau son outil — **Compas** pour un système de cercle, **Règle** pour un système de ligne — et Locus rouvre ce système au lieu d'en commencer un nouveau : l'hôte retiré réapparaît et vous retombez en mode marquage-et-tracé, libre d'ajouter davantage de marques et d'arcs tracés. Terminez à nouveau pour le ranger.

## Aimanter sur un hôte masqué

Même une fois l'hôte masqué, il reste une **cible d'aimantation en direct** — vous pouvez toujours aimanter de nouveaux points dessus et sur ses croisements. C'est ce qui vous permet de continuer à construire à partir d'une construction que vous avez rangée. (Les objets masqués ordinaires ne s'aimantent pas ; seuls ces hôtes de construction le font, de la même façon que les repères restent aimantables.)

## Ajuster les marques après coup

- **Redimensionner :** sélectionnez une ou plusieurs marques et appuyez sur **Haut / Bas** pour les agrandir ou les rétrécir. **Maj** déplace dix fois plus loin, **Option** un dixième. C'est une seule étape d'annulation.
- **Ajouter d'autres marques :** avec n'importe quelle partie d'un système de marques sélectionnée, invoquez à nouveau l'outil correspondant (Règle pour un système de ligne, Compas pour un cercle) — Locus révèle l'hôte retiré et vous fait retomber en mode marquage au lieu de recommencer de zéro.
- **Sélectionner une marque isole son système :** cliquez sur une marque et tout ce qui est lié — son ancrage, ses marques sœurs, l'hôte et les points de l'hôte — s'estompe pour que vous ne voyiez que cette construction, avec la marque sélectionnée dessinée opaque par-dessus.

La longueur de marque par défaut se règle dans les [Réglages](preferences) — des longueurs distinctes pour les marques de compas et de règle.

> [!CAUTION]
> **À confirmer avec la version**
> C'est une fonctionnalité jeune. Les noms d'outils, le menu sous lequel ils se trouvent, et les touches d'ajustement des marques sont à jour au moment de la rédaction — vérifiez avec votre version si quelque chose ne correspond pas.

## Voir aussi

- [Cercles et arcs](circles-arcs) · [Lignes, demi-droites et segments](lines)
- [Réglages](preferences) — longueur des marques
