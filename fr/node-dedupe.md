<!-- breadcrumb -->
[Home](Home) › [Données](nodes-data) › Supprimer les doublons

‹ Précédent : [Trier](node-sort) | Suivant : [Souder les sommets](node-weld-vertices) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-dedupe.png" width="60" alt="Icône du nœud Supprimer les doublons">&nbsp;&nbsp;&nbsp;Supprimer les doublons (nœud)</h1>

*Supprime les formes en double fonctionnellement identiques (même forme, même endroit, dans une tolérance), en gardant la première ; p. ex.*

<p align="center"><a href="../images/fr/diagrams/node-dedupe-effect.png"><img src="../images/fr/diagrams/node-dedupe-effect.png" width="440" alt="Une forme en L avec un double fantôme au-dessus en train d'être supprimé, plus une forme distincte conservée — les copies identiques sont rejetées, la première est gardée."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-dedupe.png"><img src="../images/fr/diagrams/node-dedupe.png" width="334" alt="Diagramme du nœud Supprimer les doublons"></a></p>

les copies coïncidentes qu'une Rotation laisse à la symétrie d'un motif

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Supprimer les doublons


## Entrées

- **Géométrie** (any) — le flux dont on veut retirer les formes en double.
- **Tolérance** (number) — à quelle proximité deux formes comptent comme identiques.

## Sorties

- **Géométrie** (any) — la géométrie sans les doublons.
