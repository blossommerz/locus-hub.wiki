<!-- breadcrumb -->
[Accueil](Home) › [Primitives](nodes-primitives) › Rectangle : dirigé

‹ Précédent : [Rectangle : aligné XY](node-rectangle-xy-aligned) | Suivant : [Carré](node-square) ›

# Bibliothèque de nœuds

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rectangle-directed.png" width="60" alt="Icône du nœud Rectangle : dirigé">&nbsp;&nbsp;&nbsp;Rectangle : dirigé (nœud)</h1>

*Un rectangle à partir d'une arête et d'une largeur perpendiculaire — à n'importe quel angle.*

<p align="center"><a href="../images/fr/diagrams/node-rectangle-directed.png"><img src="../images/fr/diagrams/node-rectangle-directed.png" width="334" alt="Diagramme du nœud Rectangle : dirigé"></a></p>

**Catégorie :** [Primitives](nodes-primitives) · **Menu Ajouter :** Primitives ▸ Rectangle : dirigé

**Coin 1** et **Coin 2** définissent une arête — la ligne de base — et le rectangle est construit perpendiculairement à celle-ci, donc incliner cette arête incline tout le rectangle. La distance de l'arête opposée par rapport à la ligne de base est la **largeur**. Il apparie les listes de coins index par index, un rectangle par paire. Pour un rectangle droit qui ne s'incline jamais, utiliser [Rectangle : aligné XY](node-rectangle-xy-aligned).

## Définir la largeur

L'entrée unique **Largeur** définit l'arête éloignée, et *comment* dépend de ce qu'on câble — un point, un nombre, ou un champ de valeurs.

### Via un point

<p align="center"><a href="../images/fr/diagrams/node-rectangle-directed-through.png"><img src="../images/fr/diagrams/node-rectangle-directed-through.png" width="380" alt="Largeur à partir d'un point câblé dans l'entrée Largeur"></a></p>

Câbler un **point** dans **Largeur** et l'arête éloignée est placée pour passer par lui — la largeur devient la distance perpendiculaire de la ligne de base à ce point. À privilégier quand le rectangle doit atteindre un endroit précis. Un point câblé prend la priorité ; un nombre ou un champ est lu sinon.

### Un nombre

<p align="center"><a href="../images/fr/diagrams/node-rectangle-directed-width-number.png"><img src="../images/fr/diagrams/node-rectangle-directed-width-number.png" width="380" alt="Largeur à partir d'un nombre"></a></p>

Câbler un nombre dans **Largeur** — tapé, ou provenant d'un [Curseur](node-slider) ou d'un [Nombre](node-number). Chaque rectangle reçoit cette largeur perpendiculaire fixe ; une valeur négative le construit de l'autre côté de la ligne de base.

### Un champ de valeurs

<p align="center"><a href="../images/fr/diagrams/node-rectangle-directed-width-field.png"><img src="../images/fr/diagrams/node-rectangle-directed-width-field.png" width="380" alt="Largeur à partir d'un champ de valeurs"></a></p>

Câbler un champ de valeurs dans **Largeur** (par exemple [Échantillon d'image](node-image-sample) → [Mappeur de courbe](node-graph-mapper)). La largeur de chaque rectangle est échantillonnée dans le champ au milieu de sa ligne de base, donc une rangée de lignes de base devient des barres dont les hauteurs se lisent sur l'image.

## Entrées

- **Coin 1** (point) / **Coin 2** (point) — l'arête de base.
- **Largeur** (any) — définit l'arête éloignée de quatre façons : un **point** (l'arête passe par lui), un **nombre** (en **mm**), un **champ de valeurs**, ou une **liste** (une largeur par rectangle). Les listes de points et de nombres s'apparient aux coins index par index.

## Sorties

- **Géométrie** (region) — un rectangle par paire de coins.

## Voir aussi

- **Dans la vue de modélisation :** [Rectangle (dirigé)](draw-rect-directed) — dessine le même rectangle directement sur le canevas.
- [Échantillon d'image](node-image-sample) · [Mappeur de courbe](node-graph-mapper) — sources de champ de valeurs pour l'entrée **Largeur** (barres pilotées par image).
- [Nœuds sensibles aux champs](field-nodes) — quelles entrées peuvent lire un champ · [Le pipeline de demi-teintes](pipeline)
