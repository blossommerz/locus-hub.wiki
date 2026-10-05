<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Length

< Previous: [Data](nodes-data) | Next: [Distance](node-distance) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-length.png" width="60" alt="Length node icon">&nbsp;&nbsp;&nbsp;Length (node)</h1>

*The total length of the input curves: a segment, an arc, or a whole contour's perimeter (line + arc pieces summed).*

<p align="center"><a href="images/diagrams/node-length-effect.png"><img src="images/diagrams/node-length-effect.png" width="440" alt="A wavy contour with its total length read out as a number purple value, 41.2 mm."></a></p>

<p align="center"><a href="images/diagrams/node-length.png"><img src="images/diagrams/node-length.png" width="334" alt="Length node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Length


## Inputs

- **Geometry** (any): the curve geometry to measure.

## Outputs

- **Length** (number): the total length of the input curves (segments + arcs summed), in **mm**.

## What Length measures

**Length** sums the length of every curve piece in the geometry, so it adapts to what you feed it:

- **A segment**: the straight distance between its ends.
- **An arc**: its true arc length (radius x swept angle).
- **A whole contour**: the summed perimeter of all its line and arc pieces (the closing edge included on a closed contour).

Loose points contribute nothing.

< Previous: [Data](nodes-data) | Next: [Distance](node-distance) >
