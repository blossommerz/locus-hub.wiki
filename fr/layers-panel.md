<!-- breadcrumb -->
[Accueil](Home) › Le panneau Calques

‹ Précédent : [Images de référence](reference-images) | Suivant : [Fichier](menu-file) ›

# Calques

<!-- /breadcrumb -->

# Le panneau Calques

*La liste continue de tout ce qui compose votre construction — parcourir, sélectionner, grouper, styliser, renommer, réordonner, verrouiller, masquer et redéfinir.*

Le panneau Calques est la liste continue de tout ce que vous avez dessiné — points, segments, cercles, arcs, régions, et les groupes qui les organisent. Il reflète votre canevas : cliquez sur une ligne pour sélectionner cet objet sur le canevas, et cliquez sur un objet du canevas pour illuminer sa ligne. La sélection fonctionne dans les deux sens, si bien que le panneau est le moyen d'atteindre les éléments petits, empilés, ou nichés dans un groupe.

Toute ligne qui contient d'autres éléments affiche un chevron de développement — développez une région pour voir ses arêtes de contour, un cercle pour voir ses points définissants, ou un groupe pour voir son contenu.

## Lire une ligne

<a href="../images/layers-panel/anatomy.png"><img src="../images/layers-panel/anatomy.png" width="100%" alt="Anatomie du panneau Calques : une section NŒUDS listant les sorties du graphe de nœuds en aperçu (interrupteur de visibilité seulement — pas de type, de verrou ni de style), puis l'arborescence MODÈLE — Groupe 1 contenant le cercle c1 développé sur ses points définissants liés CENTRE→A et RAYON→B (puces de rôle dorées, flèche coudée, nom lié en italique), les points libres A et B, et un Groupe 2 verrouillé avec c2 et Segment 1 ; une bande STYLE en bas. Les repères numérotés 1 à 13 renvoient à une légende couvrant le champ de recherche, les en-têtes de section NŒUDS et MODÈLE, les chevrons de développement, l'icône de type / le nom / l'étiquette, la puce de rôle réassignable, le verrou, la visibilité, la bande de style, le fil de sélection, et la co-sélection liée."></a>

Chaque ligne condense beaucoup d'informations. De gauche à droite : un **chevron de développement** (uniquement quand l'objet est construit à partir d'autres), une **icône de type**, le **nom** de l'objet, et — vers la droite — une **étiquette de type** en toutes lettres : *point*, *ligne*, *cercle*, *perpendiculaire*, etc. Entre l'étiquette et le bord droit se trouvent les commandes **verrou** et **œil** de l'objet. Un coup d'œil à la liste vous dit ce qu'est chaque objet et comment il se rattache au reste. Les points libres que vous avez placés vous-même se trouvent au niveau supérieur sous un nom simple comme **A** ou **B**.

Développez un objet et ses lignes révèlent les **objets dont il dépend** — ses sources — chacune étiquetée par une **puce de rôle** dorée nommant le rôle qu'elle joue. Un cercle liste ses points **CENTRE** et **RAYON** ; une ligne ses deux points ; une perpendiculaire sa ligne de **BASE** et le point par lequel elle passe (**PAR**). C'est aussi ici que vous rebranchez une définition (voir [Redéfinir la source d'un objet](#redefining-an-objects-source), plus bas).

### Références liées — la flèche et le nom en italique

Quand l'une de ces lignes enfants est un **lien vers un objet qui vit ailleurs** dans la liste — un pointeur, pas une copie séparée — elle est dessinée avec une petite **flèche coudée** et son nom en *italique*. Sur l'image, le **RAYON** du cercle est le point **B** qui se trouve aussi seul près du bas de la liste ; le **B** en italique sous RAYON pointe vers ce même objet. Modifiez l'objet partagé une fois et chaque référence en italique le suit. En revanche, la **ligne d'origine** propre d'un objet — là où il est réellement défini — affiche son nom en romain (non italique).

### Changer la forme d'une ligne

Un objet de type ligne porte une puce **LIGNE** près de son étiquette de type. Cliquez dessus pour changer la forme de la ligne — par exemple d'une **Ligne** complète vers une **Demi-droite** — et inversement. Le changement est en direct, donc tout ce qui est construit sur cette ligne se met à jour en conséquence.

## Trouver des objets par nom

Un champ de recherche se trouve en haut du panneau. Tapez-y et la liste se filtre en direct aux objets dont le nom contient ce que vous avez tapé — la casse n'a pas d'importance. Les correspondances sont surlignées et leurs groupes parents restent visibles pour le contexte, afin que vous puissiez voir où se trouve chaque résultat dans l'arborescence. Les correspondances enfouies remontent même si leur groupe était réduit, et l'arborescence se restaure quand vous effacez la recherche. Un compteur indique combien d'objets correspondent, et un bouton × efface le champ.

> [!TIP]
> Appuyez sur Entrée pour sélectionner d'un coup toutes les correspondances actuelles sur le canevas. Maintenez ⌘ (ou Ctrl) et appuyez sur Entrée pour ajouter les correspondances à ce que vous avez déjà sélectionné.

### Révéler ce qui est sélectionné

Cela fonctionne aussi dans l'autre sens : sélectionnez un objet **sur le canevas** et le panneau Calques défile jusqu'à sa ligne et la révèle — en développant tout groupe réduit dans lequel il se trouve — pour que vous puissiez passer directement d'une forme à l'écran à sa place dans l'arborescence.

## Grouper

Grouper range le panneau sans changer la géométrie — un groupe n'est qu'un dossier. Sélectionnez les objets à rassembler et appuyez sur ⌘G. Pour défaire un groupe, sélectionnez-le et appuyez sur ⇧⌘G ; ses membres reprennent leur place et rien n'est perdu. Vous pouvez aussi réorganiser l'appartenance en faisant glisser des lignes : déposez une ligne sur un groupe pour l'y classer, ou faites-la glisser jusqu'au niveau supérieur pour l'en retirer.

### Héritage de groupe

Les groupes décident aussi où atterrissent les *nouveaux* objets. Quand vous sélectionnez un élément dans un groupe puis démarrez un outil de dessin, ce que vous créez rejoint ce même groupe au lieu d'apparaître au niveau supérieur. Ce qui compte, c'est la sélection au moment où vous choisissez l'outil — sélectionnez une forme dans un groupe, choisissez l'outil Cercle, puis placez un cercle, et le cercle rejoint le groupe. Si les objets sélectionnés vivent dans des groupes différents, le nouvel objet atterrit dans le groupe le plus proche qui les contient tous ; s'ils ne partagent aucun groupe, il reste au niveau supérieur.

> [!TIP]
> Si vous voulez un nouvel objet au niveau supérieur, cliquez sur un espace vide pour effacer votre sélection avant d'armer l'outil.

## Ordonner et déplacer les éléments

Faites glisser une ligne pour la déplacer — et si vous avez sélectionné plusieurs lignes, toute la sélection voyage ensemble. Pendant le glissement, des lignes de dépôt montrent exactement où les éléments atterriront : avant ou après une ligne, ou dans un groupe. Vous pouvez déposer des éléments dans un emplacement précis à l'intérieur d'un groupe ouvert, ou les faire glisser jusqu'au niveau supérieur.

L'ordre de cette liste est aussi l'**ordre de dessin** : un élément plus haut dans la pile recouvre ceux du dessous, aussi bien son remplissage que son contour. Réordonner est le moyen de contrôler ce qui recouvre quoi.

## Style

Sélectionnez un ou plusieurs objets et utilisez la bande de style en bas du panneau pour définir leur apparence :

- **Remplissage** — la couleur intérieure d'une forme fermée. Cliquez sur la pastille pour ouvrir le sélecteur de couleur (roue teinte-saturation, luminosité, RGB, HSL, alpha et hex — tous liés).
- **Contour** — la couleur du trait. Les lignes, demi-droites, et même les points peuvent prendre une couleur de contour, pas seulement les formes fermées.
- **Épaisseur du contour** — l'épaisseur du trait. Réglez-la à zéro pour n'avoir aucun contour.
- **Alpha** — la transparence, appliquée littéralement : totalement opaque en haut de la plage, transparente à mesure que vous la baissez.

Un dossier de groupe peut porter son propre style. Stylez un groupe et cela s'applique à tous les membres actuels — et tout ce qui rejoint le groupe plus tard hérite automatiquement de cette apparence.

### Lignes pointillées

Les contours peuvent être en pointillés. La commande **Pointillés** propose des préréglages — Continu, Tirets, Points, Tiret-point — plus une option Personnalisé où vous définissez vos propres longueurs de tiret et d'espace en millimètres. Deux choses à savoir : les longueurs de tiret sont des millimètres absolus (elles ne s'adaptent pas à l'épaisseur du contour), et les pointillés sont purement visuels. Ils s'exportent proprement en SVG, mais n'affectent jamais la géométrie — les intersections, les remplissages et l'aimantation lisent toujours la courbe pleine sous-jacente.

> [!NOTE]
> Les objets générés par le graphe de nœuds sont en lecture seule ici — la bande de style les affiche tels que stylés par leur nœud. Changez leur apparence au niveau du nœud qui les a créés.

## Renommer

Double-cliquez sur une ligne pour la renommer. Si cet objet est référencé ailleurs — par exemple par un nœud qui pointe vers lui — le nom se met aussi à jour là-bas.

## Masquage et visibilité

Chaque ligne dispose d'une commande œil pour masquer ou afficher l'objet. Vous pouvez aussi masquer la sélection actuelle depuis le menu Édition ou avec ⌘3 ; ramenez les objets masqués depuis l'œil du panneau.

Masquer un groupe masque tout son contenu sur le canevas — mais sans changer le réglage d'affichage/masquage propre à chaque membre. Donc quand vous réaffichez le groupe, exactement ce qui était visible avant revient, y compris tout élément que vous aviez masqué individuellement au préalable. Si un membre est réglé sur visible mais que son groupe est masqué, son œil apparaît atténué — un rappel qu'un parent masqué le supprime actuellement.

## Verrouiller des objets

Chaque objet dispose d'un cadenas, juste à gauche de son œil. Cliquez dessus pour verrouiller l'objet : un objet verrouillé ne peut pas être déplacé, décalé aux touches fléchées, modifié ou supprimé. Il devient aussi hors de portée sur le canevas — cliquer dessus, faire glisser un cadre de sélection dessus, et Tout sélectionner l'ignorent tous, de sorte qu'il ne se retrouve jamais pris dans une modification par accident. Un arceau ouvert signifie déverrouillé ; un arceau fermé signifie verrouillé. Le verrouillage est pratique pour un cadre d'arrière-plan ou une forme de référence sur laquelle vous voulez construire sans la déplacer par mégarde. Si vous avez sélectionné plusieurs objets, cliquer sur un cadenas verrouille ou déverrouille toute la sélection.

Comme un objet verrouillé ne peut pas être cliqué sur le canevas, son cadenas ici dans le panneau Calques est le moyen d'y revenir — cliquez sur l'arceau fermé de sa ligne pour le déverrouiller. Si vous avez verrouillé quelque chose et perdu la possibilité de l'attraper à l'écran, trouvez sa ligne et désactivez le verrou.

> [!NOTE]
> Les objets appartenant au graphe de nœuds n'ont pas de cadenas — c'est le graphe de nœuds qui les contrôle.

## Développer et réduire les groupes

Toute ligne qui contient d'autres éléments — un groupe, une région, un résultat booléen — affiche un chevron de développement. Il pointe vers la droite quand la ligne est réduite et pivote vers le bas quand elle est ouverte. Cliquez sur le chevron pour ouvrir ou fermer ce seul niveau. Pour ouvrir un groupe et tout ce qui y est imbriqué en un seul geste, maintenez Option en cliquant.

## Redéfinir la source d'un objet

Certains objets peuvent changer la façon dont ils sont définis. Développez un objet et vous verrez ses références définissantes — les points de départ et d'arrivée d'un segment, le point centre et le point rayon d'un cercle, les deux objets source d'une intersection. Double-cliquez sur l'une de ces lignes de référence, puis cliquez sur un point ou un objet différent, et la définition bascule vers la nouvelle source. La géométrie et tout ce qui est construit dessus se met à jour immédiatement, en une seule étape d'annulation.

Quelques objets sont « à double forme » — ils peuvent être définis de plus d'une façon et basculer entre elles. C'est pourquoi une forme reste vivante : changez ce vers quoi elle pointe, et elle suit.

> [!CAUTION]
> **Vérifier avec la build**
> Les lignes de référence modifiables dépendent de l'objet et de la façon dont il a été créé. Les objets appartenant au graphe de nœuds n'exposent pas de références modifiables ici.
