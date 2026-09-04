<!-- breadcrumb -->
[Accueil](Home) › Préférences

‹ Précédent : [Versions](versioning) | Suivant : [Thèmes](themes) ›

# Préférences et langue

<!-- /breadcrumb -->

# Préférences

*Régler vos unités de travail, ajuster le tri de la palette de commandes, et garder vos réglages de vue entre les sessions.*

Locus garde un petit ensemble de préférences qui façonnent l'apparence et le comportement de l'application pendant le travail. On y accède depuis **Réglages…** dans le menu de l'application, ou avec **⌘,** (**Ctrl+,** sous Windows).

> [!TIP]
> Réglages sert au *comportement* — unités, pas de déplacement fin, palette de commandes. Pour changer les **couleurs** de l'application, utiliser la boîte de dialogue séparée **Thèmes…** (juste sous Réglages… dans le menu de l'application). Voir [Thèmes](themes).

> [!CAUTION]
> **À confirmer avec la version**
> Le système de préférences est encore en construction. La liste des réglages devrait s'étoffer — confirmer les options exactes avec la version que vous utilisez.

## Réglages est organisé en sections

La boîte de dialogue Réglages regroupe ses lignes en sections nommées, listées sur le côté gauche — cliquez sur l'une d'elles pour ne voir que ses lignes, si bien que rien sur cette page n'est un long défilement :

- **Général** — langue, unités de travail, intervalle d'enregistrement automatique
- **Interface** — style du curseur, info-bulles, descriptions de commandes, numéros de sélection
- **Dessin** — pas de déplacement fin, plafond de tri des commandes, longueurs de marques, masquage automatique des points, racines des objets verrouillés
- **Export** — export SVG/DXF en traits fins
- **Vidéo** — mode d'enregistrement vidéo, visualiseur de souris

Réglages se souvient de la dernière section ouverte, sur cette machine. Tout ce qui suit est regroupé de la même façon ; le titre de chaque réglage indique sa section.

## Unités de travail *(Général)*

La géométrie dans Locus est toujours stockée en millimètres, mais vous choisissez les unités que vous *voyez et tapez*. Choisir parmi :

- Millimètres
- Pouces
- Pieds
- Mètres

Changer l'unité de travail ne fait que **relabelliser** les nombres dans les champs X/Y du panneau Calques — cela ne remet jamais votre géométrie à l'échelle. Un cercle qui mesure 25,4 mm se lit simplement comme 1,0 po quand on passe aux pouces. Le changement s'applique en direct : le panneau se relabellise sur place, sans rechargement.

La même unité pilote aussi le pas de déplacement fin aux touches fléchées (voir plus bas), donc un pas par défaut de 0,1 se lit comme 0,1 mm en millimètres et s'adapte naturellement si vous changez d'unité.

### Le graphe de nœuds est toujours en millimètres

L'unité de travail ne relabellise que le côté **Modélisation**. Le graphe de nœuds ne la suit pas — **les entrées numériques des nœuds sont toujours en millimètres**, quelle que soit votre unité de travail. Rien côté nœuds n'est conscient des unités, parce que les nombres d'un nœud ne sont pas tous des longueurs : Nombre X et Espacement X se trouvent côte à côte, et Graine, Index et Angle ne sont pas du tout des longueurs. Il n'y a pas d'unité unique sensée avec laquelle les relabelliser, donc ils restent en mm.

C'est très bien tant que vous travaillez en mm. Mais dès que votre unité de travail *n'est pas* mm, les deux panneaux montrent des nombres qui se ressemblent mais signifient des choses différentes — un `25` dans le panneau Calques vaut 25 pouces, tandis qu'un `25` sur un nœud vaut 25 millimètres. Locus le signale donc clairement : une bande d'avertissement apparaît en haut du panneau de nœuds, juste sous sa barre d'icônes, indiquant

> ⚠ Les valeurs des nœuds sont en Millimètres — l'unité de travail est Pouces

dessinée dans le Surlignage de sélection de votre thème pour qu'elle soit difficile à manquer. Elle n'est là que tant que l'unité de travail n'est pas mm — repasser en millimètres la fait disparaître d'elle-même. On peut aussi la fermer avec le **×** sur la bande ; elle reste fermée pour le reste de cette session de l'application (fermer et rouvrir la fenêtre de nœuds ne la ramène pas), et se réarme à un vrai redémarrage ou la prochaine fois qu'on quitte le mm.

## Numéros de sélection *(Interface)*

Activé par défaut. Sélectionnez deux objets ou plus et Locus dessine un petit badge sur chacun — 0, 1, 2, … — dans l'ordre où vous les avez choisis. C'est le même ordre qu'utilisent le nœud **Élément à l'index** et les opérandes des opérations booléennes, donc vous voyez d'un coup d'œil quel objet sélectionné est lequel sans avoir à deviner.

Désactivez-le dans Réglages si vous préférez garder le canevas propre de badges — cela ne change rien à la façon dont l'ordre de sélection fonctionne, seulement à si vous le voyez.

## Pas de déplacement fin *(Dessin)*

Quand le panneau de modélisation est actif et qu'on ne saisit rien dans un champ, les touches fléchées déplacent les points libres sélectionnés d'un petit pas. Maintenir **Maj** pour se déplacer dix fois plus loin. Le pas de base se règle dans les Réglages, exprimé dans votre unité de travail actuelle (par défaut 0,1).

## Intervalle d'enregistrement automatique *(Général)*

À quelle fréquence Locus écrit un **instantané de récupération** en arrière-plan de votre travail, en secondes — **120 par défaut**. L'instantané est un filet de sécurité pris de côté ; il ne touche jamais votre fichier `.locus` enregistré, et si l'application se ferme de façon inattendue, le prochain lancement propose de restaurer le travail récupéré. Voir [Enregistrement et ouverture](save-open) pour le tableau complet.

L'enregistrement automatique est une **fonctionnalité sous licence** — l'intervalle s'applique quand votre copie de Locus est sous licence.

## Longueur des marques *(Dessin)*

Deux réglages, en millimètres, fixent la longueur par défaut des marques que déposent les outils [Compas et Règle](compass-straightedge) — un pour les marques de **compas** (arc) et un pour les marques de **règle** (ligne). Ce n'est que la longueur de départ ; on peut redimensionner n'importe quelle marque ensuite avec les flèches Haut/Bas.

## Plafond de tri des commandes *(Dessin)*

La palette de commandes apprend quelles commandes vous utilisez le plus et les fait remonter vers le haut. Laissé sans limite, une commande qu'on a exécutée des dizaines de fois pourrait rester épinglée en haut pour toujours — même après avoir changé de mode de travail.

Le **plafond de tri des commandes** limite à quel point l'historique d'une seule commande peut peser dans ce tri. Une fois qu'une commande atteint le plafond, les utilisations supplémentaires cessent de la faire monter davantage, donc le classement reste réactif à ce que vous faites maintenant.

- Plafond par défaut : 10
- Minimum : 1
- Les changements s'enregistrent en direct

Si vous aviez une commande avec un compte historique très élevé d'avant, le plafond s'applique aussi à la lecture — donc elle ne restera pas bloquée en haut après un changement de mode.

## Masquer les points automatiquement *(Dessin)*

Désactivé par défaut. Quand activé, les points qu'une opération *crée comme sous-produit* — les points supplémentaires qui s'accumulent en dessinant des courbes — sont masqués dès que l'opération se termine, pour garder une construction chargée lisible. Ils ne sont ni déplacés ni groupés : ils restent exactement où ils sont, continuent de se résoudre et de s'aimanter, gardent leur ligne dans Calques, et reviennent depuis leur propre interrupteur œil.

Trois règles l'empêchent de masquer quoi que ce soit que vous vouliez garder :

- Les points déjà présents avant l'opération ne sont jamais touchés.
- Un point créé dont dépend quelque chose *en dehors* de l'opération reste visible — il fait maintenant partie du dessin, pas de l'échafaudage.
- Un simple **point libre** — l'outil Point, et seulement l'outil Point — est laissé tranquille, puisque le placer *est* toute l'action. Un point **Milieu** ou **Intersection**, en revanche, se masque même quand c'est la seule chose que l'opération a créée : ce sont des aides à la construction, pas le dessin lui-même. Voir [Points](points#auto-hide).

## Affichage de la grille et des axes

Locus se souvient de vos réglages de vue — comme le fait que la grille et les axes soient affichés, comme le fait que la grille, les axes et les étiquettes de points soient affichés — pour que votre espace de travail revienne comme vous l'avez laissé entre les sessions.

## Vidéo

Désactivé par défaut. Activez le **mode d'enregistrement vidéo** et Locus superpose une petite **puce de touche** — capuchons de touche plus nom de la commande — près du bas de la fenêtre chaque fois que vous appuyez sur un raccourci avec modificateur, pour l'enregistrement de captures d'écran vidéo et de tutoriels. C'est une superposition passive : elle n'intercepte jamais la frappe, donc l'application se comporte de façon identique qu'elle soit activée ou non. Voir [Raccourcis clavier](shortcuts#keystroke-overlay-video-recording-mode) pour voir à quoi cela ressemble.

Un second interrupteur, **Visualiseur de souris complet**, n'a d'importance que pendant que le mode d'enregistrement vidéo est activé : il épingle un indicateur de bouton de souris en bas de la fenêtre à côté des puces de touche. Désactivez-le et le défilement affiche à la place une petite icône de molette au niveau du curseur, et les puces de touche redescendent pour prendre sa place.

> [!TIP]
> La plupart des préférences s'appliquent au moment où vous les changez. La seule exception est la langue, qui recharge la fenêtre pour que chaque menu et étiquette se reconstruise — voir [Langue et internationalisation](internationalization).
