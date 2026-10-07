<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Explode Rectangle / Polygon

< Previous: [Explode Circle](node-explode-circle) | Next: [Explode](node-explode) >

# Node Library

<!-- /breadcrumb -->

> [!IMPORTANT]
> **Deprecated.** This node is no longer in the menus. Use **[Explode](node-explode)**, which answers for every shape and takes a group apart a layer at a time. Documents built with this node still open and still work.


<h1>Explode Rectangle / Polygon (node)</h1>

*A closed shape's corner points and edge segments.*

<p align="center"><a href="images/diagrams/node-explode-polygon-effect.png"><img src="images/diagrams/node-explode-polygon-effect.png" width="460" alt="A pentagon region, its interior pale region orange, exploded into its five corner points in point blue and its five edge segments in curve green."></a></p>

<p align="center"><a href="images/diagrams/node-explode-polygon.png"><img src="images/diagrams/node-explode-polygon.png" width="334" alt="Explode Rectangle / Polygon node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Explode Rectangle / Polygon


Breaks a rectangle, square, or other straight-edged closed shape into its parts: every corner as a point, and every edge as its own segment.

> [!NOTE]
> The input socket is typed `any` (grey wildcard), not shape-specific - see [Explode Segment](node-explode-segment) for why the whole Explode family works this way.

## Inputs

- **Shape** (any): the closed shape to break apart.

## Outputs

- **Edges** (curve): each side as its own segment.
- **Corners** (point): the shape's corner points.

## What it is for

Corners and Edges come out as separate lists, so you can work on one and ignore the other. Feed Edges into [Mark as Seam](node-mark-as-seam) to flag a tile's boundary, or into [Offset](node-offset) to thicken only the sides. Feed Corners into [Circle](node-circle-center-radius) or [Point on Curve](node-point-on-curve) to build something at every vertex.


< Previous: [Explode Circle](node-explode-circle) | Next: [Explode](node-explode) >
