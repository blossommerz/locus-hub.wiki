<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Control Points

< Previous: [Vertices](node-vertices) | Next: [Select Outer Edges](node-select-outer-edges) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-control-points.png" width="60" alt="Control Points node icon">&nbsp;&nbsp;&nbsp;Control Points (node)</h1>

*The Bézier control points of any cubic edges, as points.*

<p align="center"><a href="images/diagrams/node-control-points-effect.png"><img src="images/diagrams/node-control-points-effect.png" width="560" alt="A cubic Bézier curve between two hollow anchor points; each anchor has a dashed handle line out to a filled control point off the curve."></a></p>

<p align="center"><a href="images/diagrams/node-control-points.png"><img src="images/diagrams/node-control-points.png" width="334" alt="Control Points node diagram"></a></p>

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Control Points

## Inputs

- **Geometry** (any): the geometry whose curve handles you want.

## Outputs

- **Points** (point): a point at each cubic edge's two control handles, as a list. **Empty** for line and arc edges, which have no handles.

## What Control Points is for

Where [Vertices](node-vertices) gives you a shape's *corners*, Control Points gives you its *curve handles* - the off-curve Bézier control points that shape each cubic edge. Straight and arc edges carry no handles, so it returns nothing for purely line/arc geometry (clean [Split](node-split) output, say).

Color it apart from Vertices and preview the two together to read a curve: corners on the path, handles pulling off it.

< Previous: [Vertices](node-vertices) | Next: [Select Outer Edges](node-select-outer-edges) >

## Related

- [Vertices](node-vertices): the corner points, the companion to handles
- [Preview](node-preview): show both point sets to read a curve's shape
