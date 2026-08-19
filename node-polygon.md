<!-- breadcrumb -->
[Home](Home) › [Primitives](nodes-primitives) › Polygon

# Node Library

<!-- /breadcrumb -->

<!-- assets pending: images/icons/node-polygon.png, images/diagrams/node-polygon.png -->
<h1><img src="images/icons/node-polygon.png" width="60" alt="Polygon node icon">&nbsp;&nbsp;&nbsp;Polygon (node)</h1>

*A closed filled region through an ordered list of points.*

<p align="center"><img src="images/diagrams/node-polygon.png" width="334" alt="Polygon node diagram"></p>

**Category:** [Primitives](nodes-primitives) · **Add menu:** Primitives ▸ Polygon

Polygon joins an ordered list of **points** into a closed, filled **region** — each point to the next with a straight segment, and the last back to the first. Wire a point set straight in, or [Collect](node-collect) several points first. Fewer than three points makes nothing.

## Inputs

- **Points** (point) — the ordered corners of the polygon.

## Outputs

- **Region** (region) — the closed filled shape.

## What it does

<p align="center"><img src="images/diagrams/node-polygon-effect.png" width="440" alt="The Polygon node connects an ordered list of points — 1 through 5 — with straight segments and closes the last back to the first, producing a filled region. The order of the points is what determines the shape."></p>

The points are joined **in order** — point 1 to 2 to 3 and so on, then the last back to the first — so the sequence of the list, not just the positions, determines the outline you get.

## Related

- [Region](node-region) — close existing curves instead of points.
- [Primitives nodes](nodes-primitives)
