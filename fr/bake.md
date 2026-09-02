<!-- breadcrumb -->
[Home](Home) › Cuire

‹ Précédent : [Référence](reference) | Suivant : [Convertir en nœuds](convert-to-nodes) ›

# Relier Modélisation et Nœuds

<!-- /breadcrumb -->

# Cuire — libérer la géométrie

*Transformez un objet créé par un nœud en géométrie de construction libre et modifiable.*

<p align="center"><a href="../images/fr/diagrams/bake-vs-detach.png"><img src="../images/fr/diagrams/bake-vs-detach.png" width="100%" alt="Deux opérations de détachement comparées. En haut : depuis une puce Graphe de nœuds, un lien va vers un objet ; des ciseaux nommés Cuire le coupent (le lien devient en pointillés après la coupe), libérant l'objet en construction libre (cuite) — coupée du graphe de nœuds. En bas : depuis une puce Construction, le même lien est coupé par des ciseaux nommés Détacher, libérant l'objet — coupé de la construction."></a></p>

**Cuire** prend un objet que le graphe de nœuds a créé (via [Réaliser](realize)) et le
transforme en **géométrie de construction libre et modifiable** — détachée du graphe de
nœuds qui l'a créé. C'est la réponse à « j'aime cette sortie de nœud, laissez-moi
maintenant la modifier à la main ».

## Comment ça marche

Sélectionnez un objet réalisé (géré) dans le modèle et lancez **Cuire** (menu Édition,
palette, ou la barre d'outils du modèle, à côté de Détacher). Ce que vous sélectionnez
détermine ce qui est cuit : sélectionnez **tout le groupe** d'un nœud pour cuire le nœud
entier, ou sélectionnez des **objets individuels** pour n'en cuire que ceux-là — une
*cuisson sélective* qui laisse le reste du nœud en direct. Locus :

- **clone** la géométrie du nœud en nouveaux objets libres,
- range les points définissants dans un sous-groupe imbriqué **« Échafaudage »** pour que
  rien ne reste épars (déplacer le groupe extérieur emporte tout l'assemblage),
- enveloppe le tout dans un groupe nommé **« &lt;sortie&gt; (cuite) »**, et
- **masque** la sortie de nœud originale (elle réapparaît si vous changez les entrées du
  graphe de nœuds).

La cuisson peut entièrement être annulée.

## Cuire contre Détacher

Ce sont deux opérations différentes pour « couper le lien », et la distinction compte :

- **[Détacher](duplicate-detach)** coupe un objet de sa filiation de **construction**.
  C'est purement lié à la construction — cela évite délibérément les objets appartenant
  à un nœud (gérés).
- **Cuire** coupe un objet **créé** par un nœud du **graphe de nœuds**.

La règle simple : **Détacher coupe de la construction ; Cuire coupe du graphe de nœuds.**
