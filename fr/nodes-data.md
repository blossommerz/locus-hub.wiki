<!-- breadcrumb -->
[Accueil](Home) › Données

‹ Précédent : [Points d'intersection](node-intersection-points) | Suivant : [Décomposer le segment](node-explode-segment) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-data.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Nœuds Données</h1>

*La catégorie Données de la palette de nœuds.*

Les ajouter depuis **Données** dans le menu des nœuds. Chacun renvoie à sa propre page.

<img src="../images/icons/node-explode-segment.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Décomposer le segment](node-explode-segment)** — les deux extrémités d'un segment (Début, Fin).

<img src="../images/icons/node-explode-line.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Décomposer la ligne](node-explode-line)** — les deux points de définition d'une ligne infinie.

<img src="../images/icons/node-explode-ray.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Décomposer la demi-droite](node-explode-ray)** — l'origine d'une demi-droite et un point le long d'elle.

<img src="../images/icons/node-explode-arc.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Décomposer l'arc](node-explode-arc)** — le centre, les extrémités et le rayon d'un arc.

<img src="../images/icons/node-explode-circle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Décomposer le cercle](node-explode-circle)** — le centre et le rayon d'un cercle.

<img src="../images/icons/node-explode-polygon.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Décomposer le rectangle / polygone](node-explode-polygon)** — les points de coin et segments d'arête d'une forme fermée.

<img src="../images/icons/node-vertices.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Sommets](node-vertices)** — les points de coin d'une région ou d'une courbe, en tant que points ; connecter à Aperçu pour inspecter les coins ou repérer les doublons.

<img src="../images/icons/node-control-points.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Points de contrôle](node-control-points)** — les points de contrôle Bézier de toute arête cubique, en tant que points (vide pour les arêtes ligne/arc).

<img src="../images/icons/node-separate-by-type.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Séparer par type](node-separate-by-type)** — diviser la géométrie en points isolés, courbes ouvertes et régions fermées.

<img src="../images/icons/node-filter-by-area.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Garder par aire](node-filter-by-area)** — garder ou rejeter des régions fermées selon leur aire (Min/Max ; Max 0 = pas de borne supérieure) ; points et courbes ouvertes passent tels quels vers Gardés.

<img src="../images/icons/node-filter-by-index.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Garder un sur N](node-filter-by-index)** — garder un élément sur N et rejeter le reste (Chaque fixe le pas, Décalage la phase) ; les deux sorties sont actives.

<img src="../images/icons/node-keep-range.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Garder la plage](node-keep-range)** — garder une suite contiguë d'éléments (Début à Début+Nombre) ; le reste va dans Rejetés.

<img src="../images/icons/node-keep-by-pattern.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Garder par motif](node-keep-by-pattern)** — garder des éléments par un masque de texte (0/1 ou T/F) ou une liste d'index, connecté depuis un nœud Texte ; le reste va dans Rejetés.
<img src="../images/icons/node-math.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Calcul](node-math)** — combiner deux nombres (Additionner / Soustraire / Multiplier / Diviser) depuis un menu déroulant en ligne ; protège contre la division par zéro et les résultats non finis.

<img src="../images/icons/node-separate-xy.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Séparer XY](node-separate-xy)** — diviser un point en ses nombres X et Y (deux sorties de nombre).

<img src="../images/icons/node-distance.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Distance](node-distance)** — la distance en ligne droite entre deux points, en tant que nombre ; mesurer un intervalle au lieu de le dériver (le deuxième sommet d'un hexagone, par exemple).

<img src="../images/icons/node-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Longueur](node-length)** — la longueur totale des courbes d'entrée : un segment, un arc, ou le périmètre d'un contour entier (morceaux de ligne + arc additionnés).

<img src="../images/icons/node-angle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Angle](node-angle)** — l'angle intérieur à un sommet entre deux branches (Sommet→A, Sommet→B), en degrés 0-180 ; mêmes unités que l'Angle de Rotation.

<img src="../images/icons/node-radius.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Rayon](node-radius)** — le rayon d'un cercle ou d'un arc (exact), ou la longueur d'un segment, extrait en tant que nombre.

<img src="../images/icons/node-area.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Aire](node-area)** — l'aire totale enfermée des régions d'entrée en tant que nombre (trous soustraits, arcs exacts) ; le jumeau de Longueur pour l'aire.

<img src="../images/icons/node-collect.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Rassembler](node-collect)** — réunir des entrées en une liste ; chaque élément reste séparé (ajoute un connecteur à chaque connexion).

<img src="../images/icons/node-item-at-index.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Élément à l'index](node-item-at-index)** — extraire un élément d'une liste par sa position (base 0 ; négatif compte depuis la fin).

<img src="../images/icons/node-list-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Longueur de liste](node-list-length)** — combien d'éléments contient une liste/collection (chaque région, courbe, point ou demi-droite est un élément, le même découpage qu'utilise Élément à l'index) ; l'alimenter dans un Max d'Aléatoire ou un compte de Réseau.

<img src="../images/icons/node-reverse.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Inverser](node-reverse)** — inverser l'ordre des éléments d'une liste.

<img src="../images/icons/node-shift.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Décaler](node-shift)** — faire tourner l'ordre de la liste de Quantité, de manière cyclique (positif déplace les éléments de tête vers la fin).

<img src="../images/icons/node-sort.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Trier](node-sort)** — ordonner les éléments par Aire, X, Y, Rayon ou Angle ; Décroissant inverse l'ordre.

<img src="../images/icons/node-dedupe.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Supprimer les doublons](node-dedupe)** — éliminer les formes en double fonctionnellement identiques (même forme, même endroit, dans une tolérance), en gardant la première ; p. ex.

<img src="../images/icons/node-weld-vertices.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Souder les sommets](node-weld-vertices)** — fusionner les sommets coïncidents à l'intérieur de chaque contour et supprimer les arêtes de longueur nulle qu'ils laissent (Tolérance fixe la proximité requise) ; le correctif pour les congés qui échouent sur des points dupliqués.

<img src="../images/icons/node-cleanup.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Nettoyer](node-cleanup)** — retirer les artefacts d'aiguille/d'écharde : souder les sommets coïncidents, retirer les pointes (les moustaches qu'un découpage booléen presque tangent laisse), et jeter les contours sous une aire minimale.

<img src="../images/icons/node-select-outer-edges.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Sélectionner les arêtes extérieures](node-select-outer-edges)** — le périmètre de l'entrée : chaque arête avec un seul voisin (les arêtes intérieures/partagées en ont deux).

<img src="../images/icons/node-mark-as-seam.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Marquer comme couture](node-mark-as-seam)** — marquer les arêtes données (p. ex. de Sélectionner les arêtes extérieures) comme coutures pour que Souder puisse dissoudre les limites de tuile/copie.
