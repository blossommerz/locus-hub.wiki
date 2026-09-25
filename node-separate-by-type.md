<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Separate by Type

< Previous: [Control Points](node-control-points) | Next: [Filter by Area](node-filter-by-area) >

# Node Library

<!-- /breadcrumb -->

<h1>Separate by Type (node)</h1>
<!-- icon pending: images/icons/node-separate-by-type.png - Blossom to design + upload -->

*Split geometry into its loose points, open curves, and closed regions.*

<p align="center"><a href="images/diagrams/node-separate-by-type-effect.png"><img src="images/diagrams/node-separate-by-type-effect.png" width="560" alt="A mixed bundle (a point, an open curve, a closed region) split into three accent streams labeled Points, Curves, Regions."></a></p>

<p align="center"><a href="images/diagrams/node-separate-by-type.png"><img src="images/diagrams/node-separate-by-type.png" width="334" alt="Separate by Type node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Separate by Type


Sorts a mixed bundle of geometry into three clean streams by kind - so you can route each to a different downstream node (fill only the regions, say, or dedupe only the points).

## Inputs

- **Geometry** (any): the mixed geometry to split.

## Outputs

- **Points** (point): the loose points.
- **Curves** (curve): the open (unclosed) contours
- **Regions** (region): the closed contours

## What it is for

Most of the tangles in a graph come from geometry arriving mixed when a node downstream wants one kind. A boolean that quietly ignores your points, a fill that skips the open curves. Putting this in the middle sorts the stream, so each branch gets exactly what it can use.

Any of the three outputs can be left unwired, and that part of the geometry simply goes no further.


< Previous: [Control Points](node-control-points) | Next: [Filter by Area](node-filter-by-area) >
