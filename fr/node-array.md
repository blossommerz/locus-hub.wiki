<!-- breadcrumb -->
[Accueil](Home) › [Transformer](nodes-transform) › Réseau

‹ Précédent : [Chanfrein](node-chamfer) | Suivant : [Réseau : dirigé](node-array-directed) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-array.png" width="60" alt="Icône du nœud Réseau">&nbsp;&nbsp;&nbsp;Réseau (nœud)</h1>

*Copie la géométrie dans une grille Nombre X × Nombre Y à Espacement X / Y.*

<p align="center"><a href="../images/fr/diagrams/node-array-effect.png"><img src="../images/fr/diagrams/node-array-effect.png" width="560" alt="Effet de Réseau : une forme en L répétée en une grille de 3 par 2, avec les dimensions Espacement X et Espacement Y émanant du coin inférieur gauche de l'original."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-array.png"><img src="../images/fr/diagrams/node-array.png" width="334" alt="Diagramme du nœud Réseau"></a></p>

**Catégorie :** [Transformer](nodes-transform) · **Menu Ajouter :** Transformer ▸ Réseau


## Entrées

- **Géométrie** (any) — la forme à paver sur la grille.
- **Nombre X** (number) — nombre de colonnes.
- **Nombre Y** (number) — nombre de rangées.
- **Espacement X** (number) — distance horizontale entre les cellules, en **mm**.
- **Espacement Y** (number) — distance verticale entre les cellules, en **mm**.
- **Centre** (on/off) — désactivé (par défaut) fait croître la grille dans une direction depuis l'ancrage ; activé centre la grille sur l'ancrage.
- **Souder** (on/off) — fusionne les copies qui se touchent en régions combinées.
- **Tolérance de soudure** (number) — la tolérance de distance pour la soudure.

## Sorties

- **Géométrie** (any) — la grille de copies en tant que liste, chaque cellule son propre groupe.
