<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › Chanfrein

‹ Précédent : [Congé](node-fillet) | Suivant : [Réseau](node-array) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-chamfer.png" width="60" alt="Icône du nœud Chanfrein">&nbsp;&nbsp;&nbsp;Chanfrein (nœud)</h1>

*Biseaute les coins avec des arêtes droites (le cousin droit du Congé) ; Arêtes = segments de biseau par coin (1 = un biseau plat, plus élevé = un arrondi à facettes).*

<p align="center"><a href="../images/fr/diagrams/node-chamfer-effect.png"><img src="../images/fr/diagrams/node-chamfer-effect.png" width="500" alt="Effet de Chanfrein : un rectangle à angles vifs (fantôme) avec ses coins coupés à plat, la Distance marquée par une ligne d'un coin perpendiculaire à la coupe."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-chamfer.png"><img src="../images/fr/diagrams/node-chamfer.png" width="334" alt="Diagramme du nœud Chanfrein"></a></p>

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ Chanfrein


## Entrées

- **Géométrie** (any) — la ou les formes dont on veut biseauter les coins.
- **Distance** (number) — à quelle distance chaque coin est coupé en retrait, en **mm**.
- **Arêtes** (number) — segments de biseau par coin (1 = un biseau plat, plus élevé = un arrondi à facettes).

## Sorties

- **Géométrie** (any) — la géométrie aux coins biseautés.
