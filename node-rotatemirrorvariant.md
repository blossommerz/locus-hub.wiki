<!-- breadcrumb -->
[Home](Home) › [Transform](nodes-transform) › RotateMirrorVariant

‹ Previous: [MirrorVariant](node-mirrorvariant) | Next: [Polar Warp](node-polar-warp) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-rotatemirrorvariant.png" width="60" alt="RotateMirrorVariant node icon">&nbsp;&nbsp;&nbsp;RotateMirrorVariant (node)</h1>

*The dihedral twin: at each site a mirrored rotational rosette (kaleidoscope) whose every copy is an independent member of a Collection — each rotation slot gets the tile AND its reflection.*

<p align="center"><img src="images/diagrams/node-rotatemirrorvariant.png" width="334" alt="RotateMirrorVariant node diagram"></p>

Wire a Random Per-Point field into Index for a fresh draw per copy. Repeat 1/2/3/5 gives the D2/D3/D4/D6 groups (pmm…cmm / p3m / p4m / p6m)

**Category:** [Transform](nodes-transform) · **Add menu:** Transform ▸ RotateMirrorVariant


## Inputs

- **Collection** (any)
- **Points** (point)
- **Base Point** (point)
- **Angle\u00b0** (any)
- **Repeat** (number)
- **Add OG** (on/off)
- **Axis A** (point)
- **Axis B** (point)
- **Index** (any)

## Outputs

- **Geometry** (any)

## The Index input — one member or a per-copy draw

**Index** (typed *any*) picks which member of the **Collection** is used at each copy of the kaleidoscopic rosette:

- **A number** — every copy uses that one member (0-based, wraps).
- **A Random "Per-Point" field** — each copy draws its own member independently.
