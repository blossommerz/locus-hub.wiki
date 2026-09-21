<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Explode Rectangle / Polygon

< Previous: [Explode Circle](node-explode-circle) | Next: [Vertices](node-vertices) >

# Node Library

<!-- /breadcrumb -->

<h1>Explode Rectangle / Polygon (node)</h1>
<!-- icon pending: images/icons/node-explode-polygon.png - Blossom to design + upload -->

*A closed shape's corner points and edge segments.*

<p align="center"><a href="images/diagrams/node-explode-polygon-effect.png"><img src="images/diagrams/node-explode-polygon-effect.png" width="460" alt="A rectangle exploded into its corner points and its edge segments, both accent."></a></p>

<p align="center"><a href="images/diagrams/node-explode-polygon.png"><img src="images/diagrams/node-explode-polygon.png" width="334" alt="Explode Rectangle / Polygon node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Explode Rectangle / Polygon


Breaks a rectangle, square, or other straight-edged closed shape into its parts: every corner as a point, and every edge as its own segment.

> [!NOTE]
> The input socket is typed `any` (grey wildcard), not shape-specific - see [Explode Segment](node-explode-segment) for why the whole Explode family works this way.

## Inputs

- **Shape** (any): the closed shape to break apart.

## Outputs

- **Corners** (point): the shape's corner points.
- **Edges** (curve): each side as its own segment.

< Previous: [Explode Circle](node-explode-circle) | Next: [Vertices](node-vertices) >
