<!-- breadcrumb -->
[Home](Home) › [Transform](nodes-transform) › RotateVariant

‹ Previous: [PlaceVariant](node-placevariant) | Next: [MirrorVariant](node-mirrorvariant) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-rotatevariant.png" width="60" alt="RotateVariant node icon">&nbsp;&nbsp;&nbsp;RotateVariant (node)</h1>

*The rotational twin of PlaceVariant: at each site it stamps a rotational rosette whose every copy is an independent member of a Collection, rotated about Base.*

<p align="center"><img src="images/diagrams/node-rotatevariant.png" width="334" alt="RotateVariant node diagram"></p>

Wire a Random Per-Point field into Index and every petal at every site is a fresh draw (e.g. a p6 sheet where every tile is random). Angle/Repeat/Add OG shape the rosette

**Category:** [Transform](nodes-transform) · **Add menu:** Transform ▸ RotateVariant


## Inputs

- **Collection** (any)
- **Points** (point)
- **Base Point** (point)
- **Angle\u00b0** (any)
- **Repeat** (number)
- **Add OG** (on/off)
- **Index** (any)

## Outputs

- **Geometry** (any)

## The Index input — one member or a per-copy draw

**Index** (typed *any*) picks which member of the **Collection** is used at each rosette copy:

- **A number** — every copy uses that one member (0-based, wraps).
- **A Random "Per-Point" field** — each copy draws its own member independently, a fresh variant per site.
