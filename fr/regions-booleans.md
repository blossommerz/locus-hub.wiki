<!-- breadcrumb -->
[Accueil](Home) › Régions et booléens

‹ Précédent : [Duplication, détachement et appartenance](duplicate-detach) | Suivant : [Nettoyer](cleanup) ›

# Modélisation — Édition

<!-- /breadcrumb -->

# Régions et booléens

*Transformer des courbes en régions remplies et les combiner avec des union, intersection et différence exactes.*

Une région est une forme fermée et remplie — le bloc de construction qu'on unit, soustrait et décale pour composer un motif. Locus garde les régions exactes : quand une limite est courbe, elle reste un vrai arc, pas une approximation en morceaux.

## Construire une région

Il y a trois façons d'en faire une.

- **À partir de points.** Choisir trois points ou plus et Locus remplit le polygone qu'ils enferment. Si un coin a deux points réels ou plus empilés au même endroit, un sélecteur apparaît pour que vous choisissiez lequel est ce coin — la même désambiguïsation utilisée ailleurs pour une pile de points coïncidents (voir [Points](points#picking-among-stacked-points)). Cliquer à nouveau sur votre premier coin ferme la boucle **par position**, pas selon l'objet point exact que vous avez choisi, donc la région se ferme quand même de façon fiable même quand son début et sa fin résolvent vers des points différents mais coïncidents.
- **À partir d'arêtes qui enferment.** Sélectionner des courbes qui ferment déjà une boucle et les transformer en région remplie. Quand les extrémités se touchent presque, Locus les soude pour que la limite se ferme proprement (une courte confirmation apparaît quand c'est le cas).
- **En remplissant un espace clos.** Utiliser Remplissage (le pot de peinture) et cliquer à l'intérieur de toute zone que des courbes enferment déjà. Locus trace les courbes environnantes, découpe la limite dedans, et donne une vraie région — une qui bouge et se met à jour avec la géométrie dont elle a été découpée, et se supprime proprement quand on la retire. Remplissage fonctionne contre des segments droits, des arcs et des cercles, et aussi contre des **lignes et demi-droites infinies** — un triangle fait de trois lignes, ou deux segments et une demi-droite, chacun se remplit en une boucle propre.

> [!NOTE]
> Remplissage a besoin d'un espace vraiment clos. Cliquer en zone ouverte ne fait rien. Cliquer exactement sur une ligne de limite est ambigu — décaler légèrement à l'intérieur de la région à la place.

> [!CAUTION]
> **À confirmer avec la version**
> Remplissage ne peut pas encore inonder contre une limite d'ellipse ou d'arc elliptique — seuls les bords droits, les arcs circulaires et les cercles sont reconnus comme des murs.

## Union, Intersection, Différence

<p align="center"><a href="../images/fr/diagrams/regions-booleans.png"><img src="../images/fr/diagrams/regions-booleans.png" width="100%" alt="Deux régions superposées A et B, puis les trois résultats booléens — Union (leur contour fusionné), Intersection (la lentille partagée), et Différence (A moins B, un croissant) — chacune montrant la zone conservée remplie avec les deux entrées estompées en contours pointillés"></a></p>

Les trois opérations booléennes combinent des régions, et chaque résultat revient sous forme de **géométrie exacte** — les arcs restent des arcs. C'est le propre moteur booléen analytique de Locus, donc une forme cercle-et-arc survit à l'opération au lieu de se dégrader en un polygone à nombreux côtés.

*Les deux mêmes régions sous chaque opération : **Union** les fusionne en une seule forme, **Intersection** ne garde que la zone qu'elles partagent, et **Différence** renvoie A moins B. Dans chaque panneau de résultat, les deux entrées sont estompées pour qu'on puisse lire ce qui a été conservé.*

- **Union** soude tout en une seule région — toutes les entrées fusionnées en une seule forme remplie, trous compris.
- **Intersection** ne garde que la zone que deux formes partagent.
- **Différence** soustrait — elle renvoie la première forme moins le reste.

### Travailler sur une liste

Intersection et Différence sont **conscientes des listes**, ce qui permet de découper tout un motif sur une seule forme en une seule étape.

- L'entrée **A** est le *sujet* — si elle contient plusieurs régions séparées, chacune est traitée individuellement, donc une liste de dix formes en entrée donne jusqu'à dix formes en sortie.
- L'entrée **B** est l'*outil* — une forme qui découpe ou soustrait de chaque sujet.

Donc pour découper tout un champ de motifs jusqu'à une bordure, alimenter le champ dans A et la bordure dans B avec Intersection. Une seule région dans A se comporte exactement comme un booléen à deux formes classique.

> [!TIP]
> Différence dépend de l'ordre — c'est toujours la première forme moins le reste. Si une soustraction sort inversée ou vide, échanger quelle forme est le sujet.

## Décaler une région

**Décalage** agrandit ou rétrécit la limite d'une région d'une distance qu'on fixe, en réconciliant les coins comme vifs, arrondis, chanfreinés ou laissés ouverts. Un décalage de zéro laisse passer la forme inchangée. Décalage est la façon de transformer un contour de motif en bande découpable, et il s'associe naturellement au flux booléen ci-dessus.

Pour arrondir et biseauter les coins, voir les nœuds [Congé](node-fillet) et [Chanfrein](node-chamfer).
