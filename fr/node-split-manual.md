<!-- breadcrumb -->
[Accueil](Home) › [Combiner](nodes-combine) › Séparer (manuel)

‹ Précédent : [Séparer (cuire)](node-split) | Suivant : [Points d'intersection](node-intersection-points) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-split-manual.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-split-manual.png" width="60" alt="Icône du nœud Séparer (manuel)">&nbsp;&nbsp;&nbsp;Séparer (manuel) (nœud)</h1>

*Séparer, mais seulement quand son déclencheur se déclenche — met le résultat en attente entre les impulsions, pour les éclatements lourds.*

<p align="center"><a href="../images/fr/diagrams/node-split-manual.png"><img src="../images/fr/diagrams/node-split-manual.png" width="334" alt="Diagramme du nœud Séparer (manuel)"></a></p>

**Catégorie :** [Combiner](nodes-combine) · **Menu Ajouter :** Combiner ▸ Séparer (manuel)

## Entrées

- **Exécuter** (trigger) — une impulsion qui lance l'éclatement une fois. Connecter un [Bouton](node-button) dedans et appuyer pour recalculer.
- **Régions** (region) — les régions à éclater, exactement comme les prend [Séparer](node-split).

## Sorties

- **Région** (region) — les faces éclatées lors du dernier calcul, chacune son propre groupe.

## Pourquoi une version manuelle

La géométrie est identique à [Séparer](node-split) — elle produit chaque face disjointe. La différence est *quand* elle calcule. Un éclatement complet sur des centaines de régions superposées est lourd, et on ne veut pas qu'il se recalcule à chaque fois qu'une entrée sans rapport bouge.

Séparer (manuel) attend. Il ne recalcule que lorsque son déclencheur **Exécuter** s'active, et garde (met en attente) le résultat précédent le reste du temps. Construire le reste du graphe librement, puis appuyer sur le [Bouton](node-button) quand vous êtes prêt à payer le coût de l'éclatement.

Pour l'image de ce que produit l'éclatement, voir [Séparer](node-split).

## Voir aussi

- [Séparer (cuire)](node-split) — la version standard, et le diagramme d'effet
- [Bouton](node-button) — la source d'impulsion qui pilote Exécuter
- [Régions et booléens](regions-booleans) — l'aperçu des booléens
