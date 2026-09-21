<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Vertices

< Previous: [Explode Rectangle / Polygon](node-explode-polygon) | Next: [Control Points](node-control-points) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-vertices.png" width="60" alt="Vertices node icon">&nbsp;&nbsp;&nbsp;Vertices (node)</h1>

*The corner points of a region or curve, as points.*

<p align="center"><a href="images/diagrams/node-vertices-effect.png"><img src="images/diagrams/node-vertices-effect.png" width="520" alt="A pentagon with a point marked at each of its five corners; a callout notes that each corner becomes a point."></a></p>

<p align="center"><a href="images/diagrams/node-vertices.png"><img src="images/diagrams/node-vertices.png" width="334" alt="Vertices node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Vertices

## Inputs

- **Geometry** (any): the region or curve whose corners you want.

## Outputs

- **Points** (point): a point at every contour corner (vertex), as a list.

## What Vertices is for

Vertices pulls out the corner points of whatever you feed it. It's chiefly an **inspection** tool: wire it into a [Preview](node-preview) with **Numbers** on and you can read a construction back - count its corners, or spot **coincident/duplicate vertices** sitting on top of each other, the kind that make [Fillet](node-fillet) or a boolean misbehave. (When you find them, [Weld Vertices](node-weld-vertices) is the fix.)

Colour it apart from [Control Points](node-control-points) to tell a shape's corners from its curve handles.

< Previous: [Explode Rectangle / Polygon](node-explode-polygon) | Next: [Control Points](node-control-points) >

## Related

- [Control Points](node-control-points): the Bézier handles, the companion to corners
- [Weld Vertices](node-weld-vertices): merge the duplicate vertices Vertices helps you find
- [Preview](node-preview): turn on Numbers to inspect the points
