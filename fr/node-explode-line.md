<!-- breadcrumb -->
[Home](Home) › [Données](nodes-data) › Décomposer la ligne

‹ Précédent : [Décomposer le segment](node-explode-segment) | Suivant : [Décomposer la demi-droite](node-explode-ray) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1>Décomposer la ligne (nœud)</h1>
<!-- icon pending: ../images/icons/node-explode-line.png — Blossom to design + upload -->

*Les deux points de définition d'une ligne infinie (Point 1, Point 2).*

<p align="center"><a href="../images/fr/diagrams/node-explode-line-effect.png"><img src="../images/fr/diagrams/node-explode-line-effect.png" width="460" alt="Une ligne infinie avec ses deux points de définition extraits comme points accent, Point 1 et Point 2, la ligne se prolongeant au-delà."></a></p>

<p align="center"><a href="../images/fr/diagrams/node-explode-line.png"><img src="../images/fr/diagrams/node-explode-line.png" width="334" alt="Diagramme du nœud Décomposer la ligne"></a></p>

**Catégorie :** [Données](nodes-data) · **Menu Ajouter :** Données ▸ Décomposer la ligne


Une ligne de construction infinie se dessine bien au-delà de ses deux points de définition, mais elle s'en souvient — Décomposer la ligne renvoie ces deux points **originaux**, pas les extrémités prolongées au loin. (Si une ligne n'a pas de points de définition mémorisés, elle se rabat sur les extrémités tracées.)

> [!NOTE]
> Le connecteur d'entrée est typé `any` (générique gris), pas spécifique à la ligne — voir [Décomposer le segment](node-explode-segment) pour comprendre pourquoi toute la famille Décomposer fonctionne ainsi.

## Entrées

- **Ligne** (any) — la ligne infinie à décomposer.

## Sorties

- **Point 1** (point) — le premier point de définition de la ligne.
- **Point 2** (point) — le deuxième point de définition de la ligne.
