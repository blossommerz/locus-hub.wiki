<!-- breadcrumb -->
[Home](Home) › Convertir en nœuds

‹ Précédent : [Cuire](bake) | Suivant : [Mode deux fenêtres](two-window) ›

# Relier Modélisation et Nœuds

<!-- /breadcrumb -->

# Convertir en nœuds

*Transformez une construction faite à la main en un graphe de nœuds paramétrique et en direct.*

<p align="center"><a href="../images/fr/diagrams/convert-before-after.png"><img src="../images/fr/diagrams/convert-before-after.png" width="100%" alt="À gauche, la fenêtre de Modélisation : une construction à la main — des points, un cercle de compas discret, et une forme sélectionnée mise en évidence. Une flèche nommée Convertir en nœuds pointe vers la droite, vers la fenêtre de Nœuds : deux nœuds Référence (A et B) et un Curseur alimentent un cluster Macro, dont la sortie va vers un nœud Réaliser."></a></p>

Vous dessinez un motif à la main sur le canevas de Modélisation — des points, des lignes, des cercles, une construction entière. **Convertir en nœuds** prend le ou les objets que vous sélectionnez et les reconstruit *eux* comme un **graphe de nœuds** que vous pouvez piloter avec des curseurs et des points de référence. Tout ce sur quoi votre sélection s'appuie mais que vous n'avez pas sélectionné — les points, lignes ou courbes en amont d'elle — reste en direct sur le canevas et alimente le graphe comme une **référence**. La sélection est la frontière : sélectionnez plus pour convertir plus ; laissez quelque chose non sélectionné et cela reste une entrée en direct. C'est le pendant paramétrique du dessin à la main : esquissez-le une fois, puis répétez-le et variez-le dans le système de nœuds.

## Ce que vous obtenez

<p align="center"><a href="../images/fr/diagrams/convert-anatomy.png"><img src="../images/fr/diagrams/convert-anatomy.png" width="100%" alt="Le graphe de nœuds généré. À gauche, à l'intérieur d'un cadre en pointillés nommé « racines, curseurs et interrupteurs — gardés sur le canevas, pilotent le graphe », deux nœuds Référence (A, B), un Curseur, et un Interrupteur. Ils alimentent un nœud de cluster Macro empilé au milieu (« la construction, empaquetée ») — ses entrées incluent un nombre t venant du Curseur et un booléen « côté » venant de l'Interrupteur — dont la sortie Motif va vers un nœud Réaliser à droite (« un Réaliser par objet sélectionné »)."></a></p>

Le résultat se compose de trois parties :

- **Points racines, curseurs et interrupteurs, gardés à l'extérieur.** Les points libres sur lesquels s'appuie votre construction restent sur le canevas et alimentent le graphe via des **nœuds Référence** — donc faire glisser un point racine sur le canevas pilote tout le graphe en direct. Tout autre élément en amont que vous n'avez pas sélectionné — une ligne ou une courbe sur laquelle la sélection s'appuie — est référencé de la même façon, restant en direct plutôt que d'être reconstruit. Les valeurs libres qui ne sont pas des points (la position d'un point le long d'une courbe, un nombre de divisions, une distance de décalage) arrivent sous forme de **Curseurs** ; et les choix binaires que votre construction a faits — le sens d'un arc, le côté que prend une tangente ou une bissectrice — ressortent sous forme d'**Interrupteurs**. Les deux se trouvent hors du cluster, donc vous pouvez les ajuster ou les basculer à tout moment.
- **La construction, empaquetée en cluster.** Tout ce qui dérive de ces racines — les milieux, tangentes, intersections, booléens, et ainsi de suite — est reconstruit en vrais nœuds et enveloppé dans un seul cluster nommé **Macro**. Ouvrez-le pour voir ou modifier le câblage intérieur ; laissez-le replié pour garder le graphe bien rangé.
- **Un nœud Réaliser par objet sélectionné.** Chaque objet que vous avez choisi obtient son propre nœud **Réaliser** qui le matérialise à nouveau dans le modèle — une correspondance un-à-un claire, chacun nommable individuellement.

Lu de gauche à droite, le graphe est : **points racines (+ curseurs) → le cluster Macro → Réaliser**.

## Votre original reste en place

La construction dessinée à la main n'est pas détruite. Les objets que vous avez convertis sont **masqués** — rangés dans un groupe appelé **Source convertie**, récupérable dès que vous en avez besoin. Tout ce qui est resté une entrée en direct — les points racines, et tout ce qui était en amont que la sélection n'a fait que référencer — reste visible et modifiable sur le canevas, car c'est ce qui pilote le nouveau graphe.

## Fidèle, pas simplement valide

Convertir en nœuds reproduit la **même** construction, pas seulement une qui fonctionne. Il préserve les choix que votre construction a faits — quel croisement une intersection a choisi, le sens de balayage d'un arc, le côté d'une tangente — pour que la géométrie reconstruite atterrisse exactement où l'originale l'a fait.

Il gère toute la gamme des outils de dessin et de construction — points, lignes, demi-droites, cercles, arcs, ellipses, rectangles et carrés, régions et booléens, points mobiles, réflexions, milieux et divisions, tangentes et bissectrices, même les marques et les images de référence. Les annotations comme les cotes et les repères ne font pas partie de la géométrie d'une construction, donc elles sont simplement laissées en place ; et dans le cas rare où quelque chose en amont ne peut toujours pas être reconstruit, Locus vous le dit clairement plutôt que de n'en convertir qu'une partie.

## Notes

- Lancez-le depuis la **palette de commandes** — c'est une commande de la fenêtre de Modélisation.
- En [mode deux fenêtres](two-window), **combinez d'abord les fenêtres** ; Convertir en nœuds construit dans le graphe de nœuds et a besoin des deux fenêtres ensemble pour l'instant.

> **Convertir en nœuds remplace l'ancienne fonctionnalité Macro.** Là où vous définissiez et rejouiez auparavant une macro de construction, vous la convertissez maintenant en un graphe de nœuds en direct — plus flexible, et il se branche directement sur tout ce que le système de nœuds peut faire d'autre.
