<!-- breadcrumb -->
[Home](Home) > [Transform](nodes-transform) > PlaceVariant

< Previous: [Place](node-place) | Next: [RotateVariant](node-rotatevariant) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-placevariant.png" width="60" alt="PlaceVariant node icon">&nbsp;&nbsp;&nbsp;PlaceVariant (node)</h1>

*Stamp one member of a Collection onto each site, chosen by Index (0-based, wraps).*

<p align="center"><a href="images/diagrams/node-placevariant-effect.png"><img src="images/diagrams/node-placevariant-effect.png" width="540" alt="PlaceVariant effect: a 3-member collection (triangle, square, pentagon, indexed 0-1-2) stamped one member per site across a 3-by-2 grid, the index cycling so each site receives a different variant."></a></p>

<p align="center"><a href="images/diagrams/node-placevariant.png"><img src="images/diagrams/node-placevariant.png" width="334" alt="PlaceVariant node diagram"></a></p>

Wire a Random Per-Point field into Index for a different variant per site (a tile per lattice cell); a plain number gives every site the same member. Rotation/Scale each take a number or a value field sampled where the copy lands

**Category:** [Transform](nodes-transform) | **Add menu:** Transform > PlaceVariant


## Inputs

- **Collection** (any): the set of members to pick from.
- **Points** (point): the target sites; one member lands on each.
- **Index** (any): which member to stamp (0-based, wraps); a number, a field for a per-site draw, or a **list** (one index per site).
- **Base Point** (point): the spot on the chosen member that lands on each site; defaults to its centroid.
- **Register** (any): what each placed member lines up by. By default a member is registered from the collection as a whole, so an arrangement of several pieces keeps that arrangement when it is placed. The other mode registers each member by **the center of its own bounding box**, which is what you want when each member should sit centered on its own cell. That center is the middle of the box, not a centroid; for anything but a symmetric shape the two are different points.
- **Rotation** (any): spin about the base before the move; a number, a value field sampled where the copy lands, or a **list** (one per copy).
- **Scale** (any): resize about the base before the move; a number, a value field sampled where the copy lands, or a **list** (one per copy).

## Outputs

- **Geometry** (any): the stamped copies as a list, each its own group.

## The Index input - one member or a per-site draw

**Index** (typed *any*) chooses which member of the wired **Collection** each site receives:

- **A number**: every site stamps that one member (0-based; it wraps, and negatives count from the end).
- **A Random "Per-Point" field**: each site draws its own index independently, so every lattice cell gets a different variant.
- **Any other value field**: sampled per site, so a spatial pattern picks the member.

**Rotation** and **Scale** behave like [Place](node-place)'s: a number applies uniformly, a value field samples where each copy lands.

< Previous: [Place](node-place) | Next: [RotateVariant](node-rotatevariant) >

## Related

- [Place](node-place): the single-shape version | [RotateVariant](node-rotatevariant) | [MirrorVariant](node-mirrorvariant) | [RotateMirrorVariant](node-rotatemirrorvariant) - the same idea with rotation and reflection.
- [Collect](node-collect): build the Collection | [Random](node-random) - a different member per site via **Index** | [Lists & collections](lists-collections)
