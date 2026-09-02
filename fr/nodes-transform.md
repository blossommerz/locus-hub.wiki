<!-- breadcrumb -->
[Accueil](Home) › Transformer

‹ Précédent : [Style de flèche](node-arrow-style) | Suivant : [Déplacer](node-move) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-transform.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Nœuds Transformer</h1>

*La catégorie Transformer de la palette de nœuds.*

Les ajouter depuis **Transformer** dans le menu des nœuds. Chacun renvoie à sa propre page.

<img src="../images/icons/node-move.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Déplacer](node-move)** — copier la géométrie par pas le long d'un vecteur de→vers (n copies) ; le jumeau géométrie-vecteur de Translation XY.

<img src="../images/icons/node-translate-xy.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Translation XY](node-translate-xy)** — copier la géométrie par pas selon un décalage X/Y saisi (n copies), chacune un groupe distinct ; le jumeau numérique de Déplacer.

<img src="../images/icons/node-rotate.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Rotation](node-rotate)** — n copies pivotées de la géométrie autour d'un point central ; ou connecter un Champ de valeurs à Angle pour faire pivoter chaque élément sur place selon l'image (un champ de flux/orientation).

<img src="../images/icons/node-scale.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Échelle](node-scale)** — redimensionner la géométrie par un facteur uniforme autour d'un centre (son propre centroïde si aucun Centre n'est connecté) ; connecter un Champ de valeurs à Échelle pour des demi-teintes par élément pilotées par image.

<img src="../images/icons/node-mirror.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Symétrie](node-mirror)** — refléter la géométrie par rapport à une ligne d'axe passant par Début de l'axe → Fin de l'axe ; Conserver l'original garde l'original à côté de la symétrie.

<img src="../images/icons/node-offset.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Décalage](node-offset)** — décaler la géométrie d'une distance signée ; coin 0 Vif/1 Arrondi/2 Chanfrein/3 Aucun.

<img src="../images/icons/node-fillet.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Congé](node-fillet)** — arrondir les coins avec des arcs tangents d'un rayon donné (coins où deux arêtes droites se rencontrent ; rayon auto-limité pour tenir dans chaque coin).

<img src="../images/icons/node-chamfer.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Chanfrein](node-chamfer)** — biseauter les coins avec des arêtes droites (le cousin droit du Congé) ; Arêtes = segments de biseau par coin (1 = un biseau plat, plus élevé = un arrondi à facettes).

<img src="../images/icons/node-array.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Réseau](node-array)** — copier la géométrie dans une grille Nombre X × Nombre Y à Espacement X / Y.

<img src="../images/icons/node-array-directed.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Réseau : dirigé](node-array-directed)** — réseau maillé le long de deux vecteurs de base ; Vecteur 1/2 comme segment (a→b) ou pointe de point + point de Base (pointe − base) ; pour les réseaux cisaillés / obliques / hexagonaux ; Redresser (0/1/2) l'empêche de pencher.

<img src="../images/icons/node-place.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Placer](node-place)** — apposer une copie d'une géométrie sur chaque point d'une liste ; son Point de base atterrit sur chaque point (centroïde si non connecté).

<img src="../images/icons/node-placevariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[PlaceVariant](node-placevariant)** — apposer un membre d'une Collection sur chaque site, choisi par Index (base 0, cyclique).

<img src="../images/icons/node-rotatevariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[RotateVariant](node-rotatevariant)** — le jumeau rotationnel de PlaceVariant : à chaque site il appose une rosace rotationnelle dont chaque copie est un membre indépendant d'une Collection, pivotée autour de Base.

<img src="../images/icons/node-mirrorvariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[MirrorVariant](node-mirrorvariant)** — le jumeau de réflexion de PlaceVariant : à chaque site une paire réfléchie dont l'original et la réflexion sont chacun un membre indépendant d'une Collection, par rapport à un Axe (Axe A→Axe B).

<img src="../images/icons/node-rotatemirrorvariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[RotateMirrorVariant](node-rotatemirrorvariant)** — le jumeau diédral : à chaque site une rosace rotationnelle réfléchie (kaléidoscope) dont chaque copie est un membre indépendant d'une Collection — chaque emplacement de rotation reçoit la tuile ET sa réflexion.

<img src="../images/icons/node-polar-warp.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Déformation polaire](node-polar-warp)** — enrouler le domaine de la boîte englobante d'une géométrie sur un anneau (rayon intérieur/extérieur) ; son X devient angle (les arêtes se rejoignent sur +Y), son Y devient rayon.
