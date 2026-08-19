<!-- breadcrumb -->
[Home](Home) › [Transform](nodes-transform) › MirrorVariant

‹ Previous: [RotateVariant](node-rotatevariant) | Next: [RotateMirrorVariant](node-rotatemirrorvariant) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-mirrorvariant.png" width="60" alt="MirrorVariant node icon">&nbsp;&nbsp;&nbsp;MirrorVariant (node)</h1>

*The reflection twin of PlaceVariant: at each site a mirrored pair whose original and reflection are each an independent member of a Collection, across an Axis (Axis A→Axis B).*

<p align="center"><img src="images/diagrams/node-mirrorvariant.png" width="334" alt="MirrorVariant node diagram"></p>

Wire a Random Per-Point field into Index for a fresh draw per copy; Add OG keeps the un-mirrored original. Covers the pure-reflection groups (pm/pg/cm)

**Category:** [Transform](nodes-transform) · **Add menu:** Transform ▸ MirrorVariant


## Inputs

- **Collection** (any)
- **Points** (point)
- **Base Point** (point)
- **Axis A** (point)
- **Axis B** (point)
- **Add OG** (on/off)
- **Index** (any)

## Outputs

- **Geometry** (any)

## The Index input — one member or a per-copy draw

**Index** (typed *any*) picks which member of the **Collection** is used for each of the mirrored pair:

- **A number** — both use that one member (0-based, wraps).
- **A Random "Per-Point" field** — each copy draws its own member independently.
