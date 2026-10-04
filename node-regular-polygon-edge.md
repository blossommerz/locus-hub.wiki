<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Regular Polygon: Edge

< Previous: [Square](node-square) | Next: [Regular Polygon: Center](node-regular-polygon-center) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-regular-polygon-edge.png" width="60" alt="Regular Polygon: Edge node icon">&nbsp;&nbsp;&nbsp;Regular Polygon: Edge (node)</h1>

*A regular polygon whose first side is the two points you give it.*

<p align="center"><a href="images/diagrams/node-regular-polygon-edge-effect.png"><img src="images/diagrams/node-regular-polygon-edge-effect.png" width="360" alt="Two navy points, numbered 1 and 2 for Corner 1 and Corner 2, forming one side of a hexagon whose green outline and orange fill are built from them."></a></p>

<p align="center"><a href="images/diagrams/node-regular-polygon-edge.png"><img src="images/diagrams/node-regular-polygon-edge.png" width="334" alt="Regular Polygon: Edge node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Regular Polygon: Edge

Give it two points and a side count. The two points are one **side** of the polygon, not a center and a radius, and every other corner follows from them. The side length is the distance between the two points, and the polygon's orientation follows that side, so tilting the points tilts the shape.

The body is built on the same side of that edge as [Square](node-square) and [Rectangle: Directed](node-rectangle-directed) build theirs. Shapes you raise on one edge therefore land together rather than facing opposite ways.

## Inputs

- **Corner 1** (point): one end of the first side.
- **Corner 2** (point): the adjacent corner; the distance between the two is the side length.
- **Sides** (number, editable, default 6): how many sides the polygon has.

## Outputs

- **Region** (region): one polygon per pair of corners.
- **Edges** (curve): its sides, as separate curves, grouped per polygon.
- **Points** (point): its corners, grouped the same way.

## One polygon per pair

The two corner lists pair index-for-index, the way every other two-point shape node pairs them, and **Sides** pairs alongside them or broadcasts a single value to all. A pair that cannot describe a side, because the two points sit on top of each other, contributes nothing at all rather than a guess.

Because Sides is a socket and not just a field, a list of counts gives you a family of polygons in one node: wire a [Series](node-series) of 3, 4, 5, 6 into it and you get a triangle, a square, a pentagon and a hexagon along the same run of edges.

## Region, edges and corners

The three outputs are three views of the same polygon, so you can build on whichever suits. Take **Region** to fill it or feed the booleans, **Edges** to work on its sides one at a time, **Points** to hang something on its corners.

They are the shape itself, not a record of how it was made. For what the polygon was **built from**, which is the two points and the side count, use [Explode](node-explode).

< Previous: [Square](node-square) | Next: [Regular Polygon: Center](node-regular-polygon-center) >

## Related

- [Regular Polygon: Center](node-regular-polygon-center): the same shape sized from the middle instead of from a side.
- [Square](node-square): the four-sided case, built the same way from one side.
- [Explode](node-explode): what the polygon was built from, rather than what it is.
