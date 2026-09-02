<!-- breadcrumb -->
[Home](Home) › Votre premier motif

‹ Précédent : [Visite de l'interface](interface-tour) | Suivant : [Notions de base du canevas](canvas) ›

# Premiers pas

<!-- /breadcrumb -->

# Votre premier motif

*Une courte visite guidée pratique — construire une petite construction, puis la piloter depuis le graphe de nœuds.*

Cette visite guidée en deux parties construit une petite construction à la main puis l'envoie dans le graphe de nœuds. Elle suppose un document vierge tout neuf, et la précision n'a pas encore d'importance — le but est de sentir comment les pièces se connectent.

## Partie 1 : votre première construction

La partie 1 montre les deux idées qui font fonctionner Locus : la géométrie reste **associative** — elle se met à jour dès que ses entrées bougent — et un point peut être **épinglé à une courbe** pour glisser le long d'elle.

### Dessiner deux points

<p align="center"><a href="../images/first-pattern/two-points.png"><img src="../images/first-pattern/two-points.png" width="100%" alt="Deux points libres, A et B, sur le canevas"></a></p>

Choisir **Dessiner ▸ Point** et cliquer deux fois sur le canevas pour déposer deux points. Puis appuyer sur **Échap**.

> [!IMPORTANT]
> **Appuyer sur Échap entre les commandes.** Échap fait deux choses : elle termine l'outil en cours, *et* elle efface la sélection actuelle. Cette deuxième partie compte — la plupart des commandes de Locus récupèrent toute géométrie déjà sélectionnée et l'utilisent comme entrée si elles le peuvent, donc une sélection oubliée peut discrètement alimenter la commande suivante et changer ce qu'elle fait. Appuyer d'abord sur **Échap** donne à chaque commande une ardoise propre. Prendre l'habitude maintenant : **commande → Échap → commande suivante.**

### Dessiner le cercle

<p align="center"><a href="../images/first-pattern/circle.png"><img src="../images/first-pattern/circle.png" width="100%" alt="Un cercle construit à partir des deux points — A au centre, B sur le bord"></a></p>

Choisir **Dessiner ▸ Cercle : centre + point**. Cliquer sur le premier point pour définir le centre, puis sur le second point pour définir le rayon — un cercle apparaît, passant par ce second point. Puis appuyer sur **Échap**.

### Voir que ça reste connecté

Attraper l'un ou l'autre point et le déplacer. Le cercle suit — glisser le centre et tout le cercle se déplace ; glisser le point extérieur et le cercle grandit ou rétrécit. C'est l'**associativité** : le cercle se souvient qu'il est défini par ces deux points, donc il se met à jour dès qu'ils changent.

### Épingler un point sur le cercle

<p align="center"><a href="../images/first-pattern/glider.png"><img src="../images/first-pattern/glider.png" width="100%" alt="Un segment du point mobile C sur le cercle jusqu'au point B"></a></p>

1. Appuyer sur **Échap** pour effacer toute sélection, puis choisir **Dessiner ▸ Segment**.
2. Cliquer sur le point qui se trouve **sur** le cercle, puis cliquer **n'importe où le long du cercle lui-même** pour l'extrémité éloignée du segment. Comme ce second clic atterrit sur le cercle, Locus lie le nouveau point à lui — un **point mobile** — et dessine un segment entre les deux points. Puis appuyer sur **Échap**.

### Voir que le point mobile reste verrouillé

Attraper le nouveau point et le déplacer. Au lieu de bouger librement, il **glisse le long du cercle** — il est verrouillé à cette courbe, pas à un endroit fixe dans l'espace.

Maintenant, glisser à nouveau le point extérieur d'origine pour redimensionner le cercle. Le point mobile reste sur le cercle à mesure qu'il change de taille — il est attaché à la courbe, donc il voyage partout où la courbe va.

C'est toute l'idée en un petit croquis : chaque objet se souvient de ce qui le définit, et un point peut chevaucher une courbe où qu'elle mène.

## Partie 2 : utiliser sa géométrie dans les nœuds

La partie 1 est restée dans la fenêtre de Modélisation. La partie 2 envoie cette géométrie dans la fenêtre de Nœuds, où on peut la répéter et la transformer — et elle reste entièrement connectée à la construction dessinée.

### Envoyer la géométrie dans le graphe de nœuds

<a href="../images/first-pattern/reference.png"><img src="../images/first-pattern/reference.png" width="100%" alt="Le segment s1 et le point A référencés dans la fenêtre de Nœuds comme deux nœuds Référence (encochés sur la gauche)"></a>

1. Appuyer sur **Échap** pour effacer la sélection. Puis **Maj-clic** sur le **point central** du cercle et sur le **segment** dessiné, pour que les deux soient sélectionnés.
2. Choisir **Édition ▸ Référencer dans les nœuds**. Deux nœuds apparaissent dans la fenêtre de Nœuds, un pour chaque objet. Chacun porte une petite **encoche sur son bord gauche** — la marque qu'il vient de la fenêtre de Modélisation. (Ce sont des nœuds **[Référence](reference)** : des pointeurs en direct vers la construction.)

> [!TIP]
> Cliquer sur un nœud Référence dans la fenêtre de Nœuds et son objet s'allume dans la fenêtre de Modélisation — un moyen rapide de savoir vers quel objet de construction pointe un nœud d'entrée.

### La faire pivoter dans le graphe de nœuds

<a href="../images/first-pattern/rotate.png"><img src="../images/first-pattern/rotate.png" width="100%" alt="Le nœud Rotation câblé au segment s1 (Géométrie) et au point A (Centre), Angle 45 — le modèle montre le segment original et une copie pivotée"></a>

1. Cliquer dans la fenêtre de Nœuds, puis choisir **Transformer ▸ Rotation** pour déposer un nœud Rotation.
2. Glisser depuis le connecteur **géométrie** du nœud du segment vers le connecteur **géométrie** du nœud Rotation. Puis glisser le nœud du **point central** vers le connecteur **centre** du nœud Rotation.
3. Rotation fait tourner le segment autour de ce point central — d'un **angle** donné, répété un certain nombre de fois — sa valeur **Répéter**.

> [!NOTE]
> **Dans quel sens est-ce positif ?** Un **angle positif tourne dans le sens horaire**, et un **angle négatif tourne dans le sens antihoraire** — l'inverse du sens antihoraire auquel on peut être habitué depuis les cours de maths.

### Voir ce que fait un nœud

Cliquer sur le nœud **Rotation**. Son résultat s'allume dans la fenêtre de Modélisation, pour voir les copies pivotées. Double-cliquer sur le nœud pour changer sa valeur d'**angle** et de **Répéter**, et regarder la mise en évidence se mettre à jour au fur et à mesure.

Cliquer en dehors du nœud et la mise en évidence disparaît. C'est la règle générale : **sélectionner n'importe quel nœud à tout moment pour prévisualiser sa sortie**, mise en évidence dans le modèle — c'est ainsi qu'on vérifie ce que chaque étape produit.

### Garder l'aperçu à l'écran

<a href="../images/first-pattern/preview.png"><img src="../images/first-pattern/preview.png" width="100%" alt="La sortie Géométrie du nœud Rotation câblée dans un nœud Aperçu, gardant le résultat à l'écran"></a>

1. Pour garder un résultat visible même quand rien n'est sélectionné, choisir **Affichage ▸ Aperçu** pour ajouter un nœud Aperçu.
2. Brancher la géométrie sortant de **Rotation** dans le nœud **Aperçu**. Les copies pivotées restent maintenant affichées seules dans la fenêtre de Modélisation.

### Tout reste en direct

Retourner à la fenêtre de Modélisation et glisser l'un des points. Le cercle se redimensionne, le segment et son point mobile suivent, et les copies pivotées se mettent à jour en même temps qu'eux — toute la chaîne reste connectée, depuis le premier point placé jusqu'au bout du graphe de nœuds.

## Partie 3 : rendre les changements interactifs avec des curseurs

<a href="../images/first-pattern/slider.png"><img src="../images/first-pattern/slider.png" width="100%" alt="Le Curseur réglé sur Valeur 3, Min 1, Max 10, Pas 1, câblé dans le connecteur Répéter du nœud Rotation — le modèle montre trois lignes en éventail depuis C"></a>

En ce moment, la valeur **Répéter** du nœud Rotation est un nombre fixe qu'on modifie à la main. Un **Curseur** en fait un contrôle qu'on peut glisser — et comme toute la chaîne est en direct, le motif répond au fur et à mesure qu'on le déplace.

1. Retour dans la fenêtre de Nœuds, choisir **Entrée ▸ Curseur** pour déposer un nœud Curseur.
2. Double-cliquer sur le nombre du curseur pour ouvrir sa configuration, et régler **Valeur 3, Min 1, Max 10, Pas 1** — un curseur à nombres entiers de 1 à 10, réglé sur 3.
3. Double-cliquer sur le nœud Rotation et régler son **angle** sur **10°**.
4. Glisser depuis la sortie du curseur vers le connecteur **Répéter** du nœud Rotation.
5. Maintenant glisser le curseur. Le nombre de copies pivotées change en temps réel — regarder les copies apparaître et disparaître dans l'Aperçu en le déplaçant.

Tout ce qui est en amont s'applique toujours : déplacer un point dans la fenêtre de Modélisation et les copies pivotent à nouveau autour de lui ; glisser la valeur et le nombre change avec elle — la construction, le graphe de nœuds et le curseur ne forment qu'un seul système connecté.

## Partie 4 : la vraie programmation dans le système de nœuds

<a href="../images/first-pattern/program.png"><img src="../images/first-pattern/program.png" width="100%" alt="Le Curseur (8) alimentant un nœud Calcul qui calcule 360 ÷ 8 = 45° dans l'angle de Rotation, avec huit lignes formant une étoile régulière dans le modèle"></a>

Le curseur définit combien de copies on obtient — mais à la plupart des valeurs, ces copies ne remplissent pas régulièrement le cercle. Corrigeons cela avec un peu d'arithmétique, et transformons le tout en un petit programme.

L'idée : un cercle fait **360°**. Diviser 360 par le nombre de lignes qu'on a et on obtient l'angle exact que chaque ligne doit tourner pour atterrir régulièrement tout autour. Huit lignes → 45° chacune ; douze lignes → 30° chacune. Le graphe de nœuds peut faire ce calcul, en direct.

1. Dans la fenêtre de Nœuds, choisir **Données ▸ Calcul** pour déposer un nœud Calcul.
2. Régler son **premier nombre sur 360**, et régler son opération sur **Diviser**.
3. Glisser le **Curseur** vers le **second nombre** du nœud Calcul — le graphe de nœuds calcule maintenant 360 ÷ (curseur).
4. Régler le curseur sur **8**, puis survoler la sortie du nœud Calcul pour vérifier : diviser le cercle en 8 parties donne **45°** chacune.
5. Glisser la sortie du nœud Calcul vers le connecteur **angle** du nœud Rotation.

Maintenant l'angle n'est plus un nombre fixe — il est *calculé* à partir du même curseur qui définit le nombre de copies. Glisser le curseur et le cercle reste régulièrement rempli de lignes à chaque valeur : plus de lignes signifie un angle plus petit, moins de lignes un angle plus large, remplissant toujours les 360° complets.

> [!TIP]
> Si les numéros d'élément sur le canevas gênent, désactiver l'option **Nombres** sur le nœud Aperçu.

Pour le plaisir, retourner à la fenêtre de Modélisation et déplacer l'un des points d'origine. Tout l'éventail de lignes suit le changement — la construction, l'arithmétique et le curseur ne forment qu'un seul système connecté.

**Félicitations — vous venez d'écrire un programme.** Une relation a été décrite — *les copies doivent toujours remplir le cercle, quel que soit le nombre* — câblée une fois, et elle tient maintenant peu importe ce qu'on change. C'est ça, construire dans le graphe de nœuds : non pas dessiner un résultat, mais décrire comment le résultat doit se comporter.

## Partie 5 : boucler le circuit

L'éventail de lignes a l'air terminé — mais essayer de cliquer sur l'une des copies pivotées dans la fenêtre de Modélisation. Impossible. Elles glissent devant le curseur. Ces copies sont des **fantômes** : un aperçu en direct de ce que produit le nœud Rotation, pas une géométrie réelle qu'on peut attraper, mesurer ou sur laquelle construire. Pour les faire entrer dans le modèle pour de bon, il faut les **Réaliser**.

<a href="../images/first-pattern/realize.png"><img src="../images/first-pattern/realize.png" width="100%" alt="La sortie du nœud Rotation câblée dans un nœud Réaliser, avec un nouveau groupe de huit segments pleins apparaissant dans la vue du modèle"></a>

1. Dans la fenêtre de Nœuds, **supprimer le nœud Aperçu** — il est sur le point d'être remplacé par quelque chose qui fait de la vraie géométrie.
2. Choisir **Affichage ▸ Réaliser** pour déposer un nœud **Réaliser**.
3. Glisser la sortie du nœud Rotation dans le nœud Réaliser, et regarder la fenêtre de Modélisation : un **nouveau groupe de géométrie** apparaît — plein cette fois, pas fantôme.

Retourner maintenant à la fenêtre de Modélisation et cliquer sur l'une de ces lignes. Elle se sélectionne, et la **piste de mise en évidence** s'allume pour montrer d'où elle vient : le groupe s'illumine, et dans la fenêtre de Nœuds le nœud Réaliser qui l'a créée s'illumine aussi. Sélectionner le **nœud Réaliser** et *toute* la géométrie réalisée s'illumine d'un coup — nœud et géométrie sont deux bouts de la même chose.

### Construire sur de la géométrie réalisée

Comme les lignes réalisées sont de vrais objets, on peut construire dessus — dessiner un cercle centré sur l'une d'elles, épingler un point sur une autre — et ces nouveaux objets restent épinglés, suivant la géométrie réalisée à mesure que la construction change en amont.

<a href="../images/first-pattern/realize-build.png"><img src="../images/first-pattern/realize-build.png" width="100%" alt="Un nouveau cercle construit par-dessus la géométrie réalisée, restant épinglé à elle"></a>

> [!CAUTION]
> Ne pas trop s'appuyer là-dessus pour l'instant. La géométrie réalisée est **refaite à chaque fois que le nombre change** — donc tout ce qui a été construit par-dessus peut être reconstruit sous les pieds, donnant des résultats inattendus en glissant le curseur. Voir ceci comme un aperçu de ce qui est possible avec plus d'expérience, pas comme une fondation pour construire un motif fini aujourd'hui.

Le circuit a maintenant été bouclé au complet : une construction dans la fenêtre de Modélisation, envoyée dans le graphe de nœuds, pivotée, pilotée par un curseur, façonnée par un peu d'arithmétique, et ramenée dans le modèle comme géométrie réelle. C'est Locus Studio de bout en bout.

## Voir aussi

- [Communauté et assistance](community) — poser des questions, partager son travail et obtenir une licence.
