<!-- breadcrumb -->
[Accueil](Home) › [Données](nodes-data) › Décaler

‹ Précédent : [Inverser](node-reverse) | Suivant : [Trier](node-sort) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-shift.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-shift.png" width="60" alt="Icône du nœud Décaler">&nbsp;&nbsp;&nbsp;Décaler (nœud)</h1>

*Fait tourner l'ordre d'une liste d'une certaine quantité, de manière cyclique.*

<p align="center"><a href="../images/fr/diagrams/node-shift.png"><img src="../images/fr/diagrams/node-shift.png" width="334" alt="Diagramme du nœud Décaler"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Décaler

## Entrées

- **Géométrie** (any) — la liste à faire tourner.
- **Quantité** (number, modifiable — par défaut 1) — de combien de places tourner. **Positif déplace les éléments de tête vers la fin** ; c'est cyclique, donc rien n'est perdu.

## Sorties

- **Géométrie** (any) — les mêmes éléments, dans un ordre décalé.

## À quoi sert Décaler

Fait tourner une liste sans rien perdre : avec **Quantité 1**, l'élément 0 se déplace vers la fin, l'élément 1 devient le premier, et ainsi de suite, de manière cyclique. L'utiliser pour **rephaser** un motif piloté par index, ou pour aligner deux listes qu'un nœud [Placer](node-place) ou une variante lit index par index — décaler l'une jusqu'à ce que l'appariement soit correct.

## Voir aussi

- [Inverser](node-reverse) — retourner l'ordre plutôt que de le décaler
- [Trier](node-sort) — réordonner selon une clé mesurée
- [Listes et collections](lists-collections) — comment une liste voyage sur un seul câble
