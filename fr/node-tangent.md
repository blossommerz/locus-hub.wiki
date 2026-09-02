<!-- breadcrumb -->
[Accueil](Home) › [Construire](nodes-construct) › Tangente

‹ Précédent : [Bissectrice](node-angle-bisector) | Suivant : [Milieu](node-midpoint) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-tangent.png" width="60" alt="Icône du nœud Tangente">&nbsp;&nbsp;&nbsp;Tangente (nœud)</h1>

*La ligne tangente d'un point à un cercle ; l'interrupteur Côté choisit laquelle des deux.*

<p align="center"><a href="../images/fr/diagrams/node-tangent-effect.png"><img src="../images/fr/diagrams/node-tangent-effect.png" width="480" alt="Un cercle et un point De extérieur ; le nœud trace la ligne tangente touchant le cercle, avec une marque d'angle droit là où le rayon la rencontre. La tangente de l'autre Côté est montrée en fantôme."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-tangent.png"><img src="../images/fr/diagrams/node-tangent.png" width="334" alt="Diagramme du nœud Tangente"></a></p>

**Catégorie :** [Construire](nodes-construct) · **Menu Ajouter :** Construire ▸ Tangente


## Entrées

- **De** (point) — le point extérieur d'où part la tangente.
- **Cercle** (region) — le cercle ou l'arc que la ligne touche.
- **Côté** (on/off) — choisit laquelle des deux tangentes ; voir ci-dessous.

## Sorties

- **Tangente** (curve) — la ligne tangente du point au cercle.

## L'entrée Cercle

**Cercle** lit le premier **cercle ou arc** qu'elle trouve dans la géométrie connectée — un cercle complet ou n'importe quel arc fournit son centre et son rayon. Un point **De** situé à l'intérieur ou sur ce cercle n'a pas de tangente et est ignoré.

## L'interrupteur Côté

Depuis n'importe quel point extérieur, il y a **deux** lignes tangentes à un cercle — chacune touchant un côté différent. Le nœud n'en trace qu'une, et **Côté** choisit laquelle :

- **désactivé** (par défaut) — la tangente du côté anti-horaire (le point de contact +φ).
- **activé** — l'autre (le côté −φ).

Basculer l'interrupteur pour passer à l'autre tangente ; connecter un nœud [Interrupteur](node-toggle) à **Côté** pour piloter le choix depuis ailleurs dans le graphe, ou pour balayer les deux. (Dans l'outil de modélisation [Tangente](construct-tangent), on choisit le côté en glissant le point de tangence à la place — cet interrupteur est le substitut du nœud pour cela.)

## Voir aussi

- **Dans la vue de modélisation :** [Tangente](construct-tangent) — construire la même tangente directement sur le canevas.
