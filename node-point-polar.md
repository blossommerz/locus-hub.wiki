<!-- breadcrumb -->
[Home](Home) › [Primitives](nodes-primitives) › Point: Polar

‹ Previous: [Point](node-point) | Next: [Segment](node-segment) ›

# Node Library

<!-- /breadcrumb -->

<!-- assets pending: images/icons/node-point-polar.png (icon — Blossom to draw) -->
<h1><img src="images/icons/node-point-polar.png" width="60" alt="Point: Polar node icon">&nbsp;&nbsp;&nbsp;Point: Polar (node)</h1>

*A point from a radius and an angle, around a center — the clean way to place on a ring or spiral.*

<p align="center"><a href="images/diagrams/node-point-polar.png"><img src="images/diagrams/node-point-polar.png" width="334" alt="Point: Polar node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) · **Add menu:** Primitives ▸ Point: Polar


## Inputs

- **Radius** (number) — distance from the center, in **mm** (default 50). List-aware.
- **Angle** (number) — in **degrees**, same convention as Rotate's Angle° (default 0). List-aware.
- **Center** (point) — the point everything is measured from (defaults to the origin).

## Outputs

- **Point** (point) — the resulting point. When Radius and/or Angle are **lists**, this is a **list of points**, paired index-for-index — so a list of radii and a list of angles place a whole ring or spiral at once.

## How it places the point

**Point: Polar** builds its point from the center outward:

`P = Center + (Radius·cos(Angle°), Radius·sin(Angle°))`

Because Radius and Angle are list-aware, feed a [Series](node-series) (via [Math](node-math)) into them to lay out many points along a curve in one node — the heart of the [Phyllotaxis](phyllotaxis) recipe.

Contrast with [Point](node-point), which takes literal X/Y — reach for Point: Polar whenever the placement is naturally described by "how far out, at what angle."

## Related

- [Series](node-series) — the index sequence to drive Radius and Angle
- [Point](node-point) — the X/Y version
- [Rotate](node-rotate) — same degree convention
- [Phyllotaxis](phyllotaxis) — the flagship recipe
