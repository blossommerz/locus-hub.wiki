<!-- breadcrumb -->
[Home](Home) > [Transform](nodes-transform) > Place

< Previous: [Array: Directed](node-array-directed) | Next: [PlaceVariant](node-placevariant) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-place.png" width="60" alt="Place node icon">&nbsp;&nbsp;&nbsp;Place (node)</h1>

*Stamp a copy of a geometry onto every point in a list; its Base Point lands on each point (centroid if unwired).*

<p align="center"><a href="images/diagrams/node-place-effect.png"><img src="images/diagrams/node-place-effect.png" width="540" alt="Place effect: one L-shaped geometry stamped unchanged onto every point of a 3-by-2 grid, the original in neutral ink and the placed copies in accent, each landing by its base point."></a></p>

<p align="center"><a href="images/diagrams/node-place.png"><img src="images/diagrams/node-place.png" width="334" alt="Place node diagram"></a></p>

Rotation/Scale apply about the base point and each take a number or a value Field (sampled where the copy lands)

**Category:** [Transform](nodes-transform) | **Add menu:** Transform > Place


## Inputs

- **Geometry** (any): the shape to stamp onto each point.
- **Points** (point): the target sites; one copy lands on each.
- **Base Point** (point): the spot on the source that lands on each point; defaults to the centroid.
- **Rotation** (any): spin about the base point before the move; a number, a value field sampled where the copy lands, or a **list** (one per copy).
- **Scale** (any): resize about the base point before the move; a number, a value field sampled where the copy lands, or a **list** (one per copy).

## Outputs

- **Geometry** (any): the stamped copies as a list, each its own group.

## Rotation and Scale - number vs field

Both **Rotation** and **Scale** are typed *any* and apply about the copy's base point before it is moved onto its target:

- **A number**: the same rotation / scale for every copy.
- **A value field**: sampled at each **target point**, so each copy is turned or resized by the image where it lands.

< Previous: [Array: Directed](node-array-directed) | Next: [PlaceVariant](node-placevariant) >

## Related

- [PlaceVariant](node-placevariant): stamp a different member of a Collection at each site instead of one fixed shape.
- [Transform nodes](nodes-transform)
