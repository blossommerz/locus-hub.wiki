<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Polygon

< Previous: [Square](node-square) | Next: [Grid](node-grid) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-polygon.png" width="60" alt="Polygon node icon">&nbsp;&nbsp;&nbsp;Polygon (node)</h1>

*A closed filled region through an ordered list of points.*

<p align="center"><a href="images/diagrams/node-polygon-effect.png"><img src="images/diagrams/node-polygon-effect.png" width="440" alt="The Polygon node connects an ordered list of points - 1 through 5 - with straight segments and closes the last back to the first, producing a filled region. The order of the points is what determines the shape."></a></p>

<p align="center"><a href="images/diagrams/node-polygon.png"><img src="images/diagrams/node-polygon.png" width="334" alt="Polygon node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Polygon

Polygon joins an ordered list of **points** into a closed, filled **region** - each point to the next with a straight segment, and the last back to the first. Wire a point set straight in, or [Collect](node-collect) several points first. Fewer than three points makes nothing.

## Inputs

- **Points** (point): the ordered corners of the polygon, taken as **one list** on a single wire. The list order *is* the corner order: Polygon walks it 1 -> 2 -> 3 -> ... -> last and closes the last back to the first, so re-ordering the points re-shapes the polygon. Anything that already outputs a list of points - a [Grid](node-grid), an Explode, a point field - wires straight in. Individual [Point](node-point) nodes each emit a *single* point, so to build a polygon from separate points, run them through [Collect](node-collect) first to gather them into one ordered list, then wire that in. Fewer than three points produces nothing.

## Outputs

- **Region** (region): the closed filled shape.

## What it is for

Polygon builds a shape out of positions, so the shape follows wherever those positions go. Points from a [Grid](node-grid), a [Divide](node-divide) or an Explode drive it directly, and moving them reshapes the region without you redrawing anything.

Use [Region](node-region) instead when you already have curves and just want them closed.


< Previous: [Square](node-square) | Next: [Grid](node-grid) >

## Related

- [Region](node-region): close existing curves instead of points.
- [Primitives nodes](nodes-primitives)
